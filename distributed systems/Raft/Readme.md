# Raft

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Why this matters.** Every Kubernetes cluster keeps its state in etcd, Consul keeps its catalog on a handful of servers, and Kafka 4 manages its metadata with KRaft. All three need several machines to agree on one history, even while some of them crash or lose the network. **Raft** is the rule set they use. It was designed to be easier to learn than the older `Paxos`, while giving equivalent results.

**The running example.** Three servers, S1, S2 and S3, hold a tiny settings store like etcd's. Clients send commands such as `x←3` ("set x to 3"). We follow those commands through every section: how they are stored, who accepts them, and what happens when a server dies.

1. [What consensus is for](#1-what-consensus-is-for)
2. [The vocabulary and the three states](#2-the-vocabulary-and-the-three-states)
3. [Leader election](#3-leader-election)
4. [Log replication](#4-log-replication)
5. [Safety: why the new leader has everything](#5-safety-why-the-new-leader-has-everything)
6. [Limits and where Raft runs](#6-limits-and-where-raft-runs)

## 1. What consensus is for

Three copies of the store survive a machine failure only if all three are told the same commands in the same order. Raft gets there with a **replicated state machine**: each server keeps an identical **log** of commands and executes it from the start. Same commands, same order, same result.

Follow the circled numbers. The client sends `x←0` once, to the leader. The leader copies it to each follower, and once a majority has it, the leader applies it and replies.

![raft-replicated-state-machine.svg](images/raft-replicated-state-machine.svg)

Two guarantees follow:
1. **Safety never depends on timing.** Messages may be late, lost or duplicated, and Raft still never returns a wrong result. It assumes servers may stop but never lie.
2. **Availability needs a majority.** The store works while any majority of servers is up and can talk.

## 2. The vocabulary and the three states

* A **log entry** is one command plus the **term** it was created in. Its position is the **log index**.
* A **term** is a numbered period that starts with an election. Every message carries the sender's term. A server that sees a higher number knows it is out of date.
* An entry is **committed** once its leader has stored it on a **majority** of servers. Then it is safe, and each server **applies** it to its state.

Majority arithmetic is why clusters have odd sizes:

| Servers | Majority | Failures survived |
| --- | --- | --- |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

A fourth server buys nothing, which is why HashiCorp recommends "either 3 or 5 servers for production deployments".

Raft has two messages: **`RequestVote`**, sent by a server asking to become leader, and **`AppendEntries`**, sent by the leader to copy entries. An empty `AppendEntries` is a **heartbeat**. A server writes its term, its vote and its log to disk before it replies, so a crash cannot make it forget a promise.

Each server is a follower, a candidate or a leader. Each arrow label is the event that moves it.

![raft-server-states.svg](images/raft-server-states.svg)

The bottom arrows are the ones people forget: **a leader steps down the moment it sees a higher term**. Nobody tells it that it was replaced; it learns from a number.

## 3. Leader election

A follower waits for heartbeats. If its **election timeout** runs out first, it adds one to the term, votes for itself, and asks everyone else for a vote. Read the chart downward: solid arrows are requests, dashed ones are replies.

![raft-election-sequence.svg](images/raft-election-sequence.svg)

In our store, S1 counts its own vote, so one more makes two of three and it leads term 4. Each server votes **at most once per term**, so two leaders in one term are impossible: any two majorities share a server, and that server cannot vote twice.

Two candidates can split the votes, and then the term simply ends without a leader. Raft makes this rare by choosing each timeout at random, for example "150–300ms", so one server usually wakes first and wins.

The timeouts must respect `broadcastTime << electionTimeout << MTBF` (one round of messages, the timeout, the time between server failures). **Symptom of a timeout that is too short:** leaders keep changing under load and writes stall each time.

## 4. Log replication

S1 now leads. A client sends `x←3`; S1 appends it to its own log and sends `AppendEntries` to S2 and S3 at the same time.

![raft-replication-sequence.svg](images/raft-replication-sequence.svg)

The client gets its answer as soon as two of three servers hold the entry; follower B's late reply is no longer needed. Committing an index also commits every entry before it. The leader keeps retrying slow followers until they catch up.

**The consistency check.** Each `AppendEntries` names the index and term of the entry just before the new ones. A follower without that exact entry refuses. So a follower that accepts is identical to the leader up to that point.

**Repair.** After crashes, a follower may hold entries the leader never had. The leader steps back one index per refusal until the logs agree, then overwrites the rest. Compare index 4 and 5 in both panels: the leader's row never changes.

![raft-log-repair.svg](images/raft-log-repair.svg)

Raft repairs in one direction only: followers copy the leader, never the reverse.

## 5. Safety: why the new leader has everything

Repair would be a disaster if a server missing committed entries could win an election and overwrite them. So a voter refuses any candidate whose log is **less up to date** than its own. Read the table against the voter's log at the top.

![raft-election-restriction.svg](images/raft-election-restriction.svg)

The rule compares only the **last** entry, term first, then length:

```java
boolean grantVote(long candLastTerm, long candLastIndex) {
    if (candLastTerm != myLastTerm) return candLastTerm > myLastTerm;
    return candLastIndex >= myLastIndex;
}
```

Candidate B has the longest log and still loses: its last entry is from an older term, so its extra entries were never committed.

Why this is enough: a committed entry sits on a majority, a winner needs a majority of votes, and two majorities overlap. Some voter therefore holds every committed entry and refuses a candidate that lacks it. A new leader always has every committed entry.

One trap: a leader counts copies only for entries of its **own** term; older ones commit along with them. So a new leader first commits a blank **no-op** entry.

## 6. Limits and where Raft runs

* **No majority, no progress.** With two of three servers down, our store refuses writes rather than risk two histories.
* **Reads need care too.** A cut-off leader may not know it was replaced, so a safe read first confirms with a majority that it still leads. etcd does this by default and offers `serializable` reads that "may access stale data".
* **More servers do not mean more speed.** Every write goes through one leader and is copied to more disks.
* **Small data only.** Raft holds the critical state that everything else agrees on, like [Apache ZooKeeper](../Apache%20ZooKeeper/Readme.md#2-electing-a-leader).

| System | How it uses Raft |
| --- | --- |
| **etcd** | The store behind Kubernetes: "Consistent and highly-available key value store for all API server data". |
| **Consul** | "only Consul server nodes are part of the peer set"; client agents stay outside. |
| **Kafka (KRaft)** | Controllers agree on metadata with "a sort of Raft dialect" that is "pull-based unlike Raft". See [Apache Kafka](../Apache%20Kafka/Readme.md#separate-brokers-and-controllers). |
| **TiKV, CockroachDB** | One Raft group per range of keys, so many leaders share the write load. |

The last row works around the one-leader limit. Read each row of the panels across: the same three servers, one group versus one group per shard.

![raft-many-groups.svg](images/raft-many-groups.svg)

## Check your understanding

1. Why must the three servers of the store run commands in the same order?

   <details>
   <summary>Answer</summary>

   Each is a state machine. Only the same commands in the same order give the same state, for example `x = 0, y = 9` everywhere.

   </details>

2. Why is a fourth server no better than three?

   <details>
   <summary>Answer</summary>

   Four servers need a majority of three, so they still survive only one failure.

   </details>

3. Leaders keep changing under load, and writes stall each time. What is the usual cause?

   <details>
   <summary>Answer</summary>

   An election timeout too close to the time of one round of messages, so heartbeats arrive too late and healthy leaders get replaced.

   </details>

4. When is the client's `x←3` answered?

   <details>
   <summary>Answer</summary>

   As soon as a majority, two of three, has stored it. The leader does not wait for the last follower.

   </details>

5. A candidate has the longest log and still loses. How?

   <details>
   <summary>Answer</summary>

   Votes compare the last entry's term first. An older last term loses whatever the length.

   </details>

6. Two of three servers are down. What can the store still do?

   <details>
   <summary>Answer</summary>

   Nothing that needs agreement: no leader, no writes, no safe reads. The survivor keeps its data and waits.

   </details>

# Sources

- [In Search of an Understandable Consensus Algorithm (Extended Version) — Diego Ongaro and John Ousterhout](https://raft.github.io/raft.pdf)
- [Consensus: Bridging Theory and Practice — Diego Ongaro's PhD dissertation](https://github.com/ongardie/dissertation)
- [The Raft Consensus Algorithm — project site](https://raft.github.io/)
- [Kubernetes components: etcd](https://kubernetes.io/docs/concepts/overview/components/)
- [etcd: API guarantees](https://etcd.io/docs/v3.6/learning/api_guarantees/)
- [Consul: Consensus protocol](https://developer.hashicorp.com/consul/docs/architecture/consensus)
- [TiKV deep dive: Multi-raft](https://tikv.org/deep-dive/scalability/multi-raft/)
- [CockroachDB architecture: Replication layer](https://docs.cockroachlabs.com/docs/stable/architecture/replication-layer)
- [KIP-595: A Raft Protocol for the Metadata Quorum](https://cwiki.apache.org/confluence/display/KAFKA/KIP-595%3A+A+Raft+Protocol+for+the+Metadata+Quorum)

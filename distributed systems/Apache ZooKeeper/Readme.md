# Apache ZooKeeper

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Apache ZooKeeper is a small, replicated service that a group of programs uses to agree on shared facts: which instance leads, which instances are alive, and what the current setting is.** It is not a database: it keeps a few kilobytes of such facts in memory on every server.

Why does that matter? Three copies of a `report-worker` run the same code, and exactly one must run the nightly job. If two copies lose contact, each may decide it leads. A `leader.lock` file on a shared disk stays forever when its owner crashes. The workers need an outside referee that survives machine failures and notices when a worker disappears.

1. [Znodes and sessions](#1-znodes-and-sessions)
2. [Electing a leader](#2-electing-a-leader)
3. [Running it safely](#3-running-it-safely)

## 1. Znodes and sessions

ZooKeeper stores data in a tree of paths, such as `/workers/w-0000000001`, much like files. Each entry is a **znode**. Two options on a znode do most of the work:

- **Sequential**: the server appends a rising ten-digit number to the name, so entries sort in creation order.
- **Ephemeral**: the znode lives only as long as the **session** that created it. A session is a client's connection, kept alive by heartbeats. When heartbeats stop for too long, ZooKeeper ends the session and deletes its ephemeral znodes.

A client can also **watch** a znode: ZooKeeper sends it one notification when that znode changes.

Compare the two panels row by row. Each worker owns one ephemeral entry under `/workers`. When worker 2's session ends, ZooKeeper deletes its entry and notifies the others.

![pattern-group-membership.svg](images/pattern-group-membership.svg)

## 2. Electing a leader

Each worker creates one ephemeral sequential znode under `/election`. The lowest number leads, and every other worker watches the entry just below its own. Read each panel downward: when worker 1 crashes, only worker 2 is notified, and it takes over.

![pattern-leader-election.svg](images/pattern-leader-election.svg)

**Apache Curator**, a Java client for ZooKeeper, implements this as `LeaderLatch`:

```java
CuratorFramework client = CuratorFrameworkFactory.newClient(
        "zk1:2181,zk2:2181,zk3:2181", new ExponentialBackoffRetry(1000, 3));
client.start();

try (LeaderLatch latch = new LeaderLatch(client, "/report-workers/leader")) {
    latch.start();             // create this worker's ephemeral sequential znode
    latch.await();             // block until it has the lowest number
    runNightlySettlement();
}
```

`newClient` lists the servers and retries a failed call up to three times. Closing the latch deletes the worker's znode.

## 3. Running it safely

ZooKeeper runs on a group of servers called an **ensemble**. A change is confirmed only after a majority of them store it, and the service stays up while a majority is reachable. Three servers survive one failure; five survive two.

A worker cut off from the network still believes it leads until it reconnects, while its session expires and another worker takes over. Treat a lost connection as a signal to stop leading.

Hadoop HDFS uses this to replace a failed NameNode: the active one holds an ephemeral lock znode, and if its machine dies, the znode disappears and the standby takes over.

[Apache Kafka](../Apache%20Kafka/Readme.md) went the other way: since 4.0 it uses KRaft, its own variant of [Raft](../Raft/Readme.md).

## Check your understanding

1. Who deletes a crashed worker's ephemeral znode?

   <details>
   <summary>Answer</summary>

   ZooKeeper does, when the worker's session expires. No other worker has to clean up.

   </details>

2. Why does each candidate watch only the entry just below its own?

   <details>
   <summary>Answer</summary>

   So one deletion wakes one worker instead of all of them.

   </details>

3. How many failed servers can a five-server ensemble survive?

   <details>
   <summary>Answer</summary>

   Two, because the other three are still a majority.

   </details>

# Sources

- [ZooKeeper overview](https://zookeeper.apache.org/doc/r3.9.6/zookeeperOver.html) and [programmer's guide](https://zookeeper.apache.org/doc/r3.9.6/zookeeperProgrammers.html): znodes, ephemeral and sequential nodes, sessions, watches, majority availability
- [ZooKeeper recipes: group membership and leader election](https://zookeeper.apache.org/doc/r3.9.6/recipes.html)
- [ZooKeeper administrator's guide](https://zookeeper.apache.org/doc/r3.9.6/zookeeperAdmin.html): ensemble sizes
- [Apache Curator LeaderLatch](https://curator.apache.org/docs/recipes-leader-latch) and [source](https://github.com/apache/curator/blob/master/curator-recipes/src/main/java/org/apache/curator/framework/recipes/leader/LeaderLatch.java)
- [HDFS high availability: automatic failover](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HDFSHighAvailabilityWithQJM.html#Automatic_Failover)
- [Apache Kafka 4.0.0 release announcement](https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/) and [KIP-595: a Raft protocol for the metadata quorum](https://cwiki.apache.org/confluence/display/KAFKA/KIP-595%3A+A+Raft+Protocol+for+the+Metadata+Quorum)

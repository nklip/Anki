# Transactions. Two-phase commit

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Two-phase commit (2PC) makes several databases commit one transaction together: either every database commits its part, or every database rolls its part back.** A **coordinator** first asks each database to *prepare*, which means to promise it can commit later, and then tells all of them the single decision: COMMIT or ABORT. A database that has promised cannot change its mind on its own, even when the decision is late.

**Why this matters.** Once one operation touches two databases, a crash between their two commits can lose or create money. 2PC is the classic fix, and systems you use rely on its "log the decision, then deliver it" rule: DynamoDB, Google Spanner, and Kafka's transaction coordinator. Its price, a database waiting with locks held, is the reason [Saga](../Transactions.%20Saga/Readme.md) and [Try-Confirm/Cancel](../Transactions.%20Try-Confirm-Cancel/Readme.md) exist.

This article follows the Saga article's transfer, **$1 from Alice to Bob**, in the layout of the System Design [Digital Wallet](../../system%20design/27.%20Digital%20Wallet/Readme.md) chapter: Alice's account **A** lives in database A, Bob's account **C** in database C. We run the protocol to success, to a refusal, and through crashes, then in PostgreSQL and Java.

[**Prerequisites:** One transfer, two databases](#prerequisites-one-transfer-two-databases)

**Two-phase commit, from the idea to production:**

1. [The cast: coordinator and participants](#1-the-cast-coordinator-and-participants)
2. [The whole protocol on one timeline](#2-the-whole-protocol-on-one-timeline)
3. [Phase 1 — Prepare: a durable promise](#3-phase-1--prepare-a-durable-promise)
4. [Phase 2 — Commit: log the decision, then deliver it](#4-phase-2--commit-log-the-decision-then-deliver-it)
5. [Phase 2 alternative — Abort](#5-phase-2-alternative--abort)
6. [Crash recovery: the logs decide](#6-crash-recovery-the-logs-decide)
7. [Why a prepared transaction can block](#7-why-a-prepared-transaction-can-block)
8. [2PC in PostgreSQL and Java](#8-2pc-in-postgresql-and-java)
9. [What 2PC does not cover: isolation and message brokers](#9-what-2pc-does-not-cover-isolation-and-message-brokers)
10. [2PC in practice and what it costs](#10-2pc-in-practice-and-what-it-costs)

[**Advanced:** Two-phase commit, TCC, and Saga](#advanced-two-phase-commit-tcc-and-saga)

## Prerequisites: One transfer, two databases

A **local transaction** is an ordinary transaction inside one database: its changes commit together, or not at all. Before the transfer, **A = $1 and C = $0**. A successful transfer ends with **A = $0 and C = $1**; a rejected one leaves **A = $1 and C = $0**. No other transfers run in these examples.

If both accounts lived in one database, one `BEGIN … COMMIT` would move the dollar. Here they do not, so the application needs two commits:

```sql
-- Database A
UPDATE accounts SET balance = balance - 1.00 WHERE id = 'A';   -- commits on its own
-- Database C
UPDATE accounts SET balance = balance + 1.00 WHERE id = 'C';   -- commits on its own
```

If the application crashes between the two statements, A has paid and C has received nothing: a dollar vanished. Each database did its own job correctly; the *pair* had no shared outcome.

2PC fixes this by keeping both local transactions **open and uncommitted** until one shared decision arrives. Each database must support a "prepared" state, described in [section 3](#3-phase-1--prepare-a-durable-promise); two HTTP endpoints that save immediately cannot, whatever their requests are called.

## 1. The cast: coordinator and participants

| Term | Meaning in this transfer |
| --- | --- |
| **Coordinator** (transaction manager) | Collects votes, records the decision, and delivers it. Here, the wallet service. |
| **Participant** (resource manager) | A database that can prepare its work, then commit or roll back on command: A and C. |
| **Branch** | One participant's share of the work: A's debit is one branch, C's credit another. |
| **Prepared** | The branch is saved durably and can still go either way, but it has not committed. |

In this Digital Wallet architecture, wallet-service workers route each transfer to the databases holding its accounts. ZooKeeper only maps accounts to partitions and is not part of 2PC; database B holds other accounts.

![distributed-transactions-relational-dbs.svg](images/distributed-transactions-relational-dbs.svg)

The coordinator can be a library in the service or a separate process; what matters is durable records, as [section 6](#6-crash-recovery-the-logs-decide) shows.

## 2. The whole protocol on one timeline

Time runs left to right. Each row is the coordinator or one database; slanted arrows are requests and replies.

![2pc-protocol.svg](images/2pc-protocol.svg)

First the coordinator runs the ordinary work, `A−$1` and `C+$1`, inside two open transactions. Their `ok` replies mean "executed", not "committed". Then come the two phases:

- **Phase 1, Prepare:** the coordinator asks both databases to prepare, and each answers `yes` or `no`.
- **Phase 2, Commit or Abort:** with every `yes`, the coordinator commits everywhere; with any `no`, it aborts everywhere. Abort is the other branch of phase 2, not a third phase.

The **red spans between the lock and unlock ticks** are row locks on the two balances. They last from the update through both phases, until each database's own commit: the main cost of 2PC.

## 3. Phase 1 — Prepare: a durable promise

![2pc-prepare-phase.svg](images/2pc-prepare-phase.svg)

The application asks to commit, and the coordinator sends **prepare** to both databases. Each database then:

1. checks that it *can* commit its branch: constraints hold, nothing conflicts;
2. writes the branch to its own durable log, so the branch survives a crash;
3. keeps the row locks, so nothing can get in the way of a later commit;
4. only then answers **YES**, the prepared vote.

If any check fails, it answers **NO** and rolls its branch back at once.

**YES is a promise, not a status report.** It does not mean "I am reachable" or "the UPDATE ran"; it means "whatever you decide, I can carry it out, even after a restart". After both YES votes, both branches are prepared, but no balance has committed: a reader still sees A = $1 and C = $0.

Business rules, such as "Alice must have $1", belong in the work itself, for example `WHERE balance >= 1.00`; 2PC only makes the outcome shared. A participant that only read data can give a read-only vote and skip phase 2.

## 4. Phase 2 — Commit: log the decision, then deliver it

![2pc-commit-phase.svg](images/2pc-commit-phase.svg)

Every vote is YES. Before telling anyone, the coordinator **writes COMMIT to its own durable log**. This write is the moment the transfer commits: from now on, the answer for `tr-42` is COMMIT forever.

Then it sends commit to both databases. Each commits its prepared branch, without rerunning the debit or credit, releases its locks, and acknowledges. The result: **A = $0 and C = $1**.

The decision and its delivery are separate events: A may commit while C's message is still on the way. If C's message or acknowledgement is lost, or C is down for an hour, the coordinator **keeps resending COMMIT** until C confirms. It never switches to ABORT, because A may already have committed.

Once every database confirms, the coordinator may delete its record of `tr-42`; Oracle calls this the **forget phase**.

## 5. Phase 2 alternative — Abort

![2pc-abort-phase.svg](images/2pc-abort-phase.svg)

Suppose A votes YES, but C cannot prepare and votes NO. One NO is enough: the coordinator decides **ABORT** and tells every waiting database to roll back. A vote that never arrives can also lead to ABORT, since no COMMIT is logged yet.

A rolls back its prepared debit and releases its lock. C already rolled back when it voted NO. The result: **A = $1 and C = $0**.

Note what did *not* happen: no refund. A's debit never committed, so there is only uncommitted work to discard. A refund is a new transaction that cancels a committed one, which is what a [Saga](../Transactions.%20Saga/Readme.md) does.

## 6. Crash recovery: the logs decide

Each side writes one record that matters, and the order of writes is the whole safety argument:

- **Save the promise before voting YES**, so it survives a database restart.
- **Save COMMIT before sending it**, so a coordinator restart cannot forget a decision some database already applied.

![2pc-recovery.svg](images/2pc-recovery.svg)

The figure starts with a crash right after A voted YES. In the upper panels, both restart: the coordinator keeps its decision log, database A its prepared branch and row lock. In the middle band, A asks what happened to `tr-42`. The lower panels give the two answers: COMMIT in the log means A commits and C is sent COMMIT again; no COMMIT means ABORT, and both roll back. The grey band covers the third case: the coordinator stays down.

Why is "no record" safe to read as ABORT? The coordinator never sends COMMIT without logging it first, so a missing record proves no database was told to commit. This rule, **presumed abort**, comes from IBM's R\* database (1986) and saves log writes on the abort path.

## 7. Why a prepared transaction can block

An **in-doubt** branch has voted YES but does not know the decision. While the coordinator is reachable, recovery is quick; the trouble starts when it is not. In this Digital Wallet figure, the coordinator crashes during Prepare and the YES votes never reach it:

![coordinator-crashes.svg](images/coordinator-crashes.svg)

Look at it from database A. Two different histories leave it seeing exactly the same silence:

- The coordinator crashed **before** deciding anything.
- The coordinator logged COMMIT, delivered it to C, and crashed **before** A's message went out.

If A rolls back on its own and the second history is true, C has committed and A has not: a dollar is created. If A commits because it voted YES, it is wrong whenever another database voted NO. With no safe guess, A **waits, with its row lock held**. That is what "2PC is blocking" means: one crashed machine freezes prepared work, and every transaction that needs Alice's row.

| Situation | Safe action |
| --- | --- |
| A database has not voted YES yet | It may roll back its branch. |
| Coordinator logged no COMMIT yet | It may decide ABORT. |
| A database is prepared and cannot reach the coordinator | Wait and keep asking. |

An operator can force a stuck branch by hand. That is a **heuristic decision**; if it contradicts the real one, someone must reconcile the books. So "roll back old prepared transactions" is not a safe cleanup script.

## 8. 2PC in PostgreSQL and Java

PostgreSQL implements the participant side. It does not find other databases or decide anything; an external transaction manager does that.

| Command or setting | Role |
| --- | --- |
| `PREPARE TRANSACTION 'tr-42-a'` | Phase 1: save the open transaction as prepared branch `tr-42-a`. |
| `COMMIT PREPARED 'tr-42-a'` / `ROLLBACK PREPARED 'tr-42-a'` | Phase 2 after COMMIT / after ABORT. |
| `pg_prepared_xacts` | View of prepared, unresolved branches. |
| `max_prepared_transactions` | Limit on prepared branches; the default `0` turns the feature off. |

With the default setting, `PREPARE TRANSACTION` fails:

```text
ERROR: prepared transactions are disabled
HINT: Set "max_prepared_transactions" to a nonzero value.
```

The setting needs a server restart. A prepared branch no longer belongs to its session: `COMMIT PREPARED` can run later from any session, even after a restart. This query lists stuck branches, oldest first:

```sql
SELECT gid, prepared, owner, database
FROM   pg_prepared_xacts
ORDER  BY prepared;
```

A forgotten prepared branch keeps its locks and blocks `VACUUM`, so monitor this view. It cannot tell you outcomes: a branch leaves the view on commit *and* on rollback.

**XA** is the standard interface between a transaction manager and its resources. In Java it is `javax.transaction.xa.XAResource`, with `prepare`, `commit`, `rollback`, and `recover`, and the PostgreSQL JDBC driver implements it with exactly the commands above. In the toy coordinator below, each branch has already run its `UPDATE` between `start(xid)` and `end(xid)` on a `PGXADataSource` connection, with an `Xid` built from `tr-42` and the branch name:

```java
interface DecisionLog { void record(String tx, String outcome); }   // durable, fsync'd
record Branch(XAResource db, Xid xid) {}

record ToyCoordinator(DecisionLog log) {

    String commit(String tx, List<Branch> branches) throws XAException {
        for (Branch b : branches) {
            try {
                b.db().prepare(b.xid());                      // phase 1: PREPARE TRANSACTION
            } catch (XAException voteNo) {
                log.record(tx, "ABORT");
                for (Branch r : branches) {
                    try { r.db().rollback(r.xid()); } catch (XAException ignored) { }
                }
                return "ABORTED";
            }
        }
        log.record(tx, "COMMIT");                             // the decision point
        for (Branch b : branches) b.db().commit(b.xid(), false);  // phase 2; retry on failure
        return "COMMITTED";
    }
}
```

`log.record(tx, "COMMIT")` sits between the two loops: that line is [section 6](#6-crash-recovery-the-logs-decide)'s rule in code. The toy leaves out the hard part: retrying phase 2, and a restart routine that calls `XAResource.recover()` to list prepared branches and settles each from the log. Transaction managers such as **Narayana**, used by WildFly and Quarkus, provide that and the durable log.

## 9. What 2PC does not cover: isolation and message brokers

**Atomic commit is not isolation.** 2PC decides *whether* all branches commit, not what concurrent readers see. If A applies COMMIT a moment before C, a report reading both in that moment sees A = $0 and C = $0; C is just late, not aborting. Consistent cross-database reads need extra machinery, such as Spanner's timestamps. And a prepared row lock blocks other *writers*, while ordinary PostgreSQL reads see the last committed value without waiting.

**A broker transaction is not always an XA branch.** A database and a message broker share one 2PC decision only if both join the same transaction manager. Apache Artemis can, through XA. A Kafka transaction covers only Kafka records and consumer offsets, and a RabbitMQ transaction only one channel's publishes and acknowledgements; neither includes a database update. Otherwise, use a [transactional outbox](../Patterns.%20Transactional%20Outbox/Readme.md): write the change and the outgoing message in one local transaction, and let a relay publish it.

## 10. 2PC in practice and what it costs

**Amazon DynamoDB uses two-phase commit inside its transaction service.** The application sends one `TransactWriteItems` request with up to 100 write actions, at most 4 MB in total, within one AWS account and Region. A coordinator prepares the items on their storage nodes, then commits; each item costs two writes, "one to prepare the transaction and one to commit the transaction". Coordinators keep each transaction and its outcome in a durable **ledger**; if one fails, a recovery manager hands the stalled transaction to another coordinator.

**Google Spanner** runs 2PC across groups of replicas. Each group replicates its data and its transaction state with Paxos, so a crashed leader is replaced and in-doubt branches still find their decision, as long as each group keeps a majority.

**Kafka's transaction coordinator** follows section 4's rule: it writes `PREPARE_COMMIT` to its transaction log, then commit markers into every partition the transaction touched, then `COMMITTED`.

2PC fits best **inside one system that owns all the participants**. Across independent services, three costs stay:

- **Latency:** an extra round trip for prepare, the slowest vote decides, and durable log writes on both sides.
- **Locks across the network:** a slow participant slows everyone who needs its locked rows.
- **Every participant must be up:** five databases each up 99% of the time, independently, are all up only `0.99^5 ≈ 95.1%` of the time.

So first ask: **can the data that must change together live in one database?** Then a local transaction beats any protocol.

## Advanced: Two-phase commit, TCC, and Saga

The three approaches differ in **what stays pending** while the decision is open. The figure below compares 2PC with TCC on the same $1 transfer; red spans are row locks, and the blue span in the lower panel, labeled **A's $1 remains reserved**, is a business reservation, not a database lock.

![tcc-versus-2pc-locks.svg](images/tcc-versus-2pc-locks.svg)

In the upper panel, the 2PC locks last through both phases. In the lower panel, TCC's Try commits a reservation and releases its lock at once; the dollar stays reserved, unlocked, until Confirm.

| Approach | What stays pending | How a failure is undone |
| --- | --- | --- |
| 2PC | Prepared, uncommitted branches holding locks | Roll back the branches |
| TCC | Committed reservations, no locks | Cancel releases each reservation |
| Saga | Committed steps | Compensating transactions, such as a refund |

2PC keeps the database in charge, but every participant must speak the protocol and locks are held across the network. TCC and Saga commit locally early, so they work across services, but the application writes the reservations, cancellations, and compensations. See [Saga](../Transactions.%20Saga/Readme.md#advanced-saga-tcc-and-two-phase-commit) for when to pick which.

### Why a third phase is not a general fix

**Three-phase commit (3PC)**, by Dale Skeen, adds a "pre-commit" step so survivors can finish without the coordinator, but only if failures are detected reliably and survivors can always talk to each other. A network partition breaks that, and two sides may finish differently. Systems replicate the coordinator instead: Jim Gray and Leslie Lamport's **Paxos Commit** stays safe in any failure and makes progress while a majority of its coordinators is reachable.

## Check your understanding

1. What is a branch in the example transfer?

   <details>
   <summary>Answer</summary>

   One participant's share of the work: A's $1 debit is one branch, C's $1 credit another.

   </details>

2. On the timeline, what does the `ok` reply to `A−$1` mean?

   <details>
   <summary>Answer</summary>

   The update ran inside an open transaction. It is neither prepared nor committed.

   </details>

3. What must a database do before it votes YES?

   <details>
   <summary>Answer</summary>

   Check it can commit, write the branch to its durable log, and keep the locks.

   </details>

4. When exactly does the transfer commit?

   <details>
   <summary>Answer</summary>

   When the coordinator durably logs COMMIT, before any database hears about it.

   </details>

5. C's commit acknowledgement is lost. What does the coordinator do?

   <details>
   <summary>Answer</summary>

   Resend COMMIT until C confirms. Switching to ABORT is not allowed: A may already have committed.

   </details>

6. Why does aborting A's prepared debit need no refund?

   <details>
   <summary>Answer</summary>

   The debit never committed. Rollback discards uncommitted work; a refund would be a new transaction undoing committed work.

   </details>

7. A restarted coordinator finds no record of `tr-42`. What does it answer, and why is that safe?

   <details>
   <summary>Answer</summary>

   ABORT (presumed abort). It never sends COMMIT without logging it first, so no database was told to commit.

   </details>

8. Why can't a prepared database roll back when the coordinator goes silent?

   <details>
   <summary>Answer</summary>

   The coordinator may have logged COMMIT and told C. Silence looks the same as a crash before deciding.

   </details>

9. What does `prepared transactions are disabled` tell you in PostgreSQL?

   <details>
   <summary>Answer</summary>

   `max_prepared_transactions` is `0`, the default. Set it above zero and restart the server.

   </details>

10. In the Java coordinator, why does `log.record(tx, "COMMIT")` sit between the two loops?

    <details>
    <summary>Answer</summary>

    All votes must be YES before deciding, and the decision must be durable before any commit is sent.

    </details>

11. A report reads both databases while COMMIT is being delivered. What can it see, and is 2PC broken?

    <details>
    <summary>Answer</summary>

    A = $0 and C = $0. 2PC is not broken: it guarantees one outcome, not consistent reads across databases.

    </details>

12. Does a Kafka transaction include an update to an external database?

    <details>
    <summary>Answer</summary>

    No. It covers Kafka records and consumer offsets; for a database plus a message, use an outbox.

    </details>

13. Why do DynamoDB and Spanner use 2PC comfortably when microservices often avoid it?

    <details>
    <summary>Answer</summary>

    All participants are inside one system, and the decision is stored where another coordinator can pick it up.

    </details>

14. How does TCC avoid holding a database lock while the decision is open?

    <details>
    <summary>Answer</summary>

    Try commits a reservation in a short local transaction; the money stays reserved, unlocked, until Confirm or Cancel.

    </details>

# Sources

The SQL and Java examples use PostgreSQL 18 and PostgreSQL JDBC 42.7.8.

- [Timofei Ivankov — Distributed transactions in microservices: from Saga to Two-Phase Commit (Habr, Russian)](https://habr.com/ru/articles/906484/)
- [System Design chapter 27: Digital Wallet](../../system%20design/27.%20Digital%20Wallet/Readme.md) — wallet example, database architecture, protocol timeline, and coordinator crash.
- [Transactions. Try-Confirm/Cancel](../Transactions.%20Try-Confirm-Cancel/Readme.md) and [Transactions. Saga](../Transactions.%20Saga/Readme.md)
- [Microsoft Open Specifications: Two-Phase Commit Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-tpsod/e34079f0-22de-4c03-9cb8-84c2448a4613)
- [Microsoft: How Distributed Transactions Work](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ms685033(v=vs.85))
- [Oracle Database: Distributed Transactions Concepts — prepare, commit, and forget phases](https://docs.oracle.com/en/database/oracle/oracle-database/18/admin/distributed-transactions-concepts.html)
- [Mohan, Lindsay, and Obermarck — Transaction Management in the R\* Distributed Database Management System: presumed abort](https://courses.cs.washington.edu/courses/cse444/21wi/papers/mohan86.pdf)
- [Jim Gray and Leslie Lamport: Consensus on Transaction Commit — Paxos Commit](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2003-96.pdf)
- [Dale Skeen: Nonblocking Commit Protocols — three-phase commit and its assumptions](https://www.cs.cornell.edu/courses/cs614/2004sp/papers/Ske81.pdf)
- [PostgreSQL 18: PREPARE TRANSACTION](https://www.postgresql.org/docs/18/sql-prepare-transaction.html)
- [PostgreSQL 18: COMMIT PREPARED](https://www.postgresql.org/docs/18/sql-commit-prepared.html) and [ROLLBACK PREPARED](https://www.postgresql.org/docs/18/sql-rollback-prepared.html)
- [PostgreSQL 18: pg_prepared_xacts](https://www.postgresql.org/docs/18/view-pg-prepared-xacts.html) and [max_prepared_transactions](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-MAX-PREPARED-TRANSACTIONS)
- [PostgreSQL REL_18_STABLE: the disabled-prepared-transactions error](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/access/transam/twophase.c)
- [PostgreSQL 18: MVCC introduction — reads do not wait for writers](https://www.postgresql.org/docs/18/mvcc-intro.html)
- [Java SE 21: XAResource — prepare, commit, rollback, and recover](https://docs.oracle.com/en/java/javase/21/docs/api/java.transaction.xa/javax/transaction/xa/XAResource.html)
- [PostgreSQL JDBC driver: PGXAConnection — XA prepare, commit, and rollback as PREPARE TRANSACTION, COMMIT PREPARED, and ROLLBACK PREPARED](https://github.com/pgjdbc/pgjdbc/blob/master/pgjdbc/src/main/java/org/postgresql/xa/PGXAConnection.java)
- [Jakarta Transactions 2.0 specification](https://jakarta.ee/specifications/transactions/2.0/jakarta-transactions-spec-2.0.html)
- [Narayana transaction manager](https://narayana.io/)
- [Amazon DynamoDB — Transactions: API limits and the prepare and commit writes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)
- [AWS Database Blog — DynamoDB transaction resilience: internal two-phase commit coordination](https://aws.amazon.com/blogs/database/optimize-amazon-dynamodb-transaction-resilience/)
- [Idziorek et al. — Distributed Transactions at Scale in Amazon DynamoDB (USENIX ATC 2023): coordinators, ledger, and recovery](https://www.usenix.org/system/files/atc23-idziorek.pdf)
- [Google: Spanner — 2PC across Paxos groups, Sections 2.1 and 4.2.1](https://research.google.com/pubs/archive/39966.pdf)
- [KIP-98: Exactly Once Delivery and Transactional Messaging — PREPARE_COMMIT, markers, and COMMITTED](https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging)
- [Apache Kafka 4.0: message delivery semantics and external systems](https://kafka.apache.org/40/design/design/#message-delivery-semantics)
- [Apache Artemis: resource adapter and XA with database work](https://artemis.apache.org/components/artemis/documentation/latest/resource-adapter.html)
- [RabbitMQ: AMQP transaction scope and limitations](https://www.rabbitmq.com/docs/semantics)
- [Chris Richardson: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [AWS: Availability with dependencies — limits of multiplicative estimates](https://docs.aws.amazon.com/whitepapers/latest/availability-and-beyond-improving-resilience/availability-with-dependencies.html)

# ACID vs BASE

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**ACID and BASE are two sets of promises a data system can make about your writes.**

**ACID** (Atomicity, Consistency, Isolation, Durability) promises that each transaction is all-or-nothing, leaves the data valid, is protected from overlapping work, and survives a crash once committed.

**BASE** (Basically Available, Soft state, Eventually consistent) promises less: the service keeps answering through partial failures, and copies of the data may disagree for a while before they catch up with each other.

Why have two? On one database server, ACID is the normal deal, and you get it every time you write `@Transactional`. Large services keep copies of their data on many machines, often in different regions. Keeping every copy identical before answering means waiting on the network, and if the network breaks, possibly waiting forever. BASE is the name for accepting short-lived disagreement in exchange for staying fast and available. Most real systems use both: the purchase follows ACID, while the product description and search results follow BASE.

This article first defines the vocabulary, then walks from one database to many copies: ACID inside one database, replication between copies, BASE as a design for many copies, and the CAP theorem, which explains why a broken network forces a choice. The last section brings them together.

[**Prerequisites:** Transactions, replicas, and invariants](#prerequisites-transactions-replicas-and-invariants)

**The four ideas behind the comparison:**

1. [ACID: four promises for one transaction](#1-acid-four-promises-for-one-transaction)
2. [Replication: when does the client hear "success"?](#2-replication-when-does-the-client-hear-success)
3. [BASE: staying useful while copies catch up](#3-base-staying-useful-while-copies-catch-up)
4. [CAP theorem: what happens when the network splits](#4-cap-theorem-what-happens-when-the-network-splits)

[**Advanced:** Choosing guarantees for each operation](#advanced-choosing-guarantees-for-each-operation)

## Prerequisites: Transactions, replicas, and invariants

| Term | Meaning |
| --- | --- |
| **Transaction** | A group of database operations treated as one unit, such as "debit A and credit B". |
| **Commit / rollback** | **Commit** makes the transaction's changes permanent and visible. **Rollback** cancels them. |
| **Invariant** | A rule that valid data must always satisfy, such as "each order ID is unique" or "a balance is never negative". |
| **Replica** | Another copy of the same data, usually on another server. **Replication** sends changes from one copy to the others. |
| **Primary** | The copy that accepts writes in this article's examples. The first diagram labels it "Master". |
| **Acknowledgement** | The reply that tells a client its write succeeded, often shown as `OK`. |
| **Network partition** | A network failure that splits servers into groups that cannot reach each other, although each server is still running. |

One more distinction runs through the whole article. A **local** guarantee holds inside one database or one transaction. A guarantee about a whole **distributed service**, one spread over several servers, must also cover the messages between those servers, which can be slow or lost.

## 1. ACID: four promises for one transaction

**The problem:** a money transfer is two updates, a debit and a credit. If the server crashes between them, money disappears. If two transfers run at the same moment, they can overwrite each other. ACID is the set of promises that makes such multi-step changes safe.

The running example moves 10 units between two accounts in the same database. Account A starts with 100 and B with 50, so a successful transfer leaves A with 90 and B with 60.

In plain JDBC, a connection starts in **auto-commit** mode, where each statement commits on its own. Turning auto-commit off groups the two updates into one transaction that ends with `commit()` or `rollback()`:

```java
static void transfer(Connection con, long from, long to, int amount) throws SQLException {
    String debitSql = "UPDATE account SET balance = balance - ? WHERE id = ?";
    String creditSql = "UPDATE account SET balance = balance + ? WHERE id = ?";
    con.setAutoCommit(false); // group the next statements into one transaction
    try (PreparedStatement debit = con.prepareStatement(debitSql);
         PreparedStatement credit = con.prepareStatement(creditSql)) {
        debit.setInt(1, amount);
        debit.setLong(2, from);
        debit.executeUpdate();
        credit.setInt(1, amount);
        credit.setLong(2, to);
        credit.executeUpdate();
        con.commit();   // both changes become permanent together
    } catch (SQLException e) {
        con.rollback(); // neither change survives
        throw e;
    }
}
```

Spring's `@Transactional` writes that boilerplate for you. It commits when the method returns normally and, by default, rolls back when the method throws a `RuntimeException` or an `Error`. A **checked** exception does not roll back by default; add `rollbackFor` when it should.

```java
@Transactional
public void transfer(long from, long to, int amount) {
    jdbc.update("UPDATE account SET balance = balance - ? WHERE id = ?", amount, from);
    jdbc.update("UPDATE account SET balance = balance + ? WHERE id = ?", amount, to);
}
```

### Atomicity: all of the transaction or none of it

The debit and credit form one transaction. If it cannot commit, neither change becomes part of the committed result. A crash after the debit must not leave A at 90 while B is still at 50.

Atomicity prevents a half-finished result. It does not promise that every transaction succeeds, or that other transactions cannot run at the same time.

The boundary matters: a database rollback cannot take back an email already sent or a call already completed by another service. Work that spans several services needs a different tool, such as the [Saga](../../distributed%20systems/Transactions.%20Saga/Readme.md) pattern.

### Consistency: preserve the rules that make the data valid

A correctly written transaction takes valid data to valid data. After the transfer, the combined balance is still 150.

The database enforces the rules you declare, such as unique keys, foreign keys, and checks on column values. For example, `CHECK (balance >= 0)` on the balance column makes an overdrawing update fail with an error, so the transaction rolls back. Business rules that constraints cannot express must be written in application code, with suitable isolation or locking when operations overlap.

ACID does not discover your intended rules. Code that debits 10 and credits 9 can still commit atomically if nothing checks for the missing unit. Here, **consistency means preserving invariants**, not making every replica identical at every instant. That second meaning belongs to BASE and CAP, covered in [§3](#3-base-staying-useful-while-copies-catch-up) and [§4](#4-cap-theorem-what-happens-when-the-network-splits).

### Isolation: control how overlapping transactions interact

Transactions can run at the same time without seeing each other's half-finished work. How much protection they get depends on the **isolation level**, which the [Transaction isolation levels](../Transaction%20isolation%20levels/Readme.md) card covers in detail.

At **Serializable** isolation, the committed results must match some order of running the transactions one at a time. Two simultaneous attempts to reserve the last item cannot both succeed if each transaction checks and updates availability. To keep that promise, the database may abort one of them.

In PostgreSQL, that abort is a **serialization failure** with SQLSTATE `40001` (`serialization_failure`). In Java you see an `SQLException` whose `getSQLState()` returns `"40001"`. The application must retry the **whole** transaction, including the reads and decisions that led to its writes. With Spring, that means calling the `@Transactional` method again from outside it; retrying only the failed statement is not enough.

Weaker levels allow more interference. **Read Committed** is PostgreSQL's default: it never shows another transaction's uncommitted changes, but two queries in one transaction can see different committed values. So "supports ACID transactions" does not mean every transaction runs as Serializable. In Spring you ask for it with `@Transactional(isolation = Isolation.SERIALIZABLE)`.

### Durability: committed changes survive a crash

After the database acknowledges a commit, it can recover the change after a crash. The transfer is still there after a restart.

The usual mechanism is a **write-ahead log (WAL)**: the database saves a record of each change to durable storage before relying on the modified data pages. After a crash, it replays the log. The [Write-ahead log](../../distributed%20systems/Write-ahead%20log%20%28WAL%29/Readme.md) card walks through that process.

Durability has limits. A log on one disk cannot help if every copy of that disk's contents is destroyed. Storage settings, backups, and replication decide which failures a deployment survives. Durability also does not stop a later valid transaction from changing the same data.

Settings can weaken the promise. With PostgreSQL's `synchronous_commit = off`, the database can report success before the transaction's WAL reaches durable storage, so a crash can lose the most recent acknowledged commits. What `OK` means depends on the configuration.

## 2. Replication: when does the client hear "success"?

**The problem:** one database server is a single point of failure, and it is far from users in other regions. Copies on other servers fix both, but they raise a new question: should the primary wait for a copy before telling the client its write succeeded?

Read each panel of the diagram from top to bottom; time moves down the dashed lines. Dark arrows carry writes, green arrows return acknowledgements (`OK`), and the red brackets labelled `Wait` show how long the client waits. On the left, the client waits for replication. On the right, it can receive success before replication finishes. The bracket lengths are schematic, not measured durations.

The panels keep the ACID and BASE headings of a common comparison. They are **not a rule that ACID requires synchronous replication**: ACID describes a transaction inside one database, and either replication mode can sit behind it.

![transaction-replication-synchronous-vs-asynchronous.svg](images/transaction-replication-synchronous-vs-asynchronous.svg)

**Synchronous replication, left:** the primary waits for the required replica acknowledgement before reporting success. That adds a network round trip and makes the write depend on the replica being reachable. Systems can wait for selected replicas or a **quorum**, a required number of replicas; they need not wait for every copy.

**Asynchronous replication, right:** the primary reports success before the replica catches up. Reads from that replica may briefly return old data. If the primary's storage is lost before replication completes, promoting the replica to primary can lose writes that clients were told had succeeded. Replication can start earlier than drawn; what defines this mode is that the client's reply does not wait for it.

A replica's `OK` can mean different things: it received the change, it stored the change durably, or it applied the change so queries can see it. PostgreSQL lets you choose. With `synchronous_commit = remote_apply`, a commit waits until the required synchronous standbys have applied the change, so queries there can see it. Here, `synchronous_commit` is the setting and `remote_apply` is its value. A durable acknowledgement alone does not promise that every replica already serves the new value.

### In production: DynamoDB global tables

Amazon DynamoDB **global tables** keep replicas of a table in several AWS Regions and offer both modes. The default, **multi-Region eventual consistency**, replicates changes to the other Regions asynchronously, typically within a second. **Multi-Region strong consistency** replicates each change to another Region before the write returns, so a strongly consistent read in any Region sees the latest version. The second mode costs a cross-Region round trip on every write.

## 3. BASE: staying useful while copies catch up

**The problem:** once data is split across many databases, an ACID transaction that spans them needs a coordination protocol such as [two-phase commit](../../distributed%20systems/Transactions.%20Two-phase%20commit/Readme.md), and every database in it must be up at the same moment. Dan Pritchett, a Technical Fellow at eBay, gave the arithmetic in his 2008 article that named BASE: two databases that are each available 99.9% of the time give a combined transaction 99.8% availability. Each added participant lowers it further. BASE drops the requirement that every copy agrees before the client gets an answer.

BASE is a broad design approach, not one protocol or a fixed list of guarantees shared by every product.

The running example is a product description stored on two replicas, **East** and **West**. A short delay before West shows an edited description is acceptable; the purchase itself still needs ACID rules.

Read the diagram left to right through four stages. In stage 2, a client writes `new` to East while West still holds `old`. That shaded stage is the **inconsistency window**: reads at West return the old value. In stage 3, the replication message arrives and West applies it. In stage 4, both replicas hold `new`. The panel at the bottom maps each part of the picture to one BASE property.

![eventual-consistency-timeline.svg](images/eventual-consistency-timeline.svg)

### Basically available: keep useful operations working through partial failures

A failure in one component should not make the whole service unusable. If East and West lose contact, each can keep serving its own copy of the product descriptions.

The service may return older data or offer fewer features, as its contract allows. "Basically" is not a promise of 100% uptime, nor exactly CAP's formal availability requirement from [§4](#4-cap-theorem-what-happens-when-the-network-splits). For a real system, ask which operations keep working and what their responses promise.

### Soft state: a copy can change on its own as background work catches up

A replica's state is not final when a client request ends. Delayed replication or reconciliation can change it later, with no new user action at that replica.

In the diagram, West changes from `old` to `new` in stage 3 although nobody edited West. The replication message did it.

"Soft" describes this changing view. It does not mean the authoritative data lives only in memory, and it does not permit losing data.

### Eventually consistent: copies converge once changes are delivered

If updates to an item stop, and the replicas can exchange and reconcile their changes, they eventually agree on its value. Until then, a read may return an older value, as West does in stage 2.

The property alone sets no deadline. It also does not promise that a user immediately reads their own latest write; that separate guarantee is called **read-your-writes**.

Convergence needs a mechanism. Replication must deliver outstanding changes, and concurrent edits need an agreed rule for which result wins. Waiting longer cannot recover updates that were permanently lost. And agreeing on one final value does not prove that every business rule held along the way.

### In production

#### **Amazon's shopping cart**

Amazon's Dynamo paper (2007) describes a key-value store built so the shopping cart is **always writeable**: an "Add to Cart" must never be forgotten or rejected, even during network and server failures. Replicas can therefore end up with different versions of one cart. Dynamo moves the conflict resolution to reads: the cart application merges the versions. The cost is visible to customers. An added item is never lost, but a **deleted item can reappear** when a version that still contains it is merged back in. In practice divergence was rare: over the period the paper measured, 99.94% of requests saw exactly one version.

#### **DynamoDB reads**

Amazon DynamoDB, a different system from that paper, makes the BASE choice per request. Reads are **eventually consistent by default** and may return slightly old data. Setting `ConsistentRead` to true asks for a strongly consistent read that reflects every earlier successful write. That read costs twice as much, and it is not available on global secondary indexes, which are always eventually consistent. In the AWS SDK for Java 2.x:

```java
GetItemRequest request = GetItemRequest.builder()
        .tableName("Products")
        .key(Map.of("id", AttributeValue.fromS("p-42")))
        .consistentRead(true) // default is false: eventually consistent
        .build();
```

#### **Running totals behind a message queue**

Pritchett's article uses a buyer-and-seller example. Each user row keeps running totals of the amounts bought and sold, which he treats as a cache of the transaction table. Instead of updating both tables in one distributed transaction, the design records the sale and puts a message on a persistent queue. A separate step applies it to the totals later. Because a message can be delivered more than once, the update is made **idempotent**: applying it once or many times gives the same result. Pritchett tracks applied updates in a table for this. The totals are briefly behind the sales, which is soft state and eventual consistency in a few lines of design. The [Transactional Outbox](../../distributed%20systems/Patterns.%20Transactional%20Outbox/Readme.md) card shows a modern version of this pattern.

## 4. CAP theorem: what happens when the network splits

**The problem:** BASE says copies may disagree "for a while". The CAP theorem explains why a distributed service cannot always avoid that. It states: **during a network partition, a shared read/write service cannot guarantee both linearizable consistency and availability for every request.**

This section builds on the CAP material in System Design's [Chapter 6: Design a Key-Value Store](../../system%20design/06.%20Key-Value%20Store/Readme.md#cap-theorem) and corrects its "two of three" shorthand.

- **C — Consistency:** operations behave as if they use one up-to-date copy. The precise name is **linearizability**: each operation appears to happen at one instant between its request and its response, respecting real-time order. A read that starts after a successful write, with no write in between, must see that write.
- **A — Availability:** every request received by a server that has not failed eventually completes with the operation's result. Rejecting a valid read just because other servers are unreachable breaks this guarantee. CAP sets no response-time deadline or uptime percentage.
- **P — Partition tolerance:** the model allows communication between groups of servers to fail, possibly for ever. The servers themselves are still running and reachable by their own clients.

The diagram shows the three properties as overlapping circles. Read **CP** and **AP** as shorthand for which guarantee a system keeps during a partition. **CA** assumes partitions never happen. The circles are a memory aid, not a free choice that makes network failures disappear.

![cap.svg](images/cap.svg)

### Why the trade-off is unavoidable

Return to East and West. Both store `description = old`. The network link between them fails. East accepts `description = new` and reports success. A client then reads from West, which cannot learn about that write.

| West's response | Consequence |
| --- | --- |
| Return `old` | The read completes, but breaks CAP consistency, because the write had already completed. |
| Wait for the link, or reject the read | The service keeps consistency by withholding an uncertain answer, but cannot guarantee availability if the partition lasts. |

West cannot invent a value it has never seen. The service could instead have refused East's write until the replicas could coordinate, but that gives up availability for the write.

### CP, AP, and CA in practice

- **CP:** keep the consistent view and refuse operations that cannot proceed safely. This does not mean shutting down every server: a connected majority may keep working while an isolated minority refuses. The [Raft](../../distributed%20systems/Raft/Readme.md) consensus algorithm works this way.
- **AP:** let every reachable server keep serving, and accept that their views may disagree. If the service promises eventual consistency, it must reconcile those views when the link returns, as Dynamo's cart merge does. CAP itself does not require convergence.
- **CA:** consistency and availability can coexist when partitions are excluded. Once a partition happens, a distributed service still faces the choice. CA is not a third way to keep both through a partition.

## Advanced: Choosing guarantees for each operation

The word **consistency** answers a different question in each idea:

| Context | Question it answers |
| --- | --- |
| ACID consistency | Does this transaction preserve the data's rules? |
| BASE eventual consistency | Will outstanding updates converge to an agreed value? |
| CAP consistency | Do operations behave like one copy that respects real-time order? |

Side by side, the two approaches promise this:

| | ACID | BASE |
| --- | --- | --- |
| **Scope** | One transaction inside one database | Copies of data spread over many servers |
| **A reader may see** | Only committed data, filtered by the isolation level | An older value during the inconsistency window |
| **What failure looks like** | An error or abort, such as SQLSTATE `40001`, then a retry | Stale reads, or merged conflicts such as a reappearing cart item |
| **Typical use** | Payments, stock reservations, unique usernames | Product descriptions, search indexes, counters, feeds |

**ACID is not the same as CP, and BASE is not the same as AP.** ACID describes a transaction boundary; CAP describes a distributed service's behaviour during partitions. Local ACID transactions can be part of a system that allows temporary disagreement elsewhere.

PostgreSQL shows the difference: transactions commit durably on the primary while streaming replication runs asynchronously. A lagging replica can then serve older data, even though the primary used an ACID transaction.

So choose guarantees per operation, not per database. In an online shop, one sensible design is:

1. **Purchase and stock reservation:** one ACID transaction, with Serializable isolation or row locks, so two buyers cannot take the last item.
2. **Search index, recommendations, and "sold" counters:** updated asynchronously from the committed purchase, for example through a transactional outbox, accepting a short inconsistency window.
3. **Work across services, such as payment and shipping:** a [Saga](../../distributed%20systems/Transactions.%20Saga/Readme.md) of local transactions with compensating steps, because no single ACID transaction can cover them.

Database labels alone do not answer these questions; the cost of a stale or lost answer for each operation does.

## Check your understanding

1. A server is running and answers its own clients, but it cannot reach the other servers in its cluster. What is this situation called?

   <details>
   <summary>Answer</summary>

   A network partition: the servers are alive, but groups of them cannot communicate.

   </details>

2. A transaction debits 10 units and credits 9, committing both changes together. Which ACID property can hold, and which intended rule is broken?

   <details>
   <summary>Answer</summary>

   Atomicity can hold because both changes commit together. The consistency rule that the combined balance stays unchanged is broken: one unit is missing. ACID enforces only the rules someone declared or coded.

   </details>

3. A Spring `@Transactional` method runs the debit, then throws a checked `IOException` before the credit. With default settings, is the debit rolled back?

   <details>
   <summary>Answer</summary>

   No. By default Spring rolls back only for a `RuntimeException` or an `Error`, so the transaction commits with only the debit. Add `rollbackFor = IOException.class` to roll back.

   </details>

4. PostgreSQL returns SQLSTATE `40001`. What is the failure called, and what must the application retry?

   <details>
   <summary>Answer</summary>

   A serialization failure (`serialization_failure`). Retry the whole transaction, including the reads and decisions that chose its writes, not only the failed statement.

   </details>

5. Can an acknowledged transaction be lost after a crash with `synchronous_commit = off`?

   <details>
   <summary>Answer</summary>

   Yes. Success can be returned before the WAL is durable, so a crash can lose those recent commits.

   </details>

6. Why is the right-hand `Wait` bracket shorter, and what can that client lose if the primary's storage fails right after the `OK`?

   <details>
   <summary>Answer</summary>

   The right client does not wait for the replica's acknowledgement. If the primary is lost before replication completes, promoting the replica can lose that acknowledged write. The bracket lengths illustrate the dependency; they are not measurements.

   </details>

7. Which PostgreSQL setting and value make a commit wait until the update is visible on the required synchronous standbys?

   <details>
   <summary>Answer</summary>

   `synchronous_commit = remote_apply`, with synchronous standbys configured. `synchronous_commit` is the setting; `remote_apply` is the value.

   </details>

8. In the timeline diagram, West changes from `old` to `new` without any edit at West. Which BASE property is that, and what conditions let the replicas converge? Does "Basically Available" promise 100% uptime?

   <details>
   <summary>Answer</summary>

   Soft state: background replication changed West's copy. If updates stop and the replicas can exchange and reconcile changes, they converge. Basically Available aims to keep useful operations working through partial failures; it does not promise 100% uptime.

   </details>

9. A customer deletes an item from a Dynamo-backed cart, and it later reappears. Why did Amazon accept that?

   <details>
   <summary>Answer</summary>

   The cart was designed so an "Add to Cart" is never lost or rejected. When replicas diverge, the application merges their versions, and a version that still holds the deleted item can bring it back. A reappearing item was judged less harmful than a lost addition.

   </details>

10. A DynamoDB `GetItem` without `ConsistentRead` returns an old price right after an update. Is that a bug? How do you get the latest value?

    <details>
    <summary>Answer</summary>

    No. Reads are eventually consistent by default. Set `ConsistentRead` to true for a strongly consistent read, at twice the read cost; it is not available on global secondary indexes.

    </details>

11. East reports a successful write during a partition. Why can West not guarantee both a linearizable read and an answer to every read request?

    <details>
    <summary>Answer</summary>

    West cannot learn the new value while the link is broken. Returning the old value breaks linearizability; withholding the answer gives up guaranteed completion if the partition lasts.

    </details>

12. Can one application use local ACID transactions and asynchronously updated replicas? Does ACID alone decide its CAP category?

    <details>
    <summary>Answer</summary>

    Yes. Local transaction guarantees and replica freshness concern different boundaries. CAP behaviour also depends on which operations the distributed service allows during partitions.

    </details>

13. In an online shop, which data would you keep under one ACID transaction, and which can be eventually consistent?

    <details>
    <summary>Answer</summary>

    The purchase and stock reservation need one ACID transaction, so two buyers cannot take the last item. Search indexes, recommendations, and counters can be updated asynchronously, because a short delay costs little.

    </details>

# Sources

- [PostgreSQL 18 — Transactions: transaction boundaries, atomicity, and commit](https://www.postgresql.org/docs/18/tutorial-transactions.html)
- [PostgreSQL 18 — Constraints: enforcing data integrity rules](https://www.postgresql.org/docs/18/ddl-constraints.html)
- [PostgreSQL 18 — Transaction Isolation: Read Committed default and Serializable](https://www.postgresql.org/docs/18/transaction-iso.html)
- [PostgreSQL 18 — Serialization Failure Handling: SQLSTATE 40001 and whole-transaction retries](https://www.postgresql.org/docs/18/mvcc-serialization-failure-handling.html)
- [PostgreSQL 18 — Write-Ahead Logging: durability and recovery](https://www.postgresql.org/docs/18/wal-intro.html)
- [PostgreSQL 18 — Standby Servers: synchronous and asynchronous replication](https://www.postgresql.org/docs/18/warm-standby.html)
- [PostgreSQL 18 — WAL configuration: acknowledgement and durability levels](https://www.postgresql.org/docs/18/runtime-config-wal.html#GUC-SYNCHRONOUS-COMMIT)
- [Java SE 21 — `java.sql.Connection`: auto-commit, commit, and rollback](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Connection.html)
- [Spring Framework — Rolling back a declarative transaction](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)
- [Amazon DynamoDB — Read consistency and global table consistency modes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)
- [Giuseppe DeCandia et al. — Dynamo: Amazon's Highly Available Key-value Store, SOSP 2007 (PDF copy)](https://www.cs.princeton.edu/courses/archive/fall15/cos518/papers/dynamo.pdf)
- [Dan Pritchett — BASE: An ACID Alternative, ACM Queue (2008; PDF copy)](https://awoc.wolski.fi/dlib/big-data/Pritchett08-baseACID-acmqueue.pdf)
- [AWS — ACID vs BASE: the Soft state explanation](https://aws.amazon.com/compare/the-difference-between-acid-and-base-database/)
- [Werner Vogels — Eventually Consistent, Revisited: convergence and client guarantees](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html)
- [Seth Gilbert and Nancy Lynch — Perspectives on the CAP Theorem](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf)
- [Eric Brewer — CAP Twelve Years Later: How the Rules Have Changed](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/)
- [System Design, Chapter 6 — CAP theorem section and CAP diagram](../../system%20design/06.%20Key-Value%20Store/Readme.md#cap-theorem)
- [phoenixNAP — replication diagram reference](https://phoenixnap.com/kb/wp-content/uploads/2025/03/transaction-replication-synchronous-vs-asynchronous.png)

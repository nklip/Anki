# Transaction isolation levels

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**A transaction’s isolation level determines what it can see of other transactions’ work and which combinations of changes can commit.** Suppose you read a balance of `100`, then another transaction withdraws `20` and commits. If you read the balance again in the same transaction, will you see `100` or `80`? The answer depends on the isolation level and how the database implements it.

1. [The four SQL isolation levels](#1-the-four-sql-isolation-levels)
2. [Three ways reads can go wrong](#2-three-ways-reads-can-go-wrong)
3. [Lost updates on one row](#3-lost-updates-on-one-row)
4. [Write skew across rows](#4-write-skew-across-rows)
5. [Snapshots and locks in real databases](#5-snapshots-and-locks-in-real-databases)

## 1. The four SQL isolation levels

A **transaction** groups operations into one unit. Imagine inserting an order and its line items. `COMMIT` saves the changes together, and `ROLLBACK` discards them together. That all-or-nothing property is **atomicity**. Whether a report can see the unfinished order is a question of **isolation**. These are two of the four transaction properties known as ACID (atomicity, consistency, isolation, and durability). [ACID vs BASE](../ACID%20vs%20BASE/Readme.md)

Read down a column to see which outcomes a SQL isolation level can allow. The three read-anomaly rows show the standard’s minimum guarantees. Where an outcome is **possible**, a database may still prevent it.

| What can another transaction cause? | Read Uncommitted | Read Committed | Repeatable Read | Serializable |
| --- | --- | --- | --- | --- |
| **Dirty read** — I see a value before its writer commits. | Possible | Prevented | Prevented | Prevented |
| **Non-repeatable read** — I reread a row and see a change someone else committed. | Possible | Possible | Prevented | Prevented |
| **Phantom read** — I repeat a search and a different set of rows matches. | Possible | Possible | Possible | Prevented |
| **Lost update** — I write a value calculated from an earlier read and overwrite another transaction’s committed change to the same row. | Possible | Possible | Depends on the database | Prevented |
| **Serialization anomaly** — the committed result is impossible in any serial order. | Possible | Possible | Possible | Prevented |

The lost-update row assumes each buyer reads the stock and writes its replacement in one transaction. At Repeatable Read, PostgreSQL 18 rejects the second buyer’s update if the first buyer committed a change to that row after the second buyer took its snapshot. In MySQL 8.4 InnoDB, an ordinary `SELECT` leaves the row unlocked, so the second buyer’s `SET stock = 8` can overwrite the first buyer’s committed `9`.

A **serial order** means running whole transactions one at a time. Serializable transactions can overlap in time. Their reads and writes must still make sense in at least one serial order. The on-call example below shows how to test that by hand.

## 2. Three ways reads can go wrong

A can encounter all three anomalies using only `SELECT`. A **lost update** also starts with a read, but it occurs when a later write based on that read overwrites someone else’s change. The stock example in the next section shows how.

Read each timeline from top to bottom. A is the reader and B is the writer. A stays in one transaction throughout each example.

### Dirty read

B changes a balance from `100` to `80`. A reads `80` **before B commits**. The read is already dirty at that instant, whatever B does next. Here B rolls back, so a report using A’s value would show a withdrawal that never took effect.

![dirty-read.svg](images/dirty-read.svg)

### Non-repeatable read

A reads `100` for account `7`. This time B **commits** the withdrawal before A reads again. A sees `80` for the same account. Both readings were committed values. A committed deletion could also make a previously read row disappear.

![non-repeatable-read.svg](images/non-repeatable-read.svg)

### Phantom read

A searches for orders with `amount >= 100`. That condition is called a **predicate**. Order `1` qualifies. B inserts order `2` for `150` and commits. Order `1` still looks exactly the same, yet A’s second search now finds two orders. A report using `COUNT(*)` would see its count rise from one to two.

![phantom-read.svg](images/phantom-read.svg)

## 3. Lost updates on one row

A shop has ten items in stock. A sells one and B sells two. Both transactions read `10` and calculate the replacement stock in the application. A writes `9` and commits. B then writes `8` and commits. Stock should be `7`. B’s write has erased A’s sale from the count. This is a **lost update**.

![lost-update.svg](images/lost-update.svg)

A **dirty write** would overwrite a change that was still uncommitted. Here B overwrote a *committed* change. Read Committed can allow this because the earlier read of `10` was valid. The error came from reusing it to calculate a later write.

In PostgreSQL at Read Committed, B can reserve two units by putting the stock check and subtraction in one statement. The primary key `id` identifies the item.

```sql
UPDATE inventory
SET stock = stock - 2
WHERE id = 7 AND stock >= 2
RETURNING stock;
```

If A is still updating the row, B waits. Once A commits `9`, PostgreSQL checks `stock >= 2` on that row and subtracts two from `9`. B gets back `7`. If only one unit remains, the condition fails and B gets no row back. The application can confirm the reservation once a row was returned and the transaction committed.

If the decision needs several statements, PostgreSQL’s `SELECT ... FOR UPDATE` can lock the inventory row while the application uses it. Keep the read, decision, and update in the same transaction so the lock covers all three.

## 4. Write skew across rows

A shift must have **at least one doctor on call**. Alice and Bob are both on call. Each may leave only if the other is still available. Under **snapshot isolation**, each transaction reads from a stable view of committed data and sees its own writes. Follow what happens when both doctors check before either updates the roster.

| Event | Alice’s transaction | Bob’s transaction |
| --- | --- | --- |
| Read the roster | Sees Alice and Bob on call | Sees Alice and Bob on call |
| Act on that reading | Takes Alice off call | Takes Bob off call |
| Commit | Saves Alice’s row | Saves Bob’s row |

Both updates can commit under PostgreSQL Repeatable Read. Nobody is on call. This is **write skew**. Each transaction changed a different row, but its decision depended on the row the other transaction changed. Even locking each doctor’s own row would leave that dependency unprotected.

Try the two serial orders. If Alice goes first, Bob sees that Alice is off call and stays. If Bob goes first, Alice stays. Neither order leaves the shift empty.

When both transactions use PostgreSQL Serializable, the database detects this conflict and rejects one transaction with error code `40001` (`serialization_failure`). The application must **retry the whole transaction**, including the roster check. On a fresh read after the other doctor commits, the remaining doctor stays on call.

## 5. Snapshots and locks in real databases

A **snapshot** lets a query read the data as it stood at a particular time. A **lock** can make a competing operation wait. Databases use both techniques. For a report, the practical question is whether its *next query* will still describe the same moment.

### PostgreSQL

In PostgreSQL 18, **Read Committed is the default**. Each ordinary `SELECT` gets a fresh snapshot and can also see the transaction’s own earlier changes. Requesting Read Uncommitted gives the same behavior. At Repeatable Read, the first query or data-changing statement establishes a snapshot for the transaction. Later searches therefore exclude newly committed matches, even though standard Repeatable Read permits phantoms. Serializable adds the conflict checks illustrated by the doctors. See [Multiversion concurrency control](../Multiversion%20concurrency%20control/Readme.md).

### SQL Server

At Read Committed, the `READ_COMMITTED_SNAPSHOT` database option determines how ordinary reads work. With it off, the SQL Server default, shared read locks can make a reader wait for a writer. With it on, the Azure SQL Database default, each statement reads from its own committed snapshot. At Repeatable Read, SQL Server holds shared locks on the data it reads until the transaction ends. A new order can still qualify for the same search. At Serializable, range locks can also block inserts that would add a match.

### Oracle

Oracle AI Database 26 offers **Read Committed (the default)**, Serializable, and a read-only transaction mode. Follow each row of the diagram from left to right. Under Read Committed, a new query picks up the committed withdrawal. Under Serializable or Read Only, both queries share the transaction’s starting view and read `100`.

![read-consistency-scope.svg](images/read-consistency-scope.svg)

Oracle Serializable also sees its own changes. Trying to update a row another transaction changed and committed after the snapshot began can raise `ORA-08177`. Checks across rows need separate care. Oracle documents an example in which one transaction checks that a parent row exists and inserts a child, while another checks for children and deletes the parent. When the relationship is enforced only by those application checks, both transactions can commit and leave an orphaned child.

For an Oracle report that counts orders and totals their amounts, use `SET TRANSACTION READ ONLY` as the first statement of the transaction. Both queries then describe the same set of orders, even if a new order commits between them. The reporting transaction cannot modify the orders.

```sql
SET TRANSACTION READ ONLY;
SELECT COUNT(*) FROM orders;
SELECT SUM(amount) FROM orders;
COMMIT;
```

## Check your understanding

1. A report must never show a withdrawal that could still roll back. What is the weakest standard level that meets this requirement? Could its next query see a later deposit?

   <details>
   <summary>Answer</summary>

   Read Committed. It hides other transactions’ uncommitted writes. A later query may see a deposit that committed between the two queries.

   </details>

2. Someone changes an order amount from `120` to `130` and commits. You reread the order and see the new amount. In a different run, the original order stays at `120`, but repeating `amount >= 100` finds a second order. Which anomaly occurred in each run?

   <details>
   <summary>Answer</summary>

   The first is a non-repeatable read of the same row. The second is a phantom read because the set of matching orders changed.

   </details>

3. Two buyers each try to reserve the last two units of one item. In PostgreSQL Read Committed, both use the conditional stock update above. What does each receive if the first buyer commits?

   <details>
   <summary>Answer</summary>

   The first update returns one row containing `0`, the remaining stock. The second returns no row because `0 >= 2` is false. Only the first reservation succeeds.

   </details>

4. Both doctors saw a colleague on call. How can you prove that letting both leave would violate serializability? What should the application repeat after `40001`?

   <details>
   <summary>Answer</summary>

   In either serial order the second doctor sees that the first has left and must stay. Retry the whole transaction so the decision uses the new roster. Replaying the old decision would take the last doctor off call.

   </details>

5. A report repeats an order search at Repeatable Read. Could an order inserted and committed between the searches appear in the second result on SQL Server? What about PostgreSQL?

   <details>
   <summary>Answer</summary>

   Yes on SQL Server. The locks on the rows already read still allow new matching rows. PostgreSQL uses the same snapshot for both searches, so the new order stays invisible to the report.

   </details>

6. A new order commits between an Oracle report’s count and sum. Which mode lets both queries describe the original set of orders, and when must the report request it?

   <details>
   <summary>Answer</summary>

   Use `SET TRANSACTION READ ONLY` as the first statement. Both queries then use one transaction-wide snapshot. At Oracle’s default Read Committed level, the sum can include an order that the count missed.

   </details>

# Sources

- [PostgreSQL 18 — Transactions](https://www.postgresql.org/docs/18/tutorial-transactions.html)
- [PostgreSQL 18 — Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
- [PostgreSQL 18 — UPDATE and RETURNING](https://www.postgresql.org/docs/18/sql-update.html)
- [PostgreSQL 18 — Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html#LOCKING-ROWS)
- [PostgreSQL 18 — Serialization Failure Handling](https://www.postgresql.org/docs/18/mvcc-serialization-failure-handling.html)
- [Berenson et al. — A Critique of ANSI SQL Isolation Levels](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-95-51.pdf)
- [Ports and Grittner — Serializable Snapshot Isolation in PostgreSQL, §2.1.1, on-call example](https://danports.net/papers/ssi-vldb12.pdf)
- [Microsoft — SET TRANSACTION ISOLATION LEVEL](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-transaction-isolation-level-transact-sql?view=sql-server-ver17)
- [MySQL 8.4 — InnoDB Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html)
- [Oracle AI Database 26 — Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/data-concurrency-and-consistency.html)
- [Oracle AI Database 26 — SQL Processing for Application Developers, “Serializable Transactions and Referential Integrity”](https://docs.oracle.com/en/database/oracle/oracle-database/26/adfns/sql-processing-for-application-developers.html)
- [Oracle AI Database 26 — SET TRANSACTION](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/SET-TRANSACTION.html)

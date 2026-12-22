# Transaction isolation levels

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**A transaction’s isolation level determines what it can see of other transactions’ work and which combinations of changes can commit.** Suppose you read a balance of `100`, then another transaction withdraws `20` and commits. If you read the balance again in the same transaction, will you see `100` or `80`? The answer depends on the isolation level and how the database implements it.

1. [The four SQL isolation levels](#1-the-four-sql-isolation-levels)
2. [Read issues](#2-read-issues)
3. [Write issues](#3-write-issues)
4. [Snapshots and locks in real databases](#4-snapshots-and-locks-in-real-databases)

## 1. The four SQL isolation levels

A **transaction** groups operations into one unit. Imagine inserting an order and its line items. `COMMIT` saves the changes together, and `ROLLBACK` discards them together. That all-or-nothing property is **atomicity**. Whether a report can see the unfinished order is a question of **isolation**. These are two of the four transaction properties known as ACID (atomicity, consistency, isolation, and durability). [ACID vs BASE](../ACID%20vs%20BASE/Readme.md)

Each row shows one SQL isolation level. Read across it to see which **read anomalies** it prevents. **Possible** means the SQL standard allows the anomaly. A database may offer stronger guarantees.

| Isolation level | Dirty read | Non-repeatable read | Phantom read |
| --- | --- | --- | --- |
| **Read Uncommitted** | Possible | Possible | Possible |
| **Read Committed** | Prevented | Possible | Possible |
| **Repeatable Read** | Prevented | Prevented | Possible |
| **Serializable** | Prevented | Prevented | Prevented |

In the opening example, seeing `100` and then `80` for the same account is a **non-repeatable read**. Read Committed allows it. Repeatable Read and Serializable prevent it.

**Serializable** gives a broader guarantee. A **serial order** means running whole transactions one at a time. When all transactions use Serializable, they can overlap, but the committed transactions must produce the same reads and writes as in some serial order. A result that fits no serial order is a **serialization anomaly**.

## 2. Read issues

Read each timeline from top to bottom. A uses only `SELECT` and stays in one transaction throughout each example. B is the writer.

### Dirty read

B changes a balance from `100` to `80`. A reads `80` **before B commits**. The read is already dirty at that instant, whatever B does next. Here B rolls back, so a report using A’s value would show a withdrawal that never took effect.

![dirty-read.svg](images/dirty-read.svg)

### Non-repeatable read

A reads `100` for account `7`. This time B **commits** the withdrawal before A reads again. A sees `80` for the same account. Both readings were committed values. A committed deletion could also make a previously read row disappear.

![non-repeatable-read.svg](images/non-repeatable-read.svg)

### Phantom read

A searches for orders with `amount >= 100`. That condition is called a **predicate**. Order `1` qualifies. B inserts order `2` for `150` and commits. Order `1` still looks exactly the same, yet A’s second search now finds two orders. A report using `COUNT(*)` would see its count rise from one to two.

![phantom-read.svg](images/phantom-read.svg)

## 3. Write issues

**Serializable** is the only level that prevents all three write issues across **PostgreSQL 18**, **MySQL 8.4 InnoDB**, and **SQL Server** in the examples below. At Repeatable Read, the result depends on the database.

| Isolation level | Dirty write | Lost update (stock) | Write skew (roster) |
| --- | --- | --- | --- |
| **Read Uncommitted** | Prevented | Possible | Possible |
| **Read Committed** | Prevented | Possible | Possible |
| **Repeatable Read** | Prevented | Prevented in PostgreSQL and SQL Server only | Prevented in SQL Server only |
| **Serializable** | Prevented | Prevented | Prevented |

Both transactions use the same isolation level. In the stock and roster examples, each transaction reads with an ordinary `SELECT`, makes a decision, then updates one row by primary key. For MySQL, assume `autocommit = 0` so the read and write stay in one transaction.

Oracle’s `SERIALIZABLE` mode can still allow write skew, as section 4 explains.

### Dirty write

A **dirty write** happens when B overwrites A’s change **before A commits or rolls back**. Suppose A changes a price from `100` to `80`. B wants to set the price to `90` without first reading what A wrote.

At **Read Uncommitted**, MySQL and SQL Server can let B read the uncommitted `80`. If B tries to overwrite it, all three databases make B wait or reject the write.

Read each column from top to bottom. On the left, imagine the database lets B write immediately. On the right, PostgreSQL 18 at Read Committed makes B wait for A to finish.

![dirty-write.svg](images/dirty-write.svg)

The dirty write happens at **step 1 on the left**. By the time A rolls back, B has committed `90`. Simply restoring `100` would erase B’s work. On the right, A can safely roll back because B hasn’t written yet.

### Lost update

A **lost update** is a write anomaly. It happens when a transaction calculates a new value from an earlier read and overwrites a change another transaction made in the meantime.

A shop has ten items in stock. A sells one and B sells two. Both transactions read `10` and calculate the replacement stock in the application. A writes `9` and commits. B then writes `8` and commits. Stock should be `7`. B’s write has erased A’s sale from the count.

![lost-update.svg](images/lost-update.svg)

Here A had **already committed** when B wrote `8`. Waiting for A to finish prevents a dirty write, but B’s calculation can still be out of date.

#### **Which levels prevent this lost update?**

Each sale runs in a single transaction. A and B both read `10` with an ordinary `SELECT` before either tries to write.

**Read Uncommitted** and **Read Committed** can both allow the overwrite. The stock really was `10` when A and B read it. The error came when B reused `10` after A had changed the stock to `9`.

At **Repeatable Read**, the outcome depends on the database.

- **PostgreSQL 18** rejects B’s update with error `40001` if A commits `9` after B’s first read. B must retry the whole transaction. It now reads `9` and calculates `7`.
- **MySQL 8.4 InnoDB** leaves the row unlocked after the read. Even after A commits `9`, B can still read `10` from its original view of the data. B’s `SET stock = 8` can overwrite the committed `9`.
- **SQL Server** holds a **shared lock** on the stock row for each transaction until it ends. Both can read, but neither can write while the other holds that lock. If both try to write, each can end up waiting for the other. This is a **deadlock**. SQL Server rolls back one transaction so the other can proceed.

**Serializable** prevents this lost update. A and B cannot both commit replacements calculated from `10`. Once both sales succeed, including any necessary retry, either serial order leaves `7` items.

#### **How to reserve stock safely**

In PostgreSQL at Read Committed, B can reserve two units by putting the stock check and subtraction in one statement. The primary key `id` identifies the item.

```sql
UPDATE inventory
SET stock = stock - 2
WHERE id = 7 AND stock >= 2
RETURNING stock;
```

If A is still updating the row, B waits. Once A commits `9`, PostgreSQL checks `stock >= 2` on that row and subtracts two from `9`. B gets back `7`. If only one unit remains, the condition fails and B gets no row back. The application can confirm the reservation once a row was returned and the transaction committed.

If the decision needs several statements, PostgreSQL’s `SELECT ... FOR UPDATE` can lock the inventory row while the application uses it. Keep the read, decision, and update in the same transaction so the lock covers all three.

### Write skew across rows

In **write skew**, two concurrent transactions each rely on data the other changes. They update different rows and together break a rule that each would preserve on its own.

A shift needs **at least one doctor on call**. Alice and Bob are the only two on call. Each may leave if the other stays. Both check the roster before either updates it.

| Event | Alice’s transaction | Bob’s transaction |
| --- | --- | --- |
| Read the roster | Sees Alice and Bob on call | Sees Alice and Bob on call |
| Act on that reading | Takes Alice off call | Takes Bob off call |
| Commit | Saves Alice’s row | Saves Bob’s row |

PostgreSQL 18 uses **snapshot isolation** at Repeatable Read. Each transaction sees a stable view of committed data plus its own changes. Compare the two views in the middle of the diagram with the final roster at the bottom.

![write-skew.svg](images/write-skew.svg)

Alice still sees Bob on call, and Bob still sees Alice on call. A lock on Alice’s row doesn’t stop Bob from updating his own row. Both transactions can commit, leaving nobody on call.

At **Repeatable Read**, MySQL InnoDB also allows this outcome because an ordinary `SELECT` leaves both rows unlocked.

At the same level in **SQL Server**, each transaction holds shared locks on both doctors’ rows until it ends. Each blocks the other’s update, so both doctors cannot leave. These locks protect the existing rows the transactions read. New rows can still appear in a repeated search.

Try the two serial orders. If Alice goes first, Bob sees that Alice is off call and stays. If Bob goes first, Alice stays. Neither order leaves the shift empty.

When both transactions use PostgreSQL Serializable, the database detects this conflict and rejects one transaction with error code `40001` (`serialization_failure`). The application must **retry the whole transaction**, including the roster check. On a fresh read after the other doctor commits, the remaining doctor stays on call.

## 4. Snapshots and locks in real databases

A **snapshot** lets a query read the data as it stood at a particular time. A **lock** can make a competing operation wait. Databases use both techniques. For a report, the practical question is whether its *next query* will still describe the same moment.

### PostgreSQL

In PostgreSQL 18, **Read Committed is the default**. Each ordinary `SELECT` gets a fresh snapshot and can also see the transaction’s own earlier changes. Requesting Read Uncommitted gives the same behavior. At Repeatable Read, the first query or data-changing statement establishes a snapshot for the transaction. Later searches therefore exclude newly committed matches, even though standard Repeatable Read permits phantoms. Serializable adds the conflict checks illustrated by the doctors. See [Multiversion concurrency control](../Multiversion%20concurrency%20control/Readme.md).

### SQL Server

At Read Committed, the `READ_COMMITTED_SNAPSHOT` database option determines how ordinary reads work. With it off, the SQL Server default, shared read locks can make a reader wait for a writer. With it on, the Azure SQL Database default, each statement reads from its own committed snapshot. At Repeatable Read, SQL Server holds shared locks on the data it reads until the transaction ends. A new order can still qualify for the same search. At Serializable, range locks can also block inserts that would add a match.

### Oracle

Oracle AI Database 26ai offers **Read Committed (the default)**, Serializable, and a read-only transaction mode. Follow each row of the diagram from left to right. Under Read Committed, a new query picks up the committed withdrawal. Under Serializable or Read Only, both queries share the transaction’s starting view and read `100`.

![read-consistency-scope.svg](images/read-consistency-scope.svg)

An Oracle `SERIALIZABLE` transaction also sees its own changes. Trying to update a row that another transaction changed and committed after the snapshot began can raise `ORA-08177`.

**Oracle’s `SERIALIZABLE` mode can still allow write skew.** Suppose only the application checks that every child row has a parent. A finds the parent. B finds no children. A inserts a child and B deletes the parent. Both can commit, leaving the child without a parent.

That outcome violates the SQL standard’s serializability guarantee. If A went first, B would find the child and keep the parent. If B went first, A would find no parent and skip the insert.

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

5. At Repeatable Read, which of the three databases prevents both the lost stock update and the empty roster?

   <details>
   <summary>Answer</summary>

   SQL Server holds shared locks on the rows each transaction reads. PostgreSQL prevents the lost stock update but allows the empty roster. MySQL InnoDB allows both outcomes with ordinary reads.

   </details>

6. A report repeats an order search at Repeatable Read. Could an order inserted and committed between the searches appear in the second result on SQL Server? What about PostgreSQL?

   <details>
   <summary>Answer</summary>

   Yes on SQL Server. The locks on the rows already read still allow new matching rows. PostgreSQL uses the same snapshot for both searches, so the new order stays invisible to the report.

   </details>

7. A new order commits between an Oracle report’s count and sum. Which mode gives both queries the same snapshot and prevents the report from changing orders? When must the report request it?

   <details>
   <summary>Answer</summary>

   Use `SET TRANSACTION READ ONLY` as the first statement of the transaction. The report sees one snapshot and cannot modify orders. Oracle’s `SERIALIZABLE` mode also gives both queries the same snapshot, but it permits writes.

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
- [Microsoft — Transaction locking and row versioning guide, “Update locks”](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide?view=sql-server-ver17#update-locks)
- [Microsoft — SQL Server deadlocks guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide?view=sql-server-ver17)
- [MySQL 8.4 — InnoDB Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- [MySQL 8.4 — InnoDB Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html)
- [MySQL 8.4 — Locks Set by Different SQL Statements in InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-locks-set.html)
- [Oracle AI Database 26ai — Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/data-concurrency-and-consistency.html)
- [Oracle AI Database 26ai — SQL Processing for Application Developers, “Serializable Transactions and Referential Integrity”](https://docs.oracle.com/en/database/oracle/oracle-database/26/adfns/sql-processing-for-application-developers.html)
- [Oracle AI Database 26ai — SET TRANSACTION](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/SET-TRANSACTION.html)

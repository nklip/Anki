# JPA. Primary key generation

<sub>[Back to Java](../Readme.md#content)</sub>

**`GenerationType.UUID` was introduced in Jakarta Persistence 3.1; the Hibernate examples target Hibernate ORM 7.4.7.Final, which implements Jakarta Persistence 3.2.**

**Every new entity needs a unique ID, and `@GeneratedValue` lets someone other than you create it.** Jakarta Persistence (JPA) offers five strategies, and you can also skip generation and assign the ID yourself. They differ in one question: **who creates the ID, and is it known before the row's `INSERT`?**

**Why this matters:** the answer decides whether Hibernate can send 1,000 new rows as a few batched statements or must send them one by one, whether your mapping works on MySQL, and whether two copies of your service can create IDs without colliding.

**Running example:** a bookshop catalog service saves `Book` entities. Two copies of it, pods **M1** and **M2**, run in Kubernetes against one PostgreSQL database, and a nightly job imports 1,000 books. Each section asks what that import costs.

The map groups the choices by who creates the value. Read each column top to bottom: the allocator, when the ID becomes known, and which Java types are portable.

![jpa-primary-key-strategy-map.svg](images/jpa-primary-key-strategy-map.svg)

[**Prerequisites:** Vocabulary](#prerequisites-vocabulary)

**The five strategies and one alternative:**

1. [`AUTO`: the provider decides](#1-auto-the-provider-decides)
2. [`IDENTITY`: the database numbers the row during `INSERT`](#2-identity-the-database-numbers-the-row-during-insert)
3. [`SEQUENCE`: reserve IDs before the `INSERT`](#3-sequence-reserve-ids-before-the-insert)
4. [`TABLE`: a counter row instead of a sequence](#4-table-a-counter-row-instead-of-a-sequence)
5. [`UUID`: the provider makes the ID in Java](#5-uuid-the-provider-makes-the-id-in-java)
6. [Application-assigned IDs](#6-application-assigned-ids)

[**Advanced:** Choosing a strategy](#advanced-choosing-a-strategy)

## Prerequisites: Vocabulary

- **`@Id`** marks the field that identifies an entity. **`@GeneratedValue`** says the value is generated, and its `strategy` says how.
- The **persistence provider** is the library that implements JPA, for example Hibernate. It turns `persist()` calls into SQL.
- **Write-behind:** `persist()` does not run SQL at once. Hibernate queues the `INSERT` and sends it at **flush**, usually just before commit.
- **JDBC batching:** sending many queued `INSERT`s in one round trip. Hibernate does this only when `hibernate.jdbc.batch_size` is set, so "batching possible" never means "batching on".
- **Simple primary key:** a single `@Id` field. JPA only promises generation for simple keys, not for parts of an `@EmbeddedId`, an `@IdClass`, or a derived ID.

The key idea: if the ID must come back from the database *after* the `INSERT`, Hibernate cannot queue that `INSERT`, because it needs the ID now.

## 1. `AUTO`: the provider decides

A bare `@GeneratedValue` means `AUTO`:

```java
@Id
@GeneratedValue
private Long id;
```

JPA only says that the provider "should pick an appropriate strategy for the particular database". A `UUID` or `String` ID behaves like `UUID`. For a numeric ID, Hibernate 7.4 uses its `SequenceStyleGenerator`: a real sequence when the database has sequences, and a table-backed counter when it does not, for example on MySQL.

**Do not read `AUTO` as "auto-increment".** On PostgreSQL the import above would call a sequence named `book_seq`, not an identity column. If your DDL, migration scripts, or batching depend on the mechanism, name the strategy explicitly.

## 2. `IDENTITY`: the database numbers the row during `INSERT`

An **identity column** is a column whose value the database fills in when a row is inserted, like MySQL's `AUTO_INCREMENT`:

```sql
CREATE TABLE book (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT
);
```

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

The ID does not exist until the row does. So `persist(book)` must run the `INSERT` immediately and read the generated key back: a **post-insert** generator.

Read the diagram top to bottom. M1 inserts *Dune* and only then gets back `1`. M2 inserts *Foundation* and gets `2`. M1's next book, *Emma*, needs another full round trip for `3`. Nothing is reserved in advance, unlike the `SEQUENCE` pools in section 3.

![jpa-identity-insert.svg](images/jpa-identity-insert.svg)

**What you observe:** Hibernate disables JDBC insert batching for these entities. The nightly import sends **1,000 separate `INSERT` statements**, one round trip each, even with `hibernate.jdbc.batch_size=50`.

That cost is small when a transaction creates one row, such as one support ticket per request: there was nothing to batch anyway. `IDENTITY` still works for many rows per transaction; it just does not batch them. It is a fine choice for an existing schema built on auto-increment columns.

## 3. `SEQUENCE`: reserve IDs before the `INSERT`

A **database sequence** is a standalone counter object. Each `nextval()` call returns one new number and inserts nothing, so the ID is known **before** the row is written.

```sql
CREATE SEQUENCE book_seq START WITH 1 INCREMENT BY 5;
```

```java
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "book_ids")
@SequenceGenerator(
    name = "book_ids",          // JPA generator name
    sequenceName = "book_seq",  // database sequence
    allocationSize = 5          // must match INCREMENT BY
)
private Long id;
```

Calling the database once per ID would be slow, so Hibernate **pools**: one `nextval()` reserves a block of `allocationSize` IDs, which the pod then hands out locally. The default `allocationSize` is `50`; the example uses `5` to keep the numbers small. For the exact blocks below, both pods also set:

```properties
hibernate.id.optimizer.pooled.preferred=pooled-lo
```

With **`pooled-lo`**, a returned number is the *first* ID of a block. Hibernate's default, `pooled`, treats it as the *last*; the blocks are just as safe, only the numbers differ.

Read the diagram top to bottom. M1 calls `nextval` and gets `1`, so it owns `1–5`. M2 calls next and gets `6`, so it owns `6–10`.

![jpa-sequence-allocation.svg](images/jpa-sequence-allocation.svg)

The database hands out sequence values atomically, so the blocks never overlap and neither pod waits for the other. The import needs only about 200 `nextval` calls (20 with the default size of 50), and because every ID is known early, Hibernate keeps write-behind and can batch the 1,000 `INSERT`s.

**Two side effects to expect:**

- **Gaps.** A rollback or a pod restart throws away unused IDs from its block. A primary key promises uniqueness, not a gapless count.
- **Order.** M2 can save `6` before M1 saves `2`, so ID order is not insert order.

## 4. `TABLE`: a counter row instead of a sequence

`TABLE` imitates a sequence with an ordinary table. One row holds a counter; Hibernate locks it, reads it, and moves it forward to reserve a block.

```sql
CREATE TABLE id_generator (
    segment_name VARCHAR(64) PRIMARY KEY,
    last_value BIGINT NOT NULL
);
INSERT INTO id_generator VALUES ('book', 0);
```

```java
@Id
@GeneratedValue(strategy = GenerationType.TABLE, generator = "book_table_ids")
@TableGenerator(
    name = "book_table_ids",
    table = "id_generator",
    pkColumnName = "segment_name",
    valueColumnName = "last_value",
    pkColumnValue = "book",
    allocationSize = 5
)
private Long id;
```

With `pooled-lo` and Hibernate's default of storing the **last reserved** value, the counter moves `0 → 5 → 10`, reserving `1–5`, then `6–10`.

Read the diagram top to bottom. M1 runs `SELECT … FOR UPDATE` and locks the `'book'` row. M2's `SELECT` waits. M1 writes `5` and commits a short, **separate allocation transaction**, which releases the lock; only then does M2 read `5` and reserve `6–10`. The bottom panel shows the same two reservations with a native sequence: no lock, no extra commit.

![jpa-table-allocation.svg](images/jpa-table-allocation.svg)

M2 waits only for M1's allocation commit, not for M1's books. Like `SEQUENCE`, IDs are known before the `INSERT`, so batching stays possible. The price is a locked read, an update, and a commit per block, and every pod queues on the same row. Use `TABLE` only when you need a numeric, database-coordinated counter and the database has no sequences.

## 5. `UUID`: the provider makes the ID in Java

A **UUID** is a 128-bit identifier designed so that independent machines can create values without asking each other. With `GenerationType.UUID`, the provider creates it in the Java process:

```java
@Id
@GeneratedValue(strategy = GenerationType.UUID)
private UUID id;
```

No sequence, no identity column, no database function, no round trip. M1 and M2 create IDs with no coordination, and the import can batch its inserts. Having an ID does not mean the row is saved; that still happens at flush and commit.

JPA does **not** promise a UUID version. Hibernate 7.4 generates random version 4 by default. If you want time-ordered values, which keep new rows near the end of a B-tree index, Hibernate offers an incubating version 7 style:

```java
@Id
@GeneratedValue
@UuidGenerator(style = UuidGenerator.Style.VERSION_7)
private UUID id;
```

Store UUIDs in a native `uuid` or 16-byte column when the database has one, rather than as 36 characters of text.

## 6. Application-assigned IDs

Leave out `@GeneratedValue` and set the ID yourself before `persist()`:

```java
@Id
private UUID id = UUID.randomUUID();
```

**Why real systems do this:** the ID exists before any database call. Code can link objects, publish an event, or return the ID to a caller immediately; inserts can be batched; and one code path works on every database. The cost is that **you** own uniqueness: keep the primary-key constraint as the safety net.

**Three Java systems that assign keys before the `INSERT`:**

- **Keycloak 26** (identity server, JPA): `RealmEntity` maps `@Id String id` with no generator. `createRealm` builds the ID with `UUID.randomUUID().toString()`, calls `setId`, then `em.persist(realm)`.
- **Camunda 7.22** (workflow engine): starting a process writes a graph of rows that reference each other: instance, executions, tasks, variables. `DbIdGenerator` gives every row an ID from a block it reserved earlier through a counter row, the `TABLE` idea run by the application, so the whole graph can be flushed in batches.
- **Apache ShardingSphere 5.5** (sharding layer): one logical table spans many databases, so per-database `AUTO_INCREMENT` would repeat numbers. Its snowflake generator builds a 64-bit `Long` from a timestamp, a worker ID, and a per-millisecond counter, before routing, because the key may decide which database gets the row.

## Advanced: Choosing a strategy

The timing diagram puts the strategies side by side. Read each row left to right and compare where "ID known" sits against "INSERT".

![jpa-primary-key-timing.svg](images/jpa-primary-key-timing.svg)

| Choice | Who creates the ID | Known before `INSERT`? | Hibernate insert batching | Cost of the 1,000-book import |
|---|---|---|---|---|
| `IDENTITY` | Database, during `INSERT` | No | Disabled | 1,000 single `INSERT`s |
| `SEQUENCE` | Database sequence, pooled | Yes | Possible | About 20 `nextval` calls + batched `INSERT`s |
| `TABLE` | Locked counter row, pooled | Yes | Possible | About 20 locked reservations + batched `INSERT`s |
| `UUID` | Provider, in Java | Yes | Possible | Batched `INSERT`s only |
| Assigned | Your code | Yes | Possible | Batched `INSERT`s only |

(The `SEQUENCE` and `TABLE` costs assume the default `allocationSize` of 50.)

**Database support:** identity columns exist in PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, and H2. Native sequences exist in PostgreSQL, MariaDB, Oracle, SQL Server, and H2, but **not in MySQL**; there Hibernate substitutes a table, and another provider may reject the mapping. `TABLE`, `UUID`, and assigned IDs work everywhere.

**Rules of thumb:**

- **`SEQUENCE`** when the database has sequences and bulk inserts matter. A good default for numeric keys.
- **`IDENTITY`** for existing auto-increment schemas and one-row-per-transaction workloads.
- **`UUID` or assigned** when many writers, services, or shards need IDs with no shared counter.
- **`TABLE`** only as a fallback when there are no sequences.
- **`AUTO`** only when any of these is acceptable.

**Common mistakes:**

- Expecting `IDENTITY` inserts to batch.
- Setting `allocationSize` different from the sequence's `INCREMENT BY`. By default Hibernate refuses to start with a `MappingException`; if that check is turned off, two pods can hand out the same IDs.
- Reusing a generator name by accident: generator names are global in a persistence unit.
- Treating generated IDs as gapless invoice numbers.
- Assuming `GenerationType.UUID` means version 4 or version 7.

## Check your understanding

1. Why can't Hibernate batch an `INSERT` whose ID comes from the database during that `INSERT`?

   <details>
   <summary>Answer</summary>

   Batching relies on write-behind: queue the `INSERT` and send it later. A post-insert ID is needed now, so Hibernate must run the `INSERT` immediately to read the key back.

   </details>

2. You write a bare `@GeneratedValue Long id` and deploy on PostgreSQL. Will Hibernate 7.4 use an auto-increment column?

   <details>
   <summary>Answer</summary>

   No. Numeric `AUTO` uses `SequenceStyleGenerator`, which uses a sequence on PostgreSQL and a table-backed counter on databases without sequences.

   </details>

3. The 1,000-book import uses `IDENTITY` and `hibernate.jdbc.batch_size=50`. How many `INSERT` statements reach the database?

   <details>
   <summary>Answer</summary>

   1,000. Hibernate disables insert batching for entities with `IDENTITY` IDs.

   </details>

4. With `pooled-lo` and `allocationSize = 5`, M1's `nextval` returns `1` and M2's returns `6`. Which IDs does each pod own, and does M2 wait for M1 to use its block?

   <details>
   <summary>Answer</summary>

   M1 owns `1–5`, M2 owns `6–10`. M2 does not wait; each pod hands out its block locally.

   </details>

5. Why might the `book` table end up with IDs `1, 2, 6, 7, 11` and no `3`?

   <details>
   <summary>Answer</summary>

   Pooled IDs that were never used are lost when a transaction rolls back or a pod restarts. Primary keys guarantee uniqueness, not a gapless sequence.

   </details>

6. In the `TABLE` example, what exactly does M2 wait for: M1's books, or something shorter?

   <details>
   <summary>Answer</summary>

   Something shorter: M1's separate allocation transaction, which locks the counter row, updates it, and commits. M1's book inserts happen later.

   </details>

7. Why is `TABLE` usually slower than `SEQUENCE` when both reserve blocks of 50?

   <details>
   <summary>Answer</summary>

   Each `TABLE` reservation is a locked read, an update, and a commit on one shared row, so pods queue on that lock. A sequence's `nextval` is a single atomic call.

   </details>

8. Your team relies on `GenerationType.UUID` producing time-ordered IDs. Is that safe?

   <details>
   <summary>Answer</summary>

   No. JPA does not specify a UUID version, and Hibernate 7.4 defaults to random version 4. Time-ordered IDs need Hibernate's `@UuidGenerator(style = VERSION_7)`, an incubating API.

   </details>

9. Camunda creates a process instance, its tasks, and its variables in one call. Why does it assign every ID itself before flushing?

   <details>
   <summary>Answer</summary>

   The rows reference each other by ID, so every ID must exist before any row is written. Knowing them all up front also lets the engine flush the graph as batched inserts.

   </details>

10. A service runs on MySQL, needs numeric keys, and imports large files. Why is `SEQUENCE` not a native option, and what happens if you map it anyway with Hibernate?

    <details>
    <summary>Answer</summary>

    MySQL has no sequence objects. Hibernate's `SequenceStyleGenerator` quietly uses a table instead, which works but brings `TABLE`'s locking cost; another provider may reject the mapping.

    </details>

# Sources

- [Jakarta Persistence 3.1 — introduction of UUID generation](https://jakarta.ee/specifications/persistence/3.1/)
- [Jakarta Persistence 3.2 — `GenerationType`](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/generationtype)
- [Jakarta Persistence 3.2 — `SequenceGenerator`](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/sequencegenerator)
- [Jakarta Persistence 3.2 — `TableGenerator`](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/tablegenerator)
- [Hibernate ORM 7.4 User Guide — identifiers and generators](https://docs.hibernate.org/orm/7.4/userguide/html_single/#identifiers-generators)
- [Hibernate ORM 7.4 — pooled optimizer and table-generator settings](https://docs.hibernate.org/orm/7.4/javadocs/org/hibernate/cfg/MappingSettings.html)
- [Hibernate ORM 7.4 API — `UuidGenerator.Style`](https://docs.hibernate.org/orm/7.4/javadocs/org/hibernate/annotations/UuidGenerator.Style.html)
- [Keycloak 26.0.0 source — assigning the realm ID before `persist`](https://github.com/keycloak/keycloak/blob/26.0.0/model/jpa/src/main/java/org/keycloak/models/jpa/JpaRealmProvider.java)
- [Camunda 7.22.0 source — block-based ID generator](https://github.com/camunda/camunda-bpm-platform/blob/7.22.0/engine/src/main/java/org/camunda/bpm/engine/impl/db/DbIdGenerator.java)
- [Apache ShardingSphere 5.5.1 source — snowflake key generation](https://github.com/apache/shardingsphere/blob/5.5.1/infra/algorithm/type/key-generator/type/snowflake/src/main/java/org/apache/shardingsphere/infra/algorithm/keygen/snowflake/SnowflakeKeyGenerateAlgorithm.java)
- [RFC 9562 — UUID format and versions](https://www.rfc-editor.org/rfc/rfc9562.html)
- [PostgreSQL 18 — Identity columns](https://www.postgresql.org/docs/18/ddl-identity-columns.html)
- [PostgreSQL 18 — `CREATE SEQUENCE`](https://www.postgresql.org/docs/18/sql-createsequence.html)
- [PostgreSQL 18 — row locks and `SELECT FOR UPDATE`](https://www.postgresql.org/docs/18/explicit-locking.html#LOCKING-ROWS)
- [MySQL 8.4 — `AUTO_INCREMENT`](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)

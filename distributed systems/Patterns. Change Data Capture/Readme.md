# Patterns. Change Data Capture

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Change Data Capture (CDC) reports when database rows are added, changed or deleted so other systems can keep their copies current.** Search can update one price without copying the whole catalog.

Follow one price change, then see how Pinterest scales CDC.

1. [Why the database log matters](#1-why-the-database-log-matters)
2. [How the price reaches search](#2-how-the-price-reaches-search)
3. [How to fill an empty index](#3-how-to-fill-an-empty-index)
4. [Why one change can arrive twice](#4-why-one-change-can-arrive-twice)
5. [What happens when capture stops](#5-what-happens-when-capture-stops)
6. [CDC at Pinterest](#6-cdc-at-pinterest)
7. [When to use an outbox](#7-when-to-use-an-outbox)

## 1. Why the database log matters

A shop keeps prices in PostgreSQL. Its **search index** is a copy of the catalog arranged for fast lookups.

Product `7` goes from `100` to `120`. If the app saves `120` but crashes before telling search, shoppers could see `100` indefinitely. This is the **dual-write problem**.

With **log-based CDC**, the app writes only to PostgreSQL. The database already records changes in its [write-ahead log (WAL)](../Write-ahead%20log%20%28WAL%29/Readme.md) for crash recovery. **Logical decoding** turns those records into a stream of row changes.

A **transaction** groups writes so they succeed or fail together. Once PostgreSQL **commits** the transaction, the price change is final. Even if the app crashes, a separate program can read the change and send an **event**, a message saying “Product 7 now costs 120.”

## 2. How the price reaches search

Follow the numbers down to Elasticsearch, the search engine. A **source connector** reads the transaction log (arrow 2) and sends events to a **broker** for storage. **Sink connectors** read the events and update each destination.

![bytebytego-cdc-overview.svg](images/bytebytego-cdc-overview.svg)

### Is a Kafka Connect worker a separate application?

Yes. **[Kafka Connect](../Apache%20Kafka.%20Connect/Readme.md) is a Java application. A worker is one running instance.** It has its own Java Virtual Machine (JVM) process, separate from the shop app and Kafka brokers. The app, one broker and one worker make three processes, even on one machine.

**Debezium** supplies a PostgreSQL connector as a plugin. The worker loads it and runs a **task** that reads changes. **Apache Kafka** stores the records in a named stream called a **topic**. The sink task reads the topic and updates search using the record's **key**, product number `7`.

- **Standalone mode** uses one worker. It can run both connectors and their tasks on separate threads.
- **Distributed mode** lets workers share the work and take over if a worker fails. Each can run in its own container or Kubernetes pod.

To start one distributed worker, run this from Kafka's directory.

```bash
bin/connect-distributed.sh config/connect-distributed.properties
```

Follow `120` across the top, then down and left. Here two workers run the tasks, one in each blue box.

![cdc-components.svg](images/cdc-components.svg)

Search may still show `100` after Kafka stores `120`. The copies agree once the sink catches up. This is **eventual consistency**.

## 3. How to fill an empty index

If product `8` never changes again, a new index built only from future changes will miss it.

A **snapshot** reads existing rows as they stood at one point in time. On its first run, Debezium's PostgreSQL connector takes a snapshot by default and records the matching log position `P`.

The snapshot sees product `7` at `100`. While Debezium copies other rows, the shop commits `120`. Reading from `P` catches that update. Starting at the end of the copy would miss it.

![cdc-snapshot-stream.svg](images/cdc-snapshot-stream.svg)

In a row event, `op` names the operation. `after.price` is the price in the resulting row.

| `op` | What happened | What search should do |
|---|---|---|
| `r` | The snapshot read an existing row | Index it at `after.price` |
| `c` | The shop created a row | Add the product |
| `u` | The shop updated a row | Replace old values with `after` |
| `d` | The shop deleted a row | Remove it by key. `after` is `null` |

`snapshot.mode=no_data` skips the snapshot but can still resume at a saved position in the retained log.

## 4. Why one change can arrive twice

- A **source offset** tells Connect where to resume in PostgreSQL. It includes a WAL position called a **log sequence number (LSN)**. Connect saves this progress periodically.
- A **Kafka offset** locates a record in a **partition**, an ordered part of a topic. With default routing and a fixed partition count, the same key goes to the same partition.

**At-least-once delivery** means each change arrives one or more times. Here Kafka stores the update at offset `41`, but the worker crashes before saving its source offset. On restart it reads the change again. Kafka stores the second copy at `42`. This is **replay**.

![cdc-replay.svg](images/cdc-replay.svg)

### What should the sink write?

From `100`, “add 20” twice gives `140`. “Set price to 120” is **idempotent**. Doing it twice has the same effect as doing it once.

A late replay can still overwrite `130` with `120`. If the shop numbers each edit, search can reject version `2` (price `120`) after accepting version `3` (price `130`). Keeping the highest price would block real discounts.

[Exactly-once delivery into Kafka](../Apache%20Kafka.%20Delivery%20and%20transactions/Readme.md) still leaves the sink responsible for safe retries in search.

## 5. What happens when capture stops

A sink can catch up after a pause if Kafka still has the records. If the source connector stops, new changes have yet to reach Kafka. Recovery depends on PostgreSQL.

### PostgreSQL: watch retained WAL and disk space

A **logical replication slot** tracks which log files a reader still needs. If the reader stalls, WAL can fill the disk. Monitor how far capture falls behind, how much WAL builds up and how much space remains.

PostgreSQL 18 sets no size limit on WAL kept for slots by default (`max_slot_wal_keep_size=-1`). With a limit, it may discard files the reader needs. Check `pg_replication_slots`.

| Field | What to look for |
|---|---|
| `wal_status` | `unreserved` means files are at risk. `lost` means the slot is unusable. |
| `safe_wal_size` | Bytes of WAL left before the slot is at risk. `NULL` for unlimited retention or a lost slot. |
| `invalidation_reason` | `wal_removed` means missing files. `idle_timeout` means an enabled inactivity limit expired. |

A fresh snapshot can restore today’s price of `130`, but it cannot tell you whether the price passed through `120`.

## 6. CDC at Pinterest

Pinterest split some databases into about 10,000 parts called **shards**, each with its own connector. Follow the data from the left up to Kafka. The right side shows who manages the connectors.

![bytebytego-pinterest-architecture.svg](images/bytebytego-pinterest-architecture.svg)

- The **data plane** moves changes to Kafka. Applications called **consumers** read them.
- The **control plane** manages connectors. Roughly once a minute it compares shard information from ZooKeeper with what Connect is running and creates missing connectors.

A **rebalance** redistributes work across workers. At about 3,000 connectors, repeated rebalances disrupted capture. Pinterest gave workers more time to finish and applied Kafka fixes for duplicate tasks.

Workers can share the shards. The shop's PostgreSQL connector uses one task even if you raise `tasks.max`, the limit per connector.

## 7. When to use an outbox

Did a sale end or did someone correct a typo? Both could change `100` to `120`. Search only needs the price. Other services may need the reason.

With a [**transactional outbox**](../Patterns.%20Transactional%20Outbox/Readme.md), the app writes `SaleEnded` to an outbox table in the same transaction as the price change. Both writes succeed or both roll back. Debezium captures the row. Its Outbox Event Router turns the row into a message. Consumers can spot repeats by the event's unique identifier.

## Check your understanding

1. The app crashes just after committing `120`. How can search still find out?

   <details>
   <summary>Answer</summary>

   The connector can read the committed change from the retained log.

   </details>

2. Do the source and sink each need their own process?

   <details>
   <summary>Answer</summary>

   No. One Connect worker can run both tasks in its JVM. Kafka brokers run separately.

   </details>

3. Why might `no_data` miss product `8`? Does it always start at “now”?

   <details>
   <summary>Answer</summary>

   It skips the snapshot but can resume at an older position. An unchanged row may never appear.

   </details>

4. How can one edit have Kafka offsets `41` and `42`?

   <details>
   <summary>Answer</summary>

   The worker published, crashed before saving its source offset and replayed the edit.

   </details>

5. Is “set to 120” safer to repeat than “add 20”? What if the price has since reached `130`?

   <details>
   <summary>Answer</summary>

   Only the assignment is idempotent. Reject older versions to protect `130`.

   </details>

6. Capture stops while writes continue. What should you monitor?

   <details>
   <summary>Answer</summary>

   Watch capture lag, retained WAL, free disk space and slot status.

   </details>

7. Who sets up capture for a new Pinterest shard? Who runs it?

   <details>
   <summary>Answer</summary>

   The control plane creates the connector. A data plane worker runs its task.

   </details>

8. Why can't `tasks.max` split the shop's stream?

   <details>
   <summary>Answer</summary>

   This connector uses one task. Other workers can take over or run other connectors.

   </details>

9. Why write `SaleEnded` in the same transaction as the price?

   <details>
   <summary>Answer</summary>

   Either both writes commit or neither does.

   </details>

# Sources

- Liang Mou and Elizabeth (Vi) Nguyen, Pinterest Engineering, [Change Data Capture at Pinterest](https://medium.com/pinterest-engineering/change-data-capture-at-pinterest-7e4c357ac527) (2024). The team describes hundreds of terabytes per day as a future goal.
- ByteByteGo, [How Pinterest Transfers Hundreds of Terabytes of Data With CDC](https://blog.bytebytego.com/p/how-pinterest-transfers-hundreds) (2025). [CDC overview](https://substack-post-media.s3.amazonaws.com/public/images/1403ba04-2813-4a82-bc37-9c7734b70899_1462x1600.png) and [Pinterest architecture](https://substack-post-media.s3.amazonaws.com/public/images/9bc613f8-de3a-4d46-956e-f3d041de632a_1600x1285.png) illustrations © ByteByteGo. Logos belong to their respective owners.
- Additional icons from [System Design — Notification System](../../system%20design/10.%20Notification%20System/images/improved-design.svg).
- Debezium 3.6, [architecture](https://debezium.io/documentation/reference/3.6/architecture.html), [PostgreSQL connector](https://debezium.io/documentation/reference/3.6/connectors/postgresql.html) and [Outbox Event Router](https://debezium.io/documentation/reference/3.6/transformations/outbox-event-router.html).
- [Debezium — Reliable Microservices Data Exchange With the Outbox Pattern](https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/)
- PostgreSQL 18, [transactions](https://www.postgresql.org/docs/18/tutorial-transactions.html), [write-ahead logging](https://www.postgresql.org/docs/18/wal-intro.html), [logical decoding](https://www.postgresql.org/docs/18/logicaldecoding-explanation.html), [replication settings](https://www.postgresql.org/docs/18/runtime-config-replication.html), [replication slots](https://www.postgresql.org/docs/18/view-pg-replication-slots.html) and [logical replication start position](https://www.postgresql.org/docs/18/protocol-replication.html#PROTOCOL-REPLICATION-START-REPLICATION-SLOT-LOGICAL).
- Apache Kafka 4.3, [topics and partitions](https://kafka.apache.org/43/getting-started/introduction/), [producer partitioning](https://kafka.apache.org/43/configuration/producer-configs/), [Connect user guide](https://kafka.apache.org/43/kafka-connect/user-guide/), [connector tasks](https://kafka.apache.org/43/kafka-connect/connector-development-guide/) and [delivery guarantees](https://kafka.apache.org/43/design/design/).
- Confluent, [worker processes and plugins](https://docs.confluent.io/platform/current/connect/index.html) and [running Kafka Connect on a shared machine](https://docs.confluent.io/platform/current/connect/userguide.html).
- [Strimzi — Deploying Kafka Connect on Kubernetes](https://strimzi.io/docs/operators/latest/deploying)
- [Elasticsearch — Document indexing with external versions](https://www.elastic.co/docs/api/elasticsearch/operation/operation-index)

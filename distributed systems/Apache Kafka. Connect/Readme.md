# Apache Kafka. Connect

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Kafka Connect is a tool that ships with Apache Kafka for copying data between Kafka and other systems, such as databases and search engines. You configure a ready-made connector plugin, and Connect runs the copying, remembers how far it got, and moves the work to another worker process when one dies.**

In the running example, an online shop keeps its products in PostgreSQL, and customers find them through a separate search engine. When a merchant changes product 7, Connect carries the change from the database into Kafka and on into search, a few seconds later. The example comes from [Move data with Kafka Connect](../Apache%20Kafka.%20Patterns/Readme.md#3-move-data-with-kafka-connect); here we open it up. Details follow Kafka 4.4 and Debezium 3.7.

1. [Why Connect exists](#1-why-connect-exists)
2. [Where Connect runs](#2-where-connect-runs)
3. [Connectors, tasks, and saved progress](#3-connectors-tasks-and-saved-progress)
4. [Into Kafka: the source path](#4-into-kafka-the-source-path)
5. [Out of Kafka: the sink path](#5-out-of-kafka-the-sink-path)
6. [When a worker dies or a task fails](#6-when-a-worker-dies-or-a-task-fails)
7. [Pattern: transactional outbox with Connect as the relay](#7-pattern-transactional-outbox-with-connect-as-the-relay)

## 1. Why Connect exists

The product database is the **source of truth**: when it and the search index disagree, the database is right. The index is a copy, arranged for fast searching, and it must keep up with every committed change.

You could write the copy job yourself: one program reads the database and writes to Kafka, another reads Kafka and writes to search. Soon both need the same chores: converting records to bytes, batching, retrying, saving their position so a restart neither skips nor repeats too much, and taking over when a machine dies. The next integration needs it all again.

Connect does these chores once, in a shared runtime. A **connector plugin** holds only what is specific to one system, much like a JDBC driver holds only what is specific to one database. A **source** connector brings data into Kafka, and a **sink** connector takes data out of Kafka. If a plugin exists for your system, you write configuration, not code. In Spring Batch terms, the source is the reader, the sink the writer, and Connect the framework that runs them and stores progress. It applies no business rules: joins and running totals belong in a stream processor such as Kafka Streams.

## 2. Where Connect runs

Kafka **brokers** store records in **topics**, and each topic is split into ordered **partitions**. Connect does not run inside the brokers. It runs in its own Java processes, called **workers**, started with `bin/connect-distributed.sh` from the same Kafka download, and the copying is done by **tasks** running inside them. A worker reaches the brokers over the network through `bootstrap.servers`, with the ordinary producer and consumer clients. Several workers that share a `group.id` form one **Connect cluster**. In production they get their own machines or containers, so connectors do not compete with brokers for CPU.

The diagram shows three separate places: your own systems at the top, the Connect cluster in the middle, and the Kafka cluster at the bottom. Follow the numbers: (1) the source task reads product 7's change from the database, (2) produces it to the `shop.public.products` topic, (3) a sink task consumes it, and (4) upserts the search document. The dashed arrows show that workers keep configuration and progress in Kafka topics, not on their own disks, so any worker can pick up any task.

![connect-system-context.svg](images/connect-system-context.svg)

You manage connectors through a REST API that every worker serves, on port 8083 by default. Your own services do not go through Connect: a Spring Boot service still uses `KafkaTemplate` and `@KafkaListener`, as in [Delivery and transactions §7](../Apache%20Kafka.%20Delivery%20and%20transactions/Readme.md#7-starting-and-handling-a-transaction-in-spring-boot).

Every step is asynchronous: search can trail the database by seconds, or by hours while a connector is stopped.

## 3. Connectors, tasks, and saved progress

A **connector** is a named, configured use of a plugin. It plans the job and splits it into **tasks**, and the tasks do the copying, each on its own thread inside some worker. Here is the example's source connector, sent to any worker (connection settings left out):

```http
POST /connectors
Content-Type: application/json

{
  "name": "products-source",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "tasks.max": "1",
    "topic.prefix": "shop",
    "table.include.list": "public.products"
  }
}
```

`connector.class` names the plugin. `topic.prefix` and `table.include.list` belong to Debezium, a project of **change data capture (CDC)** plugins: instead of asking the database “what changed?” again and again, it reads the database's own change log. Changes to `public.products` go to the topic `shop.public.products`, which the diagrams call the products topic. A second connector, `search-sink`, reads that topic and writes to search.

On the way, a **Single Message Transformation (SMT)** can make a small change to one record, such as renaming a field, and a **converter** turns the record into bytes, such as JSON or Avro. Whoever reads the topic needs a matching converter.

The diagram shows one possible split: worker A runs source task 0 and sink task 0, worker B runs sink task 1. When a worker joins or leaves, Connect divides the work again. The bottom row shows where progress lives: three compacted Kafka topics, named by `config.storage.topic`, `offset.storage.topic`, and `status.storage.topic`, hold configurations, source positions, and task states. A sink's position is an ordinary consumer-group offset in `__consumer_offsets`.

![connect-workers.svg](images/connect-workers.svg)

`tasks.max` is a ceiling, not an order. Debezium's PostgreSQL connector always runs one task, whatever you set. A sink cannot keep more tasks busy than its topics have partitions, because each partition goes to one consumer at a time.

## 4. Into Kafka: the source path

PostgreSQL writes every change to its [**write-ahead log (WAL)**](../Write-ahead%20log%20%28WAL%29/Readme.md) before applying it, and Debezium reads committed changes from that log. Assume its **initial snapshot**, a one-time copy of existing rows, is done. Read the diagram downward; the source task (plugin code) and the Connect runtime (framework) share one worker.

![connect-source-sequence.svg](images/connect-source-sequence.svg)

1. The task reads the committed change to product 7 at log position S1.
2. It hands Connect a `SourceRecord` that carries S1 as its **source offset**: how far the task has read in the database.
3. The runtime applies SMTs and the converter, then produces the record to Kafka.
4. Kafka acknowledges it; say it lands in partition 0 at Kafka offset 42.
5. Later, on a timer (`offset.flush.interval.ms`, one minute by default), the runtime saves S1 in the offset topic.

S1 and 42 are different kinds of position. S1 says where to resume reading the database; 42 says where the record sits in Kafka.

The gap between steps 4 and 5 is where duplicates come from. If the worker dies after Kafka accepted the record but before S1 was saved, the replacement task resumes from the older saved offset and publishes the change again, at a new Kafka offset such as 43. This is **at-least-once delivery**: nothing is lost, but after a crash some records arrive twice. A failed save can make the replay reach back further than one minute. Supported source connectors can avoid this by writing records and offsets in one Kafka transaction (`exactly.once.source.support=enabled`).

Resuming needs the old changes to still exist. PostgreSQL keeps WAL for Debezium in a **replication slot**, so while the connector is stopped, WAL piles up on the database's disk; [Patterns. Change Data Capture](../Patterns.%20Change%20Data%20Capture/Readme.md#postgresql-watch-retained-wal-and-disk-space) shows how to watch it.

## 5. Out of Kafka: the sink path

A sink task reads with an ordinary consumer, and its saved offset means “the next record to process”. The rule: write to the destination first, save the offset second. The opposite order loses data: save 43, crash before writing, and record 42 never reaches search.

Read the diagram from top to bottom. The sink **upserts** product 7: it writes the document under key 7, inserting or replacing it. The store confirms, then the worker crashes before saving 43. After the restart the saved offset is still 42, so record 42 arrives again and the same upsert runs again.

![connect-sink-replay-sequence.svg](images/connect-sink-replay-sequence.svg)

The repeat is harmless because the upsert is **idempotent**: twice gives the same result as once. `stock = stock - 1` is not. In Java, a sink plugin is just a class; Connect calls `put()` with a batch:

```java
public class SearchSinkTask extends SinkTask {
    @Override public void start(Map<String, String> config) { /* open client */ }
    @Override public void put(Collection<SinkRecord> records) {
        for (SinkRecord r : records) {
            // upsert by key: a replay is harmless
            System.out.println("upsert id=" + r.key() + " doc=" + r.value());
        }
    }

    @Override public void stop() { /* close client */ }
    @Override public String version() { return "1.0"; }
}
```

Idempotence does not fix order: replaying 42 to 45 briefly shows older versions of product 7, so add a version number if search must never go backwards. Check plugin defaults too: Debezium's JDBC sink uses plain inserts unless `insert.mode=upsert`.

## 6. When a worker dies or a task fails

A task stops for one of two reasons, which recover differently.

**A worker disappears.** Workers send heartbeats every 3 seconds; after 10 seconds of silence (`session.timeout.ms`) the others start a **rebalance** and agree on a new split. Read the diagram downward: worker A fails, the group detects it, and worker B gets the task, loads configuration and offsets from Kafka, and resumes. Records after A's last save are processed again.

![connect-worker-failover-sequence.svg](images/connect-worker-failover-sequence.svg)

Step 2 can be slow: by default Connect waits up to `scheduled.rebalance.max.delay.ms`, five minutes, for the departed worker to come back, for example after a quick restart. Meanwhile its tasks show `UNASSIGNED`. If nothing moves for minutes in a test, failover is waiting, not broken.

**A task fails** on a healthy worker, say on a record it cannot convert. Its state becomes `FAILED`, and **Connect does not restart it automatically.** `GET /connectors/search-sink/status` lists each task, its worker, and its error. A connector can be `RUNNING` while one of its tasks is `FAILED`. Fix the cause, then restart only the failed parts:

```http
POST /connectors/search-sink/restart?includeTasks=true&onlyFailed=true
```

To skip bad records instead of failing, set `errors.tolerance=all`; a sink can park them in a **dead-letter queue (DLQ)** topic.

## 7. Pattern: transactional outbox with Connect as the relay

If an order service saves an order and then crashes before publishing `OrderCreated`, the event is lost. A **transactional outbox** fixes that: the order and an event row in an outbox table commit in one database transaction.

Connect can then be the **relay** that moves outbox rows to Kafka. Read the diagram from top to bottom: the transaction commits order 42 with event `evt-901`; only then does the worker see the new row in the change log. Debezium's **Outbox Event Router** SMT turns the row into a clean event: the payload becomes the value, `order-42` the key, and the event ID travels in a header.

![connect-outbox-sequence.svg](images/connect-outbox-sequence.svg)

The database and Kafka still never share a transaction. Connect publishes afterwards, at least once, so a consumer can get `evt-901` twice and should skip IDs it has seen ([Transactional Inbox](../Patterns.%20Transactional%20Inbox/Readme.md)). [Transactional Outbox](../Patterns.%20Transactional%20Outbox/Readme.md) covers the pattern in depth.

## Check your understanding

1. What does Connect save you from writing for the product-to-search copy, and could an SMT count orders per five minutes?

   <details>
   <summary>Answer</summary>

   Readers, writers, position tracking, retries, and failover. No: an SMT changes one record at a time, so counting belongs in a stream processor.

   </details>

2. Is a Connect worker part of a Kafka broker? How does it reach Kafka, and should your Spring Boot service send its events through it?

   <details>
   <summary>Answer</summary>

   No. A worker is its own Java process that reaches the brokers over the network through `bootstrap.servers`. Your service sends directly with `KafkaTemplate`.

   </details>

3. You set `tasks.max=8` for the PostgreSQL source and for a sink on a three-partition topic. How many tasks do real work?

   <details>
   <summary>Answer</summary>

   One source task, because Debezium's PostgreSQL connector always uses one. At most three sink tasks, because each partition goes to one task at a time.

   </details>

4. Worker B dies with no disk left behind. Why can worker A still take over its tasks?

   <details>
   <summary>Answer</summary>

   Configurations, source offsets, and task states live in Connect's internal Kafka topics, and sink positions in `__consumer_offsets`.

   </details>

5. A change at source offset S1 lands at Kafka offset 42, and the worker crashes before saving S1. What happens after the restart?

   <details>
   <summary>Answer</summary>

   It resumes from the older saved offset and publishes the change again, at a new Kafka offset such as 43: at-least-once delivery.

   </details>

6. The sink upserts product 7 from offset 42 and crashes before saving 43. Why is the replay harmless here but not for `stock = stock - 1`?

   <details>
   <summary>Answer</summary>

   Record 42 is written again. An upsert by key leaves the same document; a decrement removes another item each time.

   </details>

7. A killed worker's tasks stay `UNASSIGNED` for minutes, and on a healthy worker a task is `FAILED`. Do both recover on their own?

   <details>
   <summary>Answer</summary>

   Only the first: Connect waits up to five minutes for the worker, then reassigns. A failed task waits for you to fix the cause and restart it.

   </details>

8. An order and its outbox row commit together. Are the database and Kafka now one transaction, and what protects a consumer from a duplicate `evt-901`?

   <details>
   <summary>Answer</summary>

   No. Connect publishes after the commit, at least once. The consumer stores processed event IDs with its own change and skips IDs it has seen.

   </details>

# Sources

- [Apache Kafka 4.4 — Kafka Connect overview](https://kafka.apache.org/44/kafka-connect/overview/)
- [Apache Kafka 4.4 — Connect user guide: worker scripts and `bootstrap.servers`, modes, internal topics, REST API, transformations, error reporting, and exactly-once support](https://kafka.apache.org/44/kafka-connect/user-guide/)
- [Apache Kafka 4.4 — Connector development guide: connectors and tasks, source offsets, and sink flushes](https://kafka.apache.org/44/kafka-connect/connector-development-guide/)
- [Apache Kafka 4.4 — Connect administration: rebalance delay, connector and task states, and restarts](https://kafka.apache.org/44/kafka-connect/administration/)
- [Apache Kafka 4.4 — Connect configuration: worker and connector settings and their defaults](https://kafka.apache.org/44/configuration/kafka-connect-configs/)
- [Apache Kafka 4.4 — SourceRecord API: source partition and source offset](https://kafka.apache.org/44/javadoc/org/apache/kafka/connect/source/SourceRecord.html)
- [Apache Kafka 4.4 — SinkTask API: `put()`, `flush()`, and `preCommit()`](https://kafka.apache.org/44/javadoc/org/apache/kafka/connect/sink/SinkTask.html)
- [Apache Kafka 4.4 — Distribution: consumer-group offsets in `__consumer_offsets`](https://kafka.apache.org/44/implementation/distribution/)
- [Debezium 3.7 — PostgreSQL connector: single task, snapshots, topic names, and replication slots](https://debezium.io/documentation/reference/3.7/connectors/postgresql.html)
- [Debezium 3.7 — JDBC sink connector: upsert mode](https://debezium.io/documentation/reference/3.7/connectors/jdbc.html)
- [Debezium 3.7 — Outbox Event Router](https://debezium.io/documentation/reference/3.7/transformations/outbox-event-router.html)
- [Spring Boot — Apache Kafka support: `KafkaTemplate` and `@KafkaListener`](https://docs.spring.io/spring-boot/reference/messaging/kafka.html)
- [Spring Batch — Domain language: `ItemReader`, `ItemWriter`, and `JobRepository`](https://docs.spring.io/spring-batch/reference/domain.html)

# Distributed Systems
<sub>[Back to Anki](../README.md)</sub>

Anki-ready cards on **distributed systems**, each with its own teaching diagrams.

Each topic has its own folder, with diagrams in its `images/` directory.

## Content
 * [Apache Flink](./Apache%20Flink/Readme.md) — why stream processing helps, a live sales total with Java code, state and checkpoints, Alibaba’s Double 11 use, when to pick Kafka Streams or Spark instead, and a short quiz.
 * [Apache Kafka](./Apache%20Kafka/Readme.md) — partitioned logs, consumer groups, durability, deployments, and when Kafka is the wrong tool.
 * [Apache Kafka. Connect](./Apache%20Kafka.%20Connect/Readme.md) — source and sink connectors, workers and tasks, CDC, recovery, delivery boundaries, and the outbox pattern.
 * [Apache Kafka. Delivery and transactions](./Apache%20Kafka.%20Delivery%20and%20transactions/Readme.md) — offset commits, replay, idempotence, Kafka transactions, Spring integration, and recovery boundaries.
 * [Apache Kafka. Patterns](./Apache%20Kafka.%20Patterns/Readme.md) — seven ways to use Kafka in one online shop: independent services, burst buffering, Connect, live counts, the outbox, replay and dead-letter topics, and event sourcing.
* [Apache Kafka. Streams](./Apache%20Kafka.%20Streams/Readme.md) — application-side stream processing, filtering, state and recovery, use cases, and delayed-delivery designs.
 * [Apache Seata](./Apache%20Seata/Readme.md) — purpose, coordinator architecture, AT/TCC/Saga/XA modes, integration, and recovery limits.
 * [Apache Spark](./Apache%20Spark/Readme.md) — purpose, real-world uses, partitions, drivers and executors, and a sales-total example.
 * [Apache ZooKeeper](./Apache%20ZooKeeper/Readme.md) — why programs need a referee, znodes and sessions, group membership, leader election, a Java Curator example, majority ensembles, HDFS NameNode failover, and Kafka’s move to KRaft.
 * [Camunda](./Camunda/Readme.md) — workflow orchestration, Zeebe, job workers, retries, idempotency, and compensation.
 * [Erasure coding](./Erasure%20coding/Readme.md) — data and parity fragments, storage overhead, failure domains, reconstruction, and repair.
 * [MapReduce](./MapReduce/Readme.md) — map, shuffle, reduce, distributed execution, and uses in Hadoop, Amazon EMR, and CouchDB.
 * [Patterns. Change Data Capture](./Patterns.%20Change%20Data%20Capture/Readme.md) — CDC through Pinterest’s architecture: Kafka Connect and Debezium, snapshots, change events, PostgreSQL WAL retention, replay, and Transactional Outbox.
 * [Patterns. Fanout](./Patterns.%20Fanout/Readme.md) — message and request fanout, feed-generation strategies, capacity, and failure handling.
 * [Patterns. Protective patterns](./Patterns.%20Protective%20patterns/Readme.md) — rate limiting, resource isolation, timeouts, fallbacks, and circuit breakers.
 * [Patterns. Transactional Inbox](./Patterns.%20Transactional%20Inbox/Readme.md) — how one receipt prevents a duplicate points award, what happens on retry, and how an inbox pairs with an outbox.
 * [Patterns. Transactional Outbox](./Patterns.%20Transactional%20Outbox/Readme.md) — the outbox table and relay process, atomic local writes, consumer deduplication, flushing, relay recovery, and ordering boundaries.
 * [Presigned URLs](./Presigned%20URLs/Readme.md) — S3 versus CloudFront signatures, private origins, cache behavior, expiration, uploads, and revocation.
 * [RabbitMQ](./RabbitMQ/Readme.md) — exchanges and queues, acknowledgements, retries, replication, Kafka comparison, and real production examples.
 * [Raft](./Raft/Readme.md) — why etcd, Consul and KRaft need it, terms and the three server states, leader election, log replication and repair, the voting rule that keeps committed entries, and its limits.
 * [Redis](./Redis/Readme.md) — data types, atomicity, memory and durability, deployments, and when to use Redis, a CDN, or durable storage.
 * [Redis. Patterns](./Redis.%20Patterns/Readme.md) — eight ways an online shop uses Redis for cache-aside, shared sessions, rate limits, leaderboards, Pub/Sub, background jobs with Streams, idempotent retries, and short leases.
 * [Sharding](./Sharding/Readme.md) — sharding explained through PostgreSQL: partitions and shards, horizontal versus vertical partitioning, splitting by range, hash or directory, rebalancing, request routing, cross-shard costs, declarative partitioning, postgres_fdw, Citus, and application-level sharding.
 * [Sticky Sessions](./Sticky%20Sessions/Readme.md) — pinning mechanisms, their costs, and the stateless alternative.
 * [Transactions. Saga](./Transactions.%20Saga/Readme.md) — a $1 transfer between two PostgreSQL databases in SQL steps, compensation, orchestration with a Java orchestrator, choreography, timeouts and safe retries, the outbox, recovery, and comparison with TCC.
 * [Transactions. Two-phase commit](./Transactions.%20Two-phase%20commit/Readme.md) — a $1 transfer between two databases: prepare votes, the logged COMMIT decision, abort, crash recovery and presumed abort, blocking, PostgreSQL prepared transactions with a Java XA coordinator, DynamoDB/Spanner/Kafka in practice, and comparison with TCC and Saga.
 * [Transactions. Try-Confirm/Cancel](./Transactions.%20Try-Confirm-Cancel/Readme.md) — a $1 transfer with committed holds: Try, Confirm, and Cancel, the logged decision, idempotent branch records, empty rollback and hanging, Apache Seata TCC in Java with the TCC fence, expiring holds, Ant Group in practice, and comparison with Saga and two-phase commit.
 * [Write-ahead log (WAL)](./Write-ahead%20log%20%28WAL%29/Readme.md) — durable commits, checkpoints, crash recovery, and storage guarantees.

# Apache Kafka

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Apache Kafka is a distributed event streaming platform: applications append records to partitioned logs, and other applications read those records at their own pace.** Kafka retains the records according to a storage policy; reading a record does not remove it. This lets several services react to the same event and lets consumers replay retained history.

Kafka is developed primarily in **Java and Scala** and runs on the **Java Virtual Machine (JVM)**.

Start with the log and its readers, then explore storage guarantees, choose a deployment, and recognize workloads where Kafka is the wrong tool. Seven common ways to use Kafka in an order system have their own article: [Apache Kafka. Patterns](../Apache%20Kafka.%20Patterns/Readme.md). Delivery guarantees, offset commits, and Kafka transactions have their own article: [Apache Kafka. Delivery and transactions](../Apache%20Kafka.%20Delivery%20and%20transactions/Readme.md).

1. [Models and internals](#1-models-and-internals)
2. [Storage and durability](#2-storage-and-durability)
3. [Deployment topologies](#3-deployment-topologies)
4. [Placement: Kafka, Redis, databases](#4-placement-kafka-redis-databases)
5. [When Kafka is the wrong tool](#5-when-kafka-is-the-wrong-tool)

The article uses Apache Kafka 4.3 documentation and the standard `KafkaConsumer` subscription model. Its partition-assignment rules apply to consumer groups using either the classic or newer consumer protocol. **Share groups** use a different consumption model and are discussed separately. Topic names, event fields, and configuration examples are design choices, not universal defaults.

## 1. Models and internals

An online shop records that order `42` was created. Shipping, notifications, and analytics need that fact, but they do different work at different speeds. The shop publishes an **event**; each service consumes the event through its own group.

### Records, topics, partitions, and offsets

| Term | Meaning | Order-system example |
|---|---|---|
| Record / message | One stored item; an event usually describes something that happened | `OrderCreated` |
| Producer | Application that writes records | Order service |
| Consumer | Application that reads records | Shipping worker |
| Topic | Named collection of related records | `orders` |
| Partition | One ordered, append-only log within a topic | `orders`, partition `0` |
| Offset | Record position within one partition | Offset `42` in partition `0` |
| Broker | Kafka server that stores partition replicas and serves clients | Broker A |
| Consumer group | Consumers sharing partition assignments and saved progress | `shipping` |

A record can contain a **key**, a **value**, a timestamp, and headers. The key can identify the entity whose events belong together. The value carries the payload; headers carry additional metadata. Applications serialize keys and values into bytes and deserialize them when reading.

For example, publish with Kafka key `order-42` and this value in **JavaScript Object Notation (JSON)**:

```json
{
  "eventId": "evt-901",
  "eventType": "OrderCreated",
  "orderId": "order-42",
  "orderVersion": 1,
  "totalCents": 2599
}
```

`eventId` identifies this business event; `orderVersion` expresses application ordering. Neither is a Kafka offset. The broker assigns the offset when appending the record. `(topic, partition, offset)` identifies its log position; offset `42` in another partition is unrelated. Offsets can have gaps and are not timestamps or globally unique event IDs.

### The partition is the ordering boundary

Read each partition from left to right. The diagram shows logical logs; their replicas are introduced under durability.

![kafka-partition-log.svg](images/kafka-partition-log.svg)

With ordinary key-based partitioning, the same serialized key maps to the same partition while the partition count and routing rule remain unchanged. Different keys can share a partition. A producer can also select a partition explicitly, and custom partitioners can change the rule.

Kafka preserves the log order **within a partition**. It provides no total order across the topic's partitions. Choosing `orderId` as the key keeps one order's history together; it does not order all orders against one another. Concurrent producers must still agree on meaningful business sequencing, and consumers must preserve any ordering their side effects require.

Adding partitions can change a key's destination for future records; existing records stay where they were. Plan such changes when per-key order matters. A **hot key**, responsible for disproportionate traffic, can overload one partition even when other partitions are quiet.

### Inside the write and read path

A client uses `bootstrap.servers` to discover brokers and partition leaders. A **leader** is the replica accepting a partition's writes; **followers** copy its log. Producers send records to the relevant leaders. Consumers normally fetch from leaders; configured follower fetching is also possible.

A topic with **one partition** supplies one total append order. This can serve as a sequencer when its latency and capacity fit the application. The tradeoff is one leader's write path and at most one assigned consumer per standard group for that topic. It orders accepted appends, not real-world event times or concurrent requests according to an application fairness rule.

The producer batches records, and the broker appends them to log segment files. A **segment** is one file-sized portion of a partition log. The operating system's **page cache** keeps recently used file data in memory. Sequential access, batching, and optional compression reduce work per record and support high throughput.

Consumption is **pull-based**: producers push records to Kafka, but consumers request batches from their current positions at their own pace. A fetch can wait for data, a form of **long polling**, instead of repeatedly returning empty responses. A slow reader accumulates a backlog while other groups can continue. The available storage and retention window bound how long it can fall behind.

High throughput does not promise a fixed latency. Batch waiting, network traffic, replication, storage, and application processing all contribute. In the Java producer, `send()` is asynchronous: returning a future is different from receiving a successful broker acknowledgment. Observe the future or callback to detect delivery errors.

### Sharing work versus independent subscriptions

Follow one partition into each group. A group divides work internally; a different group gets an independent reading of the retained log.

![kafka-consumer-groups.svg](images/kafka-consumer-groups.svg)

Consumers using the same `group.id` and group-managed subscription share assignments. Each partition has at most one assigned consumer in that group at a time. One consumer may own several partitions. With three subscribed partitions, a fourth consumer cannot add another active partition reader to that group.

Use different group IDs for shipping and analytics when both need every event. Giving every shipping worker its own group ID would make them independent subscribers, potentially repeating the shipping work.

A **rebalance** changes assignments when membership or subscribed partitions change. The consumer protocol can move assignments incrementally; the disruption depends on the protocol and assignment strategy. Losing an assignment does not undo a database write a worker already made.

A **group coordinator** is the broker handling a group's membership and offset commits. Consumers send it periodic **heartbeats**, messages indicating that they are still reachable. If heartbeats stop for the session timeout, the coordinator removes the member and its partitions can be reassigned. With the classic protocol, the client configures `heartbeat.interval.ms` and `session.timeout.ms`; with the consumer protocol, the broker controls `group.consumer.heartbeat.interval.ms` and `group.consumer.session.timeout.ms`. Heartbeats establish reachability, not successful business processing; the [poll-timeout explanation](../Apache%20Kafka.%20Delivery%20and%20transactions/Readme.md#poll-timeout) adds the polling-progress check.

**Share groups are a separate option.** They allow multiple consumers to share a partition's records and acknowledge records individually. Their concurrency is not capped by partition count in the same way. Do not transfer the standard group's ownership and ordering assumptions to a share consumer.

## 2. Storage and durability

Storage and durability involve five separate questions. Start with the offset vocabulary below, then follow how storage policies change the log and what consumers can read.

* **Retention:** which records should Kafka keep?
* **Replication:** which brokers hold copies of those records?
* **Acknowledgments:** what has the producer learned about a write?
* **Consumer reads:** where does available history begin, and how far has replication made it readable?
* **Deletion progress:** have all live replicas advanced past the records marked for deletion?

### Offsets

An **offset** is a numbered position in one partition's log. When the leader appends a record, it assigns that record an offset; followers copy the record with the same offset. For example, `(orders, partition 0, offset 13)` identifies one log position. Offset `13` in partition `1` is a different position. An offset is not a byte address, timestamp, or count of records still stored.

Each replica has its own log boundaries, expressed using those same offset numbers:

| Term | What the value means | Example |
|---|---|---|
| **Record offset** | The position assigned to one record | Record `13` keeps offset `13` when older records are deleted |
| **Log start offset** | The inclusive lower boundary of available history | Start `10` means offsets below `10` are unavailable |
| **Log end offset (LEO)** | The next append position; the exclusive upper boundary of the log | Records through `15` give an end offset of `16` |

**Inclusive** means the boundary position is included; **exclusive** means it is excluded. Stored record offsets lie in `log start offset ≤ record offset < log end offset`. This range can contain gaps, for example after compaction removes records, so subtracting the boundaries does not always count the remaining records. When start and end are equal, the retained range is empty.

Read the diagram from top to bottom. Initially, this leader retains records `10–15`. Appending record `16` moves its log end to `17`. Deleting records below `13` then moves its log start to `13`, while the end stays `17` and surviving records keep their offsets. The dashed **next** slot is an append position, not a stored record.

![kafka-offsets.svg](images/kafka-offsets.svg)

The **high watermark** and **low watermark** discussed below are also offset values. The high watermark marks how far replication has made the log readable; it can be below the leader's log end. The low watermark combines the log start offsets of live replicas to track deletion progress. Their names describe what each boundary measures; neither is a consumer's saved reading position.

### Retention and compaction

The top comparison removes old history; the bottom removes superseded values for the same key. Neither policy waits for every consumer to finish.

![kafka-retention-compaction.svg](images/kafka-retention-compaction.svg)

| Topic policy | What cleanup does | Useful for |
|---|---|---|
| `cleanup.policy=delete` | Removes eligible old segments using time or size limits | A bounded history of independent events |
| `cleanup.policy=compact` | Eventually removes older values for a key while retaining its latest state | Rebuilding a keyed state view |
| `cleanup.policy=compact,delete` | Compacts retained segments and also expires old segments | Keyed state with a bounded history window |

Time retention is not an exact per-record expiry timer: cleanup works on segments and runs asynchronously. A record can outlive the configured interval. Conversely, a size limit can remove history sooner than a time-only plan expects. `retention.bytes` is a per-partition limit.

Compaction preserves the offsets and order of surviving records. It does not immediately turn a topic into one row per key, and it does not add an arbitrary key-lookup API. A **tombstone**, a record with a key and a null value, marks deletion; the marker can itself be cleaned later. Recovery consumers must account for tombstone retention so deleted state is not resurrected.

Keep full event history when intermediate changes matter. A compacted latest balance cannot explain every deposit and withdrawal. With combined compaction and deletion, even a key's latest value can eventually expire.

### Replication, acknowledgments, and the ISR

A partition's **replication factor** counts all copies, including its leader. The **in-sync replica set (ISR)** contains replicas sufficiently caught up under Kafka's synchronization rules, including the leader. A configured copy can exist while being outside the ISR.

This example uses three copies and `min.insync.replicas=2`. Read the lower rows as different health states of that same partition.

![kafka-replication.svg](images/kafka-replication.svg)

| Producer setting | Successful acknowledgment means | Main limit |
|---|---|---|
| `acks=0` | The producer did not wait for broker confirmation | Broker receipt is unconfirmed |
| `acks=1` | The leader appended the record | Failure before replication can lose it |
| `acks=all` | The current ISR acknowledged the record | Requires suitable minimum ISR and surviving copies |

`acks=all` waits for the full current ISR, not every configured replica and not merely the minimum count. With three in-sync copies, it waits for three; with two, for two. If the ISR falls below the configured minimum, these writes fail. That deliberately trades write availability for stronger replication requirements.

For a cluster with at least three available brokers, this command creates the example topic. Run it from an extracted Kafka distribution, with a broker reachable at `localhost:9092`; the topic must not already exist:

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic orders --partitions 3 --replication-factor 3 \
  --config min.insync.replicas=2
```

This creates three distinct logs with three copies each: nine partition replicas in total. The producer's `acks=all` setting is configured separately. The command illustrates topic configuration; it does not provision the brokers or controllers.

Replication acknowledgment is not a per-record `fsync` guarantee. **`fsync`** asks the operating system to synchronize file data to persistent storage. Kafka normally uses buffered file writes and replication; correlated failures of all copies still matter. A timeout can also leave the producer uncertain whether an append succeeded.

### Low watermark: deletion progress measured by log start offsets

Deletion advances a replica's **log start offset**. If that boundary moves from `10` to `13`, records `10–12` become unavailable on that replica; offset `13` remains within the retained range. Consumers can obtain the partition's beginning offset with `beginningOffsets()`.

If a consumer tries to fetch below the log start offset, its position is out of range. The [`auto.offset.reset` policy](../Apache%20Kafka.%20Delivery%20and%20transactions/Readme.md#4-failure-scenarios) decides what follows: `earliest` resumes at the log start offset, `latest` skips to the end, and `none` makes `poll()` throw `OffsetOutOfRangeException`. Automatic resetting cannot recover records that have already been deleted.

The leader's start offset alone does not show whether deletion has reached the other copies. Kafka's **low watermark** is the smallest log start offset the leader tracks across the partition's **live replicas**, including itself. A value of `13` means all those copies have advanced to at least `13`, making offsets below `13` unavailable on them.

Here, **live** means that Kafka considers the replica's broker alive. A live follower still counts even when it is outside the ISR; an offline broker does not hold this watermark back. The leader uses the low watermark to decide when an administrative `deleteRecords` request has completed, and the API returns the value through `DeletedRecords.lowWatermark()`.

The deletion cutoff is exclusive: requesting deletion before offset `13` removes records `10–12` and keeps `13–15`. The example below starts with those six records on a leader and two live followers:

1. **Before deletion:** all three log start offsets are `10`, so the low watermark is `10`.
2. **Deletion in progress:** the leader and replica-2 start at `13`, but replica-3 still starts at `10`. The low watermark remains `min(13, 13, 10) = 10`, so the request still waits.
3. **Deletion complete:** replica-3 advances to `13` and the leader learns its progress. The low watermark becomes `13`, so the request completes.

Completion means the records are logically unavailable on the live replicas. Reclaiming the underlying segment files can happen later.

**Consumer progress does not control deletion.** Retention and `deleteRecords` can remove records a group has never read. Reading a record or committing a group's restart offset does not delete it. The low watermark reports progress across broker replicas; it says nothing about whether consumers processed those records.

Read the three states from top to bottom: before deletion, deletion in progress, and deletion complete. Each numbered cell is a record offset, the leader is on the left, and its two followers are on the right. Followers learn the leader's log start offset through fetch responses. Dashed slots labeled **gone** mark history unavailable on that replica; **pending** records on replica-3 explain why the low watermark can lag behind the leader's log start. Retained offsets keep their original numbers.

![kafka-low-watermark-deletion.svg](images/kafka-low-watermark-deletion.svg)

### High watermark: the offset boundary for consumer reads

The **high watermark (HW)** is an offset value marking the exclusive upper boundary of history committed by replication. For example, `HW = 16` allows consumers to read retained records below `16`; record `16` itself is held back. A record can already exist on the leader while replication has not yet made it readable.

Continue the deletion example with log start offset `13` and retained records `13–15`. The leader appends new records `16–18`, moving its **log end offset** to `19`. This example keeps all three replicas in the ISR, satisfies `min.insync.replicas=2`, and has no transactions or further deletion. Briefly lagging behind the leader does not automatically remove a follower from the ISR.

* **Before the followers catch up:** the leader's log end is `19`, but each follower's is still `16`. The high watermark remains `16`. Consumers can read `13–15`; records `16–18` are held back, even if their producer received `acks=1`.
* **After the followers catch up:** they request their next records from offset `19`, telling the leader that they have copied through `18`. Once the leader knows every follower in the ISR has reached that position, the high watermark advances to `19`. Records `13–18` become readable; offset `19` is still excluded.

Read the two states from top to bottom. The leader is on the left, and its two followers are on the right. Dashed slots labeled **absent** have not yet been copied to a follower; **held** records exist on the leader but are not yet readable by consumers. The vertical line on the leader marks the high watermark moving from `16` to `19`. **Visible** means available to consumers, whether or not any consumer has read the record. Consumer reads and committed offsets do not advance the high watermark; replication does. The log start offset stays at `13` throughout.

![kafka-high-watermark-replication.svg](images/kafka-high-watermark-replication.svg)

The log start offset supplies the **inclusive lower bound** for reads. The upper bound depends on the consumer's transaction isolation level:

| Isolation level | Bounds on returned record offsets | Java `endOffsets()` returns |
|---|---|---|
| `read_uncommitted` (default) | `log start offset ≤ offset < high watermark` | High watermark |
| `read_committed` | `log start offset ≤ offset < last stable offset` | Last stable offset |

The **[last stable offset (LSO)](../Apache%20Kafka.%20Delivery%20and%20transactions/Readme.md#transaction-aware-consumers)** is at or below the high watermark; it can hold reads back further while a transaction remains open. A `read_committed` consumer also filters out aborted records. Even `read_uncommitted` waits for replication: “uncommitted” here concerns transactions. Thus the Java consumer's `endOffsets()` value can be lower than the leader's **log end offset**.

In the final diagram state, log start `13` and high watermark `19` allow reads of `13–18`. In the earlier state, the leader already stores through `18`, but high watermark `16` allows only `13–15`. These are broker boundaries. A **consumer group's committed offset** saves that group's restart position and does not move the log start, log end, or replication boundary.

The word **watermark** has a second, unrelated meaning in stream processing. An **event-time watermark** estimates how far a stream processor has progressed through event timestamps; an event arriving behind that estimate is late, and the processing policy decides whether it can still update a result. The estimate does not prove that older events can never arrive.

Kafka Streams uses **stream time**, the maximum record timestamp observed so far by each task, and a window's **grace period** to decide when to reject late records. For a one-minute window covering `12:00:00 ≤ event time < 12:01:00`, a 30-second grace permits late updates until stream time moves past `12:01:30`. An arriving event timestamped `12:00:50` still belongs to that original window; grace extends acceptance time, not window membership. Choose grace for each window in the Kafka Streams API, for example with `TimeWindows.ofSizeAndGrace(size, grace)`; there is no broker `watermark` setting for this policy. [Count events as they arrive](../Apache%20Kafka.%20Patterns/Readme.md#4-count-events-as-they-arrive) uses it for a live dashboard.

The comparison diagram brings the three watermark meanings together. Its top row compares the broker's low watermark (deletion progress, described above) and high watermark. In the upper-right panel, **Readable** contains records `41` and `42`, while **Held back** contains `43` and `44`. The bottom panel shows event-time progress owned by the stream processor, including stream time and grace. Compare its timestamp units with the broker offset boundaries above it.

![kafka-watermarks.svg](images/kafka-watermarks.svg)

When a leader fails, Kafka elects a suitable replacement and clients refresh their routing. Modern Kafka can track **eligible leader replicas (ELR)** outside the current ISR that are still safe election candidates. With ELR enabled, the strict minimum-ISR rule prevents the high watermark from advancing while the ISR is smaller than `min.insync.replicas`; this helps make those tracked replicas safe candidates. An unsafe, or **unclean**, election can instead lose acknowledged history. Keeping unsafe election disabled may leave a partition unavailable until a suitable copy returns.

### Capacity and operational checks

For an illustrative uncompressed input of `10 MB/s`, one day contains about `864 GB` of payload. Three full copies need about `2.6 TB` before indexes, operational headroom, and other overhead. Compression and storage policies change the estimate; measure representative data. Replication also consumes network and disk bandwidth.

**Partitions have a resource cost even when traffic is low.** Each replica brings log segments and indexes, file descriptors, memory mappings, and metadata; active readers and writers also consume memory. More partitions increase the work involved in assignments, leader elections, and recovery. Choose a partition count from measured throughput, required consumer parallelism, and tested broker and recovery capacity. For metrics, many metric-name keys can share a bounded set of partitions; automatically creating one partition for every new name makes resource use grow with the number of distinct names. Replication multiplies the number of replicas to budget for.

Monitor under-replicated partitions, partitions without leaders, minimum-ISR violations, disk space, request latency, producer errors, and controller health. Monitor **consumer lag**, the distance between a reader's progress and the log's end, alongside the age of unprocessed events. Offset distance alone is not a precise count of business events when offsets have gaps.

Retention must cover the intended outage and catch-up window. A consumer that processes more slowly than new events arrive cannot catch up without additional capacity or less work per event. Test recovery from both worker failure and lost storage; live copies alone do not preserve an independent historical backup.

### Archival and tiered storage

For an **independent archive**, export records to files in object storage such as Amazon S3, using an application consumer or an installed Kafka Connect sink connector, a component that exports Kafka data to another system (see [Move data with Kafka Connect](../Apache%20Kafka.%20Patterns/Readme.md#3-move-data-with-kafka-connect)). Give the archive its own retention policy, preserve the event IDs, keys, schemas, and source positions needed for replay, and advance export progress only after durable storage succeeds. Rehearse restoring those files into a new topic or application state. Export retries and replay still need duplicate handling; creating files alone does not establish a recovery procedure.

**Tiered storage** moves older, closed log segments to remote storage while Kafka continues to serve retained records through its normal fetch interface. It reduces the history that must remain on broker disks: `local.retention.ms` and `local.retention.bytes` govern the local tier, while `retention.ms` and `retention.bytes` govern the overall retained history. Remote segments still participate in Kafka's retention lifecycle, so that tier is not an independent historical backup.

Kafka 4.3 requires a configured **RemoteStorageManager** implementation, the plugin that handles remote log storage; the distribution does not include one. Its documented tiered-storage limitations also exclude compacted topics. Choose between longer Kafka history and an independent archive according to the required replay interface, retention ownership, and restore process.

## 3. Deployment topologies

Kafka separates **data storage** on brokers from **cluster metadata management** on controllers. Metadata describes objects such as topics, replica placement, and leaders. **KRaft** uses the Raft consensus protocol to keep controllers in agreement about metadata; Kafka 4.x does not require ZooKeeper.

### A local development server

One process can combine broker and controller roles with `process.roles=broker,controller`. It is useful for learning. With replication factor one, its partitions have no alternate copy; stopping the machine stops that setup. Several partitions on one broker add logical logs, not independent machines.

### Separate brokers and controllers

The upper row manages metadata. The lower row stores application records. Solid arrows show application data; dashed arrows show metadata coordination.

![kafka-kraft-topology.svg](images/kafka-kraft-topology.svg)

A production deployment commonly uses separate broker and controller processes. A **quorum** is the required set of participants for agreement. Three voting controllers need a majority of two to maintain the metadata quorum; five need three. Controller counts and partition replication factors are independent decisions: three controllers do not create three copies of every order event.

Distribute brokers and replicas across suitable failure locations. Different brokers lead different partitions and follow others, spreading load. More brokers provide useful capacity when partitions and their leadership are placed on them; adding a broker does not automatically split an existing partition or eliminate a hot key.

| Arrangement | What it adds | Main consideration |
|---|---|---|
| One combined node | Simple local setup | No independent failover capacity |
| Multiple brokers with a controller quorum | Partition capacity and replicated recovery | Broker health, quorum health, and replica placement all matter |
| Multiple clusters with mirroring | Regional or organizational separation | Replication lag and an application failover plan |

### Separate clusters and disaster recovery

**MirrorMaker 2** uses Kafka Connect to copy data between clusters. This is different from followers copying a leader inside one cluster. A source acknowledgment does not imply that the remote cluster already has the record.

Cross-cluster recovery needs decisions about missing recent events, client redirection, group-offset translation, and duplicate effects. Measure replication lag and rehearse the switch. Managed services can automate operations, but applications still need explicit ordering, retention, and retry contracts.

## 4. Placement: Kafka, Redis, databases

Choose what each layer owns. A **source of truth** is the authoritative state from which other views can be rebuilt. In this shop example, the order database owns accepted orders, Kafka carries their events, and downstream stores serve queries.

![kafka-data-placement.svg](images/kafka-data-placement.svg)

| Need | Appropriate role in this example |
|---|---|
| Accept an order and enforce business constraints | Database transaction in the order service |
| Retain changes for several independent readers | Kafka topic |
| Read an order by ID or search products | Query database or search index populated by a consumer |
| Cache a frequently read result or update a shared counter | Redis |
| Store a large report, image, or video | Object storage; send an object reference through Kafka |
| Deliver reusable web responses and files near users | Content delivery network (CDN) |

Kafka's durable log can instead be authoritative in a deliberately designed **event-sourced system**, where recorded events define state. [Rebuild state from an event log](../Apache%20Kafka.%20Patterns/Readme.md#7-rebuild-state-from-an-event-log) develops its history, concurrency, and recovery requirements. Enabling Kafka alone does not make a database-derived topic the owner of the database's facts.

A **materialized view** stores a derived result for convenient queries. Its consumer can lag, so accepting an order does not mean every search index and dashboard already includes it. Define what the user sees while those views catch up.

Kafka is useful when retained history, independent consumers, and streaming throughput justify operating it. A shared cache, a simple synchronous call, or a small job queue can be sufficient for narrower requirements. Choose the required behavior before the product; [§5](#5-when-kafka-is-the-wrong-tool) names workloads where Kafka is the wrong choice, and one guarantee that no message system provides.

## 5. When Kafka is the wrong tool

[§4](#4-placement-kafka-redis-databases) explains when Kafka earns its place: retained history, independent consumers, and streaming throughput. If your main requirement is one of the following, consider a simpler tool or a different Kafka setup.

| Requirement | Kafka's limitation | What to use |
|---|---|---|
| Strict global ordering | Ordering stops at the partition boundary | One Kafka partition, with sequential processing in each consumer group |
| Simple request–response | Publishing a request does not return the business result | HTTP or gRPC |
| Small workloads | Operating a cluster may cost more effort than the workload justifies | An existing database's job table or a managed queue such as Amazon SQS |
| One task per worker | Standard consumer groups assign partitions and track progress with offsets | RabbitMQ, Amazon SQS, or Kafka share groups |
| Exactly-once external effects | Kafka transactions cannot include an arbitrary payment or email API | Duplicate detection in database transactions or an API with idempotency support |

For a quick comparison of messaging options, follow your main requirement in the diagram below.

![rabbitmq-kafka-choice.svg](images/rabbitmq-kafka-choice.svg)

### Strict global ordering

A **global order** means every event belongs to one shared sequence. Kafka normally gives each partition its own sequence. If event A enters partition `0` and event B enters partition `1`, a consumer may process B first, even if A was created first.

**What to use:** if all relevant events must follow one sequence, put them in a **single-partition Kafka topic** and process them sequentially in each consumer group. This gives the order in which Kafka appends the events, not necessarily the order in which they happened in the real world. It also limits throughput to one partition and one assigned consumer per standard group.

If events only need to stay in sequence for each order, use `orderId` as the key and process each partition in order. Orders in different partitions can then run in parallel. See [the ordering boundary](#the-partition-is-the-ordering-boundary).

### Simple request–response

In **request–response**, the caller needs an answer now: checkout asks whether a coupon is valid. Kafka's producer acknowledgment only confirms the write according to its [acknowledgment settings](#replication-acknowledgments-and-the-isr); it does not contain the coupon service's answer. Returning that answer through Kafka needs a reply topic, an ID to match the reply to the request, and a timeout. A timeout also leaves the queued request available for later processing.

**What to use:** make a direct **HTTP or gRPC call**, with a timeout and failure handling. Keep Kafka for asynchronous follow-up work, such as publishing `OrderCreated` after checkout completes.

### Small workloads

A few hundred background jobs a day rarely justify operating a Kafka cluster on their own. Brokers, controllers, upgrades, and monitoring still need attention at low traffic.

**What to use:** if you already have PostgreSQL, a **job table** with one row per pending task may be enough. Insert the job and the related business change in one transaction so both commit together. Workers can use `SELECT ... FOR UPDATE SKIP LOCKED` to claim rows while skipping those another worker has locked. You still need to track completion and retries.

For a managed queue, consider **Amazon SQS**. Reconsider Kafka when retained history, replay, or independent readers become requirements, or when you already operate it for other workloads.

### One task per worker

In a **work queue**, available workers take individual tasks and confirm completion separately. A standard Kafka consumer group assigns whole partitions: with three partitions, a fourth consumer has no work. A slow task can also delay later records in its partition. Committed offsets track where processing should resume, rather than which individual tasks finished.

**What to use:** choose **RabbitMQ** for a work queue with per-message acknowledgments, or **Amazon SQS** for a managed queue where workers delete completed messages. Design tasks to tolerate redelivery.

If you already use Kafka, consider [**share groups**](#sharing-work-versus-independent-subscriptions). They let several consumers share a partition and acknowledge records individually, but give up ordered processing. A record's lock can expire and let another worker receive it, so long-running tasks need a suitable lock duration or lock renewal.

### Misconception: exactly-once external side effects

Kafka transactions can commit Kafka output records and consumed offsets together. They cannot include an arbitrary email or payment API. If a consumer charges a card and crashes before committing its offset, the next consumer may repeat the charge. Changing the message broker alone does not close this gap.

**What to use:** make the destination detect repeats through **idempotency**, meaning repeating the same operation has no additional effect:

- **Database change:** store the event ID under a unique constraint and apply the business change in the same transaction. If that ID already exists, skip the change.
- **Payment or other API call:** use an API that supports an idempotency key, and reuse the same key for every retry of that operation. Check how long the service remembers keys; keep retries within that window.

If the destination cannot detect duplicates, the broker cannot promise an exactly-once external effect. See [database writes and service calls](../Apache%20Kafka.%20Delivery%20and%20transactions/Readme.md#database-writes-and-service-calls).

## Check your understanding

Try answering each question before expanding its answer.

1. Keys A and B both map to partition P0. Is that valid, and what ordering does it give relative to P1? What would a one-partition topic change, and at what cost?

   <details>
   <summary>Answer</summary>

   Yes. Different keys can share P0 and its log order, but Kafka supplies no total order between P0 and P1. One partition supplies a total append order, with one leader's write path and at most one assigned consumer per standard group for that topic. It does not establish real-world time order.

   </details>

2. The `orders` topic has three partitions and four shipping consumers. Can all four receive partition assignments? How should analytics subscribe if it also needs every event?

   <details>
   <summary>Answer</summary>

   At most three can hold assignments to those partitions. Analytics needs a different group ID for independent consumption and progress.

   </details>

3. Replication factor is three, `min.insync.replicas=2`, and `acks=all`. How many copies must acknowledge with an ISR of three? Of two? What happens with one?

   <details>
   <summary>Answer</summary>

   All three, then both. With only one in-sync copy, the minimum is not met and these writes fail. The minimum does not reduce `all` to a fixed count of two.

   </details>

4. The leader has record `16`, but the high watermark is still `16`. Can `read_uncommitted` read it, or can the group's committed offset make it visible? How does this watermark differ from an event-time watermark? What does a Streams window's grace extend?

   <details>
   <summary>Answer</summary>

   No: reads must stay below the high watermark. Replication must advance it beyond `16`; a group's committed offset cannot make unreplicated data visible. This is an offset boundary, whereas an event-time watermark estimates timestamp progress. Streams grace extends acceptance of late updates to an existing window, not that window's event-time membership.

   </details>

5. Can consuming a record protect it from deletion? Does compaction preserve every event, and does it renumber surviving offsets?

   <details>
   <summary>Answer</summary>

   No. Cleanup is independent of consumption. Compaction can remove superseded events while retaining latest keyed state; surviving offsets keep their original numbers. A full-history rebuild needs the required history still retained.

   </details>

6. Does a quorum of three KRaft controllers create three copies of every order record?

   <details>
   <summary>Answer</summary>

   No. Controllers replicate metadata. Application-record copies depend on each topic's replication factor and broker placement.

   </details>

7. Why can one partition per metric name become expensive even when most names have low traffic?

   <details>
   <summary>Answer</summary>

   Every replica adds logs, indexes, metadata, and operating-system resources, and more partitions add coordination and recovery work. Many metric-name keys can share a bounded partition count sized for measured capacity and parallelism.

   </details>

8. Does moving old segments to Kafka's remote tier preserve an independent backup? How would you create an archive with separate retention?

   <details>
   <summary>Answer</summary>

   No. Kafka retention still governs remote segments. Export records and replay metadata to independently retained files, checkpoint durable exports, and test restoration; the archive's own storage policy must preserve the required history.

   </details>

9. The leader and one live follower start at `13`, but a second live follower still starts at `10`. What is the low watermark, and is a request to delete records below `13` complete? Would being outside the ISR exclude that second live follower from the calculation?

   <details>
   <summary>Answer</summary>

   The low watermark is `min(13, 13, 10) = 10`, so deletion below `13` is not complete. The leader uses it to track completion of administrative record deletion across live replicas. A live follower outside the ISR still counts; a follower on a broker no longer considered alive does not. This boundary is separate from a group's committed offset and the replication high watermark.

   </details>

10. Checkout must tell a customer immediately whether a coupon is valid. What does a completed `send()` future tell checkout? What happens to the request if checkout times out first?

    <details>
    <summary>Answer</summary>

    Only that the write satisfied the producer's `acks` setting, not that any service processed it. An answer over Kafka needs a reply topic, a correlation ID, and a timeout. If checkout times out, the request stays in the log; the coupon service can still process it and reply after checkout has stopped waiting. A direct call still needs a timeout, but no reply topic or correlation ID, and a call that cannot reach the service fails rather than waiting in a log.

    </details>

11. Image resizes take 1–30 seconds, and the topic has three partitions. Why can a fourth standard-group worker sit idle while resizes wait? Why can't a worker that finished record `43` commit past it while record `42` still runs? Which Kafka feature targets this workload?

    <details>
    <summary>Answer</summary>

    A standard group assigns whole partitions, so at most three workers hold assignments, and a slow record delays the later records in its partition. A committed offset is a restart position: committing `44` would skip the unfinished record `42` after a restart. Share groups let several consumers take records from one partition and acknowledge each record individually, giving up record ordering. A resize that outlasts the 30-second default lock must renew it, or another consumer receives the record and repeats the resize.

    </details>

12. A consumer charges a card through a payment API, then crashes before committing its offset. Do Kafka transactions prevent a second charge? What does?

    <details>
    <summary>Answer</summary>

    No. A Kafka transaction commits Kafka output together with consumed offsets; the payment API is outside it, so the replacement resumes from the older offset and can charge again. The charge must be safe to repeat, through the payment service's own idempotency contract, such as a stable key derived from the event ID.

    </details>

# Sources

- [Apache Kafka 4.3.0: Java and Scala build requirements](https://github.com/apache/kafka/blob/4.3.0/README.md)
- [Apache Kafka introduction: events, topics, partitions, and retention independent of consumption](https://kafka.apache.org/43/getting-started/introduction/)
- [ProducerRecord API: record fields, partition selection, and timestamps](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/producer/ProducerRecord.html)
- [ConsumerRecord API: topic, partition, offset, key, and value](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/ConsumerRecord.html)
- [Kafka design: delivery guarantees, log storage, pull consumption, replication, transactions, share groups, and compaction](https://kafka.apache.org/43/design/design/)
- [KafkaProducer API: asynchronous sends, retry idempotence, and transactions](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/producer/KafkaProducer.html)
- [Kafka 4.3.0 partition log: last stable offset and read-committed visibility](https://github.com/apache/kafka/blob/4.3.0/storage/src/main/java/org/apache/kafka/storage/internals/log/UnifiedLog.java#L671-L685)
- [Producer configuration: acknowledgments, idempotence, transaction identity, and timeouts](https://kafka.apache.org/43/configuration/producer-configs/)
- [KafkaConsumer API: group assignments, committed offsets, out-of-range recovery, and beginning/end offsets](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
- [ConsumerRecord API: a record's offset within its partition](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/ConsumerRecord.html#offset())
- [Kafka 4.3.0 log implementation: log start offset and next-append log end offset](https://github.com/apache/kafka/blob/4.3.0/storage/src/main/java/org/apache/kafka/storage/internals/log/UnifiedLog.java)
- [Kafka Admin API: deleting records below an exclusive partition offset](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/admin/Admin.html#deleteRecords(java.util.Map))
- [DeletedRecords API: the low watermark returned after deletion](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/admin/DeletedRecords.html)
- [KIP-107: log start offsets, deletion progress across live replicas, and deferred physical cleanup](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/67636826/KIP-107+Add+deleteRecordsBefore+API+in+AdminClient)
- [Kafka 4.3.0 partition implementation: low watermark, live replicas, and completion of deletion requests](https://github.com/apache/kafka/blob/4.3.0/core/src/main/scala/kafka/cluster/Partition.scala#L1055-L1080)
- [Kafka distribution: group coordinators and compacted offset storage](https://kafka.apache.org/43/implementation/distribution/)
- [Consumer configuration: offset reset, automatic commits, polling, and isolation](https://kafka.apache.org/43/configuration/consumer-configs/)
- [KafkaShareConsumer API: shared partitions, acquisition locks, individual record acknowledgment, lock renewal, and relaxed ordering](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaShareConsumer.html)
- [Group configuration: share-group lock duration and delivery-attempt limit](https://kafka.apache.org/43/configuration/group-configs/)
- [Kafka 4.3 upgrade notes: share groups production-ready in 4.2 for records processed one at a time](https://kafka.apache.org/43/getting-started/upgrade/)
- [Consumer rebalance protocol: incremental assignment and migration](https://kafka.apache.org/43/operations/consumer-rebalance-protocol/)
- [Topic configuration: cleanup, retention, minimum ISR, and file synchronization](https://kafka.apache.org/43/configuration/topic-configs/)
- [Eligible leader replicas: safe election candidates and strict minimum ISR](https://kafka.apache.org/43/operations/eligible-leader-replicas/)
- [Basic Kafka operations: partition expansion, placement, replication, and group progress](https://kafka.apache.org/43/operations/basic-kafka-operations/)
- [Hardware and operating systems: storage, cache, and partition resource costs](https://kafka.apache.org/43/operations/hardware-and-os/)
- [Monitoring: broker, controller, producer, consumer, and connector metrics](https://kafka.apache.org/43/operations/monitoring/)
- [Kafka tiered storage: remote segments, retention, required plugins, and limitations](https://kafka.apache.org/43/operations/tiered-storage/)
- [KRaft: broker/controller roles, quorum size, and deployment considerations](https://kafka.apache.org/43/operations/kraft/)
- [KRaft versus ZooKeeper: metadata management and separated process roles](https://kafka.apache.org/43/getting-started/zk2kraft/)
- [Broker configuration: replication controls, transaction-state durability, and maximum transaction timeout](https://kafka.apache.org/43/configuration/broker-configs/)
- [Cross-cluster mirroring: MirrorMaker 2, topology, lag, and consumer migration](https://kafka.apache.org/43/operations/geo-replication-cross-cluster-data-mirroring/)
- [Kafka Connect overview: reusable integration with external systems](https://kafka.apache.org/43/kafka-connect/overview/)
- [Kafka Connect user guide: workers, connectors, data formats, errors, and delivery guarantees](https://kafka.apache.org/43/kafka-connect/user-guide/)
- [Kafka Streams core concepts: windows, event time, and processing state](https://kafka.apache.org/43/streams/core-concepts/)
- [Apache Beam programming guide: event-time watermarks and late data](https://beam.apache.org/documentation/programming-guide/#watermarks-and-late-data)
- [Kafka Streams ProcessingContext: per-task stream time](https://kafka.apache.org/43/javadoc/org/apache/kafka/streams/processor/api/ProcessingContext.html#currentStreamTimeMs())
- [Kafka Streams TimeWindows: window boundaries and grace periods](https://kafka.apache.org/43/javadoc/org/apache/kafka/streams/kstream/TimeWindows.html)
- [PostgreSQL transactions: committing several changes atomically](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [PostgreSQL constraints: enforcing unique event identities](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-UNIQUE-CONSTRAINTS)
- [PostgreSQL SELECT locking clause: `SKIP LOCKED` for multiple consumers of a queue-like table](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
- [Spring for Apache Kafka `ReplyingKafkaTemplate`: reply topics, echoed correlation IDs, and reply timeouts](https://docs.spring.io/spring-kafka/reference/kafka/sending-messages.html#replying-template)
- [RFC 9110 HTTP Semantics: a request/response protocol in which the server responds to the client's request](https://www.rfc-editor.org/rfc/rfc9110.html#section-3.4)
- [gRPC core concepts: request–response calls, deadlines, and failures](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [RabbitMQ work queues: distributing tasks and acknowledging completion](https://www.rabbitmq.com/tutorials/tutorial-two-python)
- [Amazon SQS standard queues: background tasks and at-least-once delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- [Amazon SQS visibility timeout: deleting completed messages and handling redelivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [Stripe idempotent requests: safely retrying API operations and key retention limits](https://docs.stripe.com/api/idempotent_requests)
- [Redis data types: shared application state and counters](https://redis.io/docs/latest/develop/data-types/)
- [Amazon S3 objects: storing bytes under object keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingObjects.html)
- [Confluent S3 sink connector: exporting Kafka records to object files](https://docs.confluent.io/kafka-connectors/s3-sink/current/overview.html)
- [Amazon S3 Lifecycle: independent object retention, transitions, and expiration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [Amazon CloudFront: delivering web content through edge locations](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)

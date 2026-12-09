# Apache Kafka. Patterns

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**A pattern is a proven way to use Kafka for one business need. This article walks through seven of them in one online shop.** A customer places order 42. The order service saves it, and an `OrderCreated` event with the ID `evt-901` goes to the `orders` topic. Shipping, analytics, search, and a dashboard each need something from that event.

You should already know topics, partitions, offsets, and consumer groups from [Apache Kafka](../Apache%20Kafka/Readme.md). Every section answers the same four questions: what the shop needs, what goes into Kafka, where the data lives, and which trap needs a decision from you. They run from simplest to most demanding, not from most to least common.

1. [Let services react independently](#1-let-services-react-independently)
2. [Absorb a burst of traffic](#2-absorb-a-burst-of-traffic)
3. [Move data with Kafka Connect](#3-move-data-with-kafka-connect)
4. [Count events as they arrive](#4-count-events-as-they-arrive)
5. [Publish database changes with an outbox](#5-publish-database-changes-with-an-outbox)
6. [Rebuild a view and park failed records](#6-rebuild-a-view-and-park-failed-records)
7. [Rebuild state from an event log](#7-rebuild-state-from-an-event-log)

## 1. Let services react independently

**The need.** After order 42 is accepted, shipping arranges delivery and analytics updates its demand statistics. If analytics is down for an hour, shipping should not wait for it.

Read the diagram from left to right. The triangles under each partition mark where each group will read next: shipping is at the end, and analytics is still back at its saved offsets.

![kafka-independent-consumers.svg](images/kafka-independent-consumers.svg)

**In Kafka.** Shipping and analytics read `orders` as two separate consumer groups. Each group keeps its own committed offsets, so each moves through the topic at its own pace. Several shipping instances inside the `shipping` group share that group's partitions.

**Where the data lives.** Each service writes to its own database. A public API reads those databases to show the order's status.

**The trap.** Reading the same event does not make shipping and analytics one transaction. A cancellation that arrives later, a repeated event, and a consumer outage each need explicit business handling. Partition order alone does not enforce workflow rules in another system.

## 2. Absorb a burst of traffic

**The need.** The shop's monitoring agents send measurements. During a surge they send far more than the time-series database, a store built for timestamped values, can write. The agents should still get a quick "accepted".

Read the top row from left to right, then the chart below it. The red line is the number of unread records: it rises during the burst and falls during the catch-up.

![kafka-ingestion-buffer.svg](images/kafka-ingestion-buffer.svg)

**In Kafka.** Producers append to a `measurements` topic. The ingestion service answers "accepted" only after a write with `acks=all` and a suitable `min.insync.replicas` succeeds. That answer means Kafka holds enough copies. It does not mean the database has the measurements yet.

With 6,000 records per second arriving and the consumer writing 2,000, a 30-second burst leaves 4,000 × 30 = 120,000 unread records. If arrivals then drop to 1,000 per second, the backlog shrinks by 1,000 per second and clears in 120 seconds.

**Where the data lives.** Kafka holds the pending input. The consumer pulls batches at the rate the database can take. The same setup lets ingestion continue through a short database outage.

**The trap.** A buffer buys time, not unlimited capacity. Retention deletes records on schedule whether or not anyone has read them, so it must cover the burst or outage plus the catch-up time. Watch the age of the oldest unread record as well as the lag. If arrivals stay at or above the processing rate, the backlog never drains. More consumers help only when there are enough partitions and the database can take the extra load.

## 3. Move data with Kafka Connect

**The need.** A merchant updates product 7. A little later, search shows the new version.

Follow the numbered steps 1 to 6, from the merchant's change, through the source connector and the topic, to the sink connector, the search store, and the shopper.

![kafka-connect.svg](images/kafka-connect.svg)

**In Kafka.** Kafka Connect runs ready-made connectors, so you do not write this plumbing yourself. A **source connector** brings outside data into Kafka. A **sink connector** copies Kafka data out to another system. **Change data capture (CDC)** reads committed database changes; Debezium is a source connector that does this. Connectors run as tasks inside Connect worker processes, which are separate from the brokers.

**Where the data lives.** The product database stays the source of truth. The search store is a derived view and can lag behind it.

**The trap.** "We use Connect" does not mean every destination receives each change exactly once. Check each connector's recovery behavior and the destination's write behavior. Also check the **schema**, the agreed fields and types: a replay can meet old schemas long after the producer changed.

The full source-to-sink walkthrough is in [Apache Kafka. Connect](../Apache%20Kafka.%20Connect/Readme.md).

## 4. Count events as they arrive

**The need.** A merchant dashboard shows orders per minute, updated live.

Read the top of the diagram from left to right. Orders come in, an application groups them by merchant and minute, and the counts go out to another topic. The timeline at the bottom shows the grace period explained below.

![kafka-stream-processing.svg](images/kafka-stream-processing.svg)

**In Kafka.** **Kafka Streams** is a Java library for filtering, joining, and counting Kafka records. It runs inside your application, not on the brokers. The application reads `orders`, groups them by merchant and by a one-minute **window** (a time interval), and writes the counts to `order-counts`.

Orders can arrive late, after newer ones. A window's **grace period** says how long late orders may still update it. Here it is 30 seconds:

```java
builder.stream("orders", Consumed.with(Serdes.String(), Serdes.String()))
    .groupByKey()                     // key = merchant ID
    .windowedBy(TimeWindows.ofSizeAndGrace(
        Duration.ofMinutes(1), Duration.ofSeconds(30)))
    .count()                          // kept in the state store
    .toStream((window, n) -> window.key() + "@" + window.window().startTime())
    .to("order-counts", Produced.with(Serdes.String(), Serdes.Long()));
```

An order stamped `12:00:50` still counts toward the 12:00 window until Streams moves past `12:01:30`; after that it is dropped. Streams measures this with **stream time**, the newest record timestamp it has seen, not with the wall clock.

**Where the data lives.** Streams keeps the counts in local state and records each change in a Kafka changelog topic, so a replacement instance can rebuild them. A downstream service can copy the counts into a store that the dashboard queries.

**The trap.** After a crash, replaying records into a naive counter can count an order twice. Setting `processing.guarantee=exactly_once_v2` makes Kafka input offsets, state, and output commit together. It does not cover calls to outside APIs, and it does not remove duplicate events that were already in the input. [Apache Kafka. Streams](../Apache%20Kafka.%20Streams/Readme.md) covers windows and recovery in depth.

## 5. Publish database changes with an outbox

**The need.** The customer submits order 42 and immediately sees "Order accepted". Shipping must hear about it, even if the order service crashes a moment later.

The service could save the order and then send to Kafka, but those are two separate writes. A crash between them loses the event. The top strip of the diagram shows that failure. [Transactional Outbox](../Patterns.%20Transactional%20Outbox/Readme.md) solves it. Below the strip, read the numbered steps: one database transaction, the relay, Kafka, then the consumer.

![kafka-outbox.svg](images/kafka-outbox.svg)

**In Kafka.** In one database transaction the service saves the order row and an **outbox row**, a note that says "publish `evt-901`". Both commit, or neither does. After the commit, a **relay**, a small process that reads unsent outbox rows, publishes each one to `orders`, keyed by `orderId`, then marks it sent. The relay can be CDC from [section 3](#3-move-data-with-kafka-connect); Debezium can route outbox rows this way.

**Where the data lives.** The database owns the order and the pending publication. Kafka keeps the published event. Each downstream service owns its own result. Monitor how long rows stay unpublished.

**The trap.** The outbox makes sure the event is published at least once, not exactly once. A relay that retries can publish `evt-901` twice, so keep the event ID the same across retries. The consumer saves `evt-901` in the same local transaction as its business change, and skips any event ID it has already processed.

## 6. Rebuild a view and park failed records

**The need.** A bug in the search indexer is fixed. The corrected index should include every product event published before the fix.

Panel A of the diagram shows the rebuild. Panel B shows the two choices for a record that keeps failing, described under **The trap** below.

![kafka-replay-dead-letter.svg](images/kafka-replay-dead-letter.svg)

**In Kafka.** Start a new consumer group, or reset an existing group's offsets, and read the retained records again. A topic with full retention replays the whole history. A compacted topic keeps only the latest record for each key, so it rebuilds current state, not history. The retention diagram in [Apache Kafka](../Apache%20Kafka/Readme.md#retention-and-compaction) shows the difference.

**Where the data lives.** Build into a new index next to the old one, compare the results, then switch queries over. If the original events also sent emails, the rebuild must not email customers again.

**The trap.** A **poison record** fails every time it is processed. Retrying it in place keeps the order but blocks that partition. Moving it to a retry topic or a **dead-letter topic**, which holds failed records for investigation, lets the partition move on but can break the original order. The standard consumer does neither for you; your application or connector chooses. Keep the event ID and the error, name who fixes it, and confirm the failed record was saved before moving past it.

## 7. Rebuild state from an event log

**The need.** The order system shows order 42's current state, and an auditor can see every change that led there.

This is **event sourcing**: the accepted events, not a database table, are the source of truth. Panel 1 of the diagram shows the normal flow, including a rejected command. Panel 2 shows recovery from a snapshot.

![kafka-event-sourcing.svg](images/kafka-event-sourcing.svg)

**In Kafka.** A **command**, such as `CreateOrder`, asks for a change. Business rules check it. If it is accepted, the service appends an **event**, an accepted fact such as `OrderCreated`. A log of commands alone cannot rebuild state, because it does not say which commands were rejected. Applying the same events in the same order to the same starting state must always give the same result. Keep stable event IDs, entity keys, versions, and schemas that you can still read later.

**Where the data lives.** A **snapshot** saves derived state together with the position it covers. Restore the snapshot through position `100`, then apply events from `101` onward. With several partitions, a snapshot needs a position for each partition, because Kafka has no single topic-wide offset. Query views built from the events can lag behind them (the CQRS pattern).

**The trap.** Kafka orders appends, but it does not check expected versions, validate business rules, or let you query one order's events the way an event store does. Your application must stop two writers from appending conflicting changes. A snapshot speeds up recovery but does not replace the full history when an audit needs every change. Replay must not repeat payments or emails.

## Check your understanding

Try answering each question before expanding its answer.

1. Shipping and analytics both read `orders`. Analytics is down for an hour. Does shipping wait? Where does analytics resume?

   <details>
   <summary>Answer</summary>

   No. They are separate consumer groups with separate committed offsets, so shipping keeps going. Analytics resumes from its own committed offset, provided retention still holds those records.

   </details>

2. A burst leaves 120,000 unread records. Arrivals then run at 1,000 records per second and the consumer handles 2,000. How long does catch-up take? Can records expire before it finishes?

   <details>
   <summary>Answer</summary>

   The backlog shrinks by 1,000 records per second, so catch-up takes 120 seconds. Yes: retention does not wait for the consumer, so it must cover the delay plus the catch-up time.

   </details>

3. In the product-to-search example, what does each Connect connector do, and where do its tasks run?

   <details>
   <summary>Answer</summary>

   The source connector brings database changes into Kafka; the sink connector copies records to the search store. Their tasks run in Connect worker processes, outside the brokers.

   </details>

4. A one-minute window covers 12:00 to 12:01 with 30 seconds of grace. An order stamped `12:00:50` arrives when stream time is `12:01:20`. Does it count? What if stream time is already `12:01:40`?

   <details>
   <summary>Answer</summary>

   At `12:01:20` it still updates the 12:00 window, because grace runs until `12:01:30`. At `12:01:40` grace has passed, so Streams drops it as too late.

   </details>

5. Does an outbox guarantee that `evt-901` is published only once? How does a consumer avoid applying it twice?

   <details>
   <summary>Answer</summary>

   No. Relay retries can publish it twice. The consumer stores the event ID in the same local transaction as its business change and skips IDs it has already processed.

   </details>

6. One record keeps failing. What do you trade when you retry it in place versus moving it to a dead-letter topic?

   <details>
   <summary>Answer</summary>

   Retrying in place keeps the order but blocks the partition. A dead-letter topic lets the partition move on but can break the order, and someone must own fixing the parked record.

   </details>

7. How does an event log differ from a command log? What must a snapshot store besides the state?

   <details>
   <summary>Answer</summary>

   Commands request changes; events record the changes that were accepted. A snapshot must store the stream position, or the position in each partition, that its state covers, so replay starts right after it.

   </details>

# Sources

- [Apache Kafka introduction: events, topics, partitions, and retention independent of consumption](https://kafka.apache.org/43/getting-started/introduction/)
- [Apache Kafka use cases: messaging, buffering, processing, and event sourcing](https://kafka.apache.org/uses/)
- [KafkaConsumer API: group assignments, committed offsets, and offset resets](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
- [Producer configuration: acknowledgments and idempotence](https://kafka.apache.org/43/configuration/producer-configs/)
- [Topic configuration: cleanup, retention, and minimum ISR](https://kafka.apache.org/43/configuration/topic-configs/)
- [Queue-based load leveling: buffering bursts and bounding downstream load](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling)
- [Kafka Connect overview: reusable integration with external systems](https://kafka.apache.org/43/kafka-connect/overview/)
- [Kafka Connect user guide: workers, connectors, data formats, errors, and delivery guarantees](https://kafka.apache.org/43/kafka-connect/user-guide/)
- [Kafka Streams core concepts: windows, event time, and processing state](https://kafka.apache.org/43/streams/core-concepts/)
- [Kafka Streams ProcessingContext: per-task stream time](https://kafka.apache.org/43/javadoc/org/apache/kafka/streams/processor/api/ProcessingContext.html#currentStreamTimeMs())
- [Kafka Streams TimeWindows: window boundaries and grace periods](https://kafka.apache.org/43/javadoc/org/apache/kafka/streams/kstream/TimeWindows.html)
- [Kafka Streams architecture: tasks, local state, and recovery](https://kafka.apache.org/43/streams/architecture/)
- [Kafka Streams configuration: exactly-once processing and state durability](https://kafka.apache.org/43/streams/developer-guide/config-streams/)
- [AWS transactional outbox: database changes and reliable eventual publication](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [Debezium outbox event router: event identity, entity keys, and routing](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- [Event sourcing: accepted events, replay, snapshots, concurrency, and event-store requirements](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)
- [CQRS: separating models for changes and queries](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)

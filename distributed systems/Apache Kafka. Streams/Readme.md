# Apache Kafka. Streams

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Kafka Streams is a library for processing Kafka records as they arrive. It runs inside your application.** Imagine a shop that records every order. The sales team wants a feed of orders over $100. The shop can keep its full order history and run a small application that reads every order and publishes just the large ones to a second feed.

That filter can decide what to do by looking at one order. Counting orders takes memory of earlier orders. Sending a reminder ten minutes later also takes a clock.

1. [Where Kafka Streams runs](#1-where-kafka-streams-runs)
2. [Which orders reach the large-order feed](#2-which-orders-reach-the-large-order-feed)
3. [How a stream becomes a count](#3-how-a-stream-becomes-a-count)
4. [How tasks share work and recover](#4-how-tasks-share-work-and-recover)
5. [When a reminder becomes due](#5-when-a-reminder-becomes-due)
6. [Choosing a tool and a processing guarantee](#6-choosing-a-tool-and-a-processing-guarantee)

## 1. Where Kafka Streams runs

A **record** is one message. A **topic** is a named collection of records. The checkout service acts as a **producer** when it writes an order to a topic. A dashboard acts as a **consumer** when it reads a topic. Kafka servers, called **brokers**, store the records so several applications can read them independently.

A Streams application plays both roles. Follow the diagram from left to right. The application reads from `orders`, updates a count, and writes the result to `order-counts`. The middle box runs in your application's Java Virtual Machine (JVM). The blue boxes are topics on the brokers.

![streams-architecture.svg](images/streams-architecture.svg)

The bottom box matters when an answer depends on previous records. The application can keep a count locally and record its changes in a Kafka topic called a **changelog**. If the application loses its local copy, Streams can rebuild it from those changes.

You add the `org.apache.kafka:kafka-streams` library to your application and deploy it like any other Java application. If you stop every copy, Kafka can still accept orders. The count catches up when the application runs again, provided Kafka still holds the records it needs.

## 2. Which orders reach the large-order feed

The shop publishes each order amount to `order-amounts`. The record's **key** identifies the order and its **value** holds the amount in cents. A topic has one or more **partitions**. Each partition is an ordered sequence, and an **offset** identifies a record's position within that partition.

Read the left box as three orders in one partition. A, B, and C cost 50, 150, and 250 dollars respectively. Follow B across the diagram. Its key and amount reach `large-orders`, where it gets offset `0` in the new, initially empty output partition. Its input offset was `41`.

![streams-filtering.svg](images/streams-filtering.svg)

The application reads all three records and writes B and C. A stays at input offset `40` for as long as the topic retains it. The dashboard now reads only B and C. A standard Kafka consumer subscribes to topics and fetches records from partitions. To select by amount, some application must read the values and test them.

### The filter in Java

A **topology** is the set of processing steps you connect. In Java, you can describe those steps with methods like `stream`, `filter`, and `to`. Kafka calls this its **domain-specific language (DSL)**.

This Java fragment defines the large-order topology. It assumes the producer encoded order IDs as strings and amounts as binary `Long` values. A **Serde** tells Streams how to convert between a Java value and Kafka's bytes.

```java
StreamsBuilder builder = new StreamsBuilder();

KStream<String, Long> orders = builder.stream(
    "order-amounts",
    Consumed.with(Serdes.String(), Serdes.Long())
);

orders
    .filter((orderId, cents) -> cents != null && cents > 10_000L)
    .to("large-orders", Produced.with(Serdes.String(), Serdes.Long()));
```

`stream` reads the input as a `KStream<String, Long>`, a stream of individual orders. For each order, `filter` passes the key and amount to a function called a **predicate**. If the amount is present and greater than 10,000 cents, the predicate returns true and `to` writes that order to the output topic. An order for exactly $100 produces no output. Streams can still **commit** its progress, saving the position from which to resume reading.

To run this topology, create the input and output topics, set `bootstrap.servers` to broker addresses, and give the application an `application.id` such as `large-order-filter`. Build the topology and start a `KafkaStreams` instance with those settings.

<details>
<summary>Can two consumers split orders by amount?</summary>

In a standard consumer group, members divide the partitions. When one member skips a small order, Kafka has no rule to pass it to a member that wants small orders. If two services need different selections, each can read the original topic in its own group, or one Streams application can publish a topic for each selection. The DSL also offers `filterNot` to keep records for which a predicate returns false.

Kafka's share groups support releasing a record for another delivery attempt. That makes the record available again to the group as a whole. A release cannot select the next reader by amount.

</details>

## 3. How a stream becomes a count

The large-order filter is **stateless** because it can decide whether to keep B without knowing anything about A. Now suppose the shop wants to know how many orders *each merchant* receives per minute. This computation is **stateful** because each new order changes a count accumulated from earlier orders.

Use the shop's full `orders` records for this calculation. They include a merchant and the time of purchase. Group the orders by merchant and use a one-minute **window**, an interval that tells Streams which orders to count together. Suppose A, B, and C arrive in the order shown.

| Order | Merchant | Time of purchase | Count that changes |
|---|---|---|---|
| A | Oak Books | 12:00:10 | Oak Books, 12:00 minute → 1 |
| B | Oak Books | 12:00:45 | Oak Books, 12:00 minute → 2 |
| C | Oak Books | 12:01:05 | Oak Books, 12:01 minute → 1 |

**A stream answers “what happened?” A table answers “what is the current value for this key?”** In the input `KStream`, A and B are two purchases even after both are keyed by Oak Books. The result of the count is a `KTable`, an evolving table. Its key here is the merchant *and* the minute. B updates the same row from 1 to 2. C starts a second row. A table update with a `null` value deletes its row and is called a **tombstone**.

### Which minute gets a late order?

Suppose a fourth Oak Books order arrives after C, but the purchase happened at 12:00:50. The purchase time is its **event time**. The time the application handles it is its **processing time**. If the producer uses purchase time as the record timestamp, this order belongs in the 12:00 minute.

To decide whether that minute is still open, each **task** (the worker responsible for a set of input partitions) tracks the greatest record timestamp it has processed. This is its **stream time**. After C, stream time is 12:01:05. The older order cannot move it backward. A **grace period** keeps the window open for late updates. With 30 seconds of grace after the window ends at 12:01:00, the task can still raise the 12:00 count from 2 to 3.

### What a join adds to an order

Suppose an order carries only the merchant ID, and the dashboard needs the shop name. A **join** matches records by a common field. The application can keep a separate table of merchant details keyed by ID. When an order arrives, Streams looks up the matching row locally and adds “Oak Books” to the outgoing order.

## 4. How tasks share work and recover

An **instance** is a running copy of the application. Copies with the same `application.id` divide the tasks among themselves. A different ID identifies an independent application with its own progress.

Suppose the filter reads one topic with three partitions. Streams creates three tasks for this simple topology. One instance can run all three. With three instances, each can run one. Starting a fourth leaves one instance without active filtering work. If another instance stops, Streams can move its task to a surviving instance. A change in task assignments is called a **rebalance**.

### Why the key matters

With Kafka's default keyed partitioning, records with the same key go to the same partition while the partition count stays fixed. If checkout uses the order ID as the key, A and B can land in different partitions even though both are for Oak Books. Two tasks would then each see only part of the merchant's sales.

Grouping by merchant solves that problem. Streams can write the orders to an internal **repartition topic** using the merchant ID as the new key. When Streams reads them back, one task sees all of Oak Books' orders and can count them together. For the merchant-name join, both inputs need matching partition counts and rules so each order reaches the task holding the merchant's row.

Adding instances can spread different merchants across tasks. One very busy merchant, called a **hot key**, still has one owner for this count. The large-order filter avoids repartitioning altogether because the amount test works with the original keys.

### How a replacement gets its counts back

Each task holds its counts in a local **state store** on the instance running it. With changelogging enabled, a new owner reads saved changes from Kafka to restore missing state before it resumes counting. You can also set `num.standby.replicas` above its default of `0` to keep a backup copy of logged state on another instance. Less state then needs to be restored at takeover. The stateless filter has no counts to back up.

## 5. When a reminder becomes due

The shop wants to publish a reminder ten minutes after receiving a request. For a request received at 12:00, that makes the deadline 12:10. A request for a particular time, such as 15:00, supplies the deadline directly. In both cases the application must remember what to publish and when.

Giving the input record a timestamp of 12:10 does **not** make Kafka hold it until then. Under Kafka 4.3's default `CreateTime` settings, a broker whose clock reads 12:00 can accept that timestamp. A consumer can read the record as soon as normal Kafka visibility rules allow. The default limit on future timestamps is one hour (`message.timestamp.after.max.ms`), so a timestamp a day ahead is rejected. With `LogAppendTime`, the broker stamps the record with its own append time.

### Store the deadline and check the clock

Use the **Processor API** when you need custom record handling and timed checks. When a request arrives, your `process(record)` method saves the reminder ID, message, and deadline (`dueAt`) in a persistent state store backed by a changelog. Other consumers can already read the request. Only the reminder output is delayed.

Read across the three snapshots for reminder A. At 12:09 it is still pending. If the next check runs at 12:11, the processor finds A because `dueAt ≤ now`. It forwards the saved message toward the output topic and removes the pending entry. Checking only for an exact match would miss A.

![streams-delayed-output.svg](images/streams-delayed-output.svg)

The processor registers a **callback**, a function Streams will call later. Streams calls a periodic callback a **punctuator**. This Java fragment goes inside the processor's `init(context)` method.

```java
context.schedule(
    Duration.ofSeconds(30),
    PunctuationType.WALL_CLOCK_TIME,
    now -> checkDueRecords(now)
);
```

The 30-second interval sets how often to *look*. Each reminder's saved deadline sets when it is *due*. You write `checkDueRecords` to find every entry due by `now`, forward it with `context.forward(...)`, and remove it. The callback receives the time in milliseconds, so it retrieves the messages themselves from the store.

### Why the choice of clock matters

| Clock | What happens if orders stop arriving? | Example |
|---|---|---|
| `STREAM_TIME` | Time stays at the largest record timestamp the task has processed. | Check progress through a day of historical orders during replay. |
| `WALL_CLOCK_TIME` | The system clock keeps moving. A running task can check deadlines even with idle input. | Publish a reminder ten real minutes after receipt. |

Wall-clock checks are best effort. A busy processing thread can run a check late, and Streams skips missed ticks. If the application is down at 12:10, its first check after it restarts and restores its state can release A. Calling `Thread.sleep()` would block other work on the same thread and leave the process responsible for remembering the reminder.

For a dashboard that only needs a final count, `KTable.suppress(untilWindowCloses(...))` can hold back updates until a window closes. The related `untilTimeLimit(...)` uses stream time and can replace a buffered update with a newer value for the same key without restarting the timer. A reminder queue needs to retain each individual reminder until its wall-clock deadline.

## 6. Choosing a tool and a processing guarantee

| What the shop needs | A suitable choice |
|---|---|
| One service reads orders and acts on the large ones | A regular consumer can check the amount itself. |
| Several services need the same large-order feed, or a dashboard needs running counts | A Streams application publishes a shared result so that each consumer can read it directly. |
| Copy a database table into Kafka using an existing connector | Kafka Connect runs the connector that moves the data. |
| Manage recurring reminders, cancellations, and long deadlines | A durable job scheduler can manage those jobs. The Streams design above is useful when reminders are already part of a Kafka processing application. |

### What a retry can repeat

Suppose the application writes A to the reminder output topic, then crashes before it records that A is no longer pending. With the default **at-least-once** processing, the restored task can find A still pending and publish it again. With `processing.guarantee=exactly_once_v2`, Streams commits its Kafka output, logged state changes, and input progress together. After recovery, the output topic contains one committed reminder for this request. A consumer configured with `isolation.level=read_committed` skips records from aborted attempts.

A separate email service still needs a way to recognize a reminder it already sent, such as keeping track of reminder IDs. Likewise, if checkout publishes two distinct input records for the same purchase, Streams processes both. Counting the purchase once requires a business rule that recognizes its order ID.

In operation, watch how far processing has fallen behind the input (**lag**), how much disk the state stores use, and how long a task takes to restore. For reminders, the age of the oldest overdue entry tells you how late a customer might be notified.

## Check your understanding

1. The shop stops its Streams application while checkout keeps writing orders. What happens to the input and the dashboard count?

   <details>
   <summary>Answer</summary>

   The brokers keep storing orders. The count stops updating until the application runs again and processes the retained input.

   </details>

2. Order A is 5,000 cents at input offset `40`. B is 15,000 cents at offset `41`. Which record appears first in an empty `large-orders` partition, and where can another consumer read A?

   <details>
   <summary>Answer</summary>

   B appears at output offset `0`. A remains at input offset `40` until cleanup. Handling A produces no output, and Streams can commit its input progress past A.

   </details>

3. Oak Books gets two orders in the 12:00 minute and one in the 12:01 minute. How many events and how many rows does the merchant count represent?

   <details>
   <summary>Answer</summary>

   The stream contains three order events. The table has two merchant-and-minute rows, with counts of 2 and 1.

   </details>

4. With four copies of the filter and three input partitions, can every copy filter at the same time? What additional work might a replacement have to do for a merchant count?

   <details>
   <summary>Answer</summary>

   Three copies can filter at once in this single-topic example. The fourth can take over a task. A replacement running a count may also need to restore local state from the changelog. A standby copy can shorten that recovery.

   </details>

5. At noon a producer stamps a record with tomorrow's time. What happens under Kafka 4.3 defaults? What if the timestamp is only ten minutes ahead?

   <details>
   <summary>Answer</summary>

   Tomorrow exceeds the default one-hour tolerance and the broker rejects the record. Ten minutes is within tolerance. The accepted timestamp leaves the record eligible for consumption before 12:10.

   </details>

6. A reminder is due at 12:10, input goes quiet, and the application next checks at 12:11. Which clock and which test let it release the reminder?

   <details>
   <summary>Answer</summary>

   Use wall-clock time so a running task can check even with idle input. Test `dueAt ≤ now` to include deadlines that passed between checks.

   </details>

7. Could time-limited table suppression deliver two independent reminders for the same key?

   <details>
   <summary>Answer</summary>

   It cannot guarantee both. A later value can replace the earlier buffered update for that key. Store each reminder separately if each must be delivered.

   </details>

8. A payment service reads from the shop's output topic. If Streams uses `exactly_once_v2`, why should the payment service still attach the order ID to a charge request?

   <details>
   <summary>Answer</summary>

   The payment system needs to recognize a repeated charge request, for example by order ID. Streams coordinates its Kafka writes, state, and input progress. The payment happens in another system.

   </details>

# Sources

- [Apache Kafka](../Apache%20Kafka/Readme.md), [Delivery and transactions](../Apache%20Kafka.%20Delivery%20and%20transactions/Readme.md), and [Kafka Connect](../Apache%20Kafka.%20Connect/Readme.md) in this collection
- [Apache Kafka 4.3 introduction to records, topics, partitions, producers, and consumers](https://kafka.apache.org/43/getting-started/introduction/)
- [Kafka Streams introduction](https://kafka.apache.org/43/streams/introduction/)
- [Kafka Streams core concepts and processing guarantees](https://kafka.apache.org/43/streams/core-concepts/)
- [Kafka Streams architecture, tasks, state stores, and recovery](https://kafka.apache.org/43/streams/architecture/)
- [Streams DSL guide to streams, tables, joins, and windows](https://kafka.apache.org/43/streams/developer-guide/dsl-api/)
- [KStream filtering API](https://kafka.apache.org/43/javadoc/org/apache/kafka/streams/kstream/KStream.html)
- [Data types and serialization](https://kafka.apache.org/43/streams/developer-guide/datatypes/)
- [Managing input, output, and internal topics](https://kafka.apache.org/43/streams/developer-guide/manage-topics/)
- [KafkaConsumer API for positions, commits, and transactional reads](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
- [KafkaShareConsumer API for releasing a record](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaShareConsumer.html)
- [Kafka Streams configuration and standby replicas](https://kafka.apache.org/43/streams/developer-guide/config-streams/)
- [Processor API guide to scheduling and fault-tolerant state stores](https://kafka.apache.org/43/streams/developer-guide/processor-api/)
- [ProcessingContext clocks and callback scheduling](https://kafka.apache.org/43/javadoc/org/apache/kafka/streams/processor/api/ProcessingContext.html)
- [Topic timestamp modes and limits](https://kafka.apache.org/43/configuration/topic-configs/)
- [ProducerRecord timestamp semantics](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/producer/ProducerRecord.html)
- [Suppressed API for buffered table updates and final window results](https://kafka.apache.org/43/javadoc/org/apache/kafka/streams/kstream/Suppressed.html)
- [Kafka Connect overview](https://kafka.apache.org/43/kafka-connect/overview/)

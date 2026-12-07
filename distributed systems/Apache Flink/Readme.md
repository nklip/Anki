# Apache Flink

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Apache Flink is an open-source engine that processes streams of events as they arrive and remembers information from one event to the next.** A record of one payment is an **event**, and a sequence of events is a **stream**.

Why does that matter? A dashboard fed by an hourly recount is up to an hour old, and each run rereads payments it already counted. Flink updates the result the moment each payment arrives.

1. [Keeping a live sales total](#1-keeping-a-live-sales-total)
2. [The same total in Java](#2-the-same-total-in-java)
3. [Surviving a crash](#3-surviving-a-crash)
4. [Where Flink fits](#4-where-flink-fits)

## 1. Keeping a live sales total

Flink keeps a separate total for each shop and minute. A shop’s first payment this minute is **£12**; when **£5** follows, Flink adds it to the £12 it remembers and gets **£17**. What a program keeps between events is its **state**, so Flink never rereads earlier payments.

In the diagram, Kafka, a log that stores events, holds the payments. Flink’s **source** reads them, and its **sink** writes each new total to a database that the dashboard reads.

![flink-system-context.svg](images/flink-system-context.svg)

## 2. The same total in Java

You can write Flink programs in Java, Python, or SQL (Structured Query Language). `kafkaSource` and `databaseSink` are connectors configured elsewhere.

```java
record Payment(String shopId, long minute, long pence) {}

env.fromSource(kafkaSource, WatermarkStrategy.noWatermarks(), "payments")
    .keyBy(p -> p.shopId() + "/" + p.minute())   // one total per shop and minute
    .reduce((total, next) -> new Payment(
        total.shopId(), total.minute(), total.pence() + next.pence()))
    .sinkTo(databaseSink);
```

`keyBy` sends every payment with the same key to the same place, and each key gets its own state. `reduce` adds each payment to the remembered total and emits the new one: 1200, then 1700 pence.

## 3. Surviving a crash

Flink regularly saves a **checkpoint**: a snapshot of every key’s state together with how far it had read in Kafka. After a failure it loads the last checkpoint and rereads Kafka from that position. In the diagram, record 3 is read twice, but its £8 lands in the total once.

![flink-checkpoint-recovery.svg](images/flink-checkpoint-recovery.svg)

The database may get the same total twice, which is harmless when each write overwrites that shop’s row for the minute.

## 4. Where Flink fits

During Alibaba’s Double 11 shopping festival in 2020, Flink processed up to four billion records per second and helped keep the live sales figure on Alibaba’s dashboard up to date.

- [Kafka Streams](../Apache%20Kafka.%20Streams/Readme.md) fits when you read from Kafka and write back to Kafka. It is a library inside your application, so there is no cluster to run.
- [Apache Spark](../Apache%20Spark/Readme.md) Structured Streaming fits teams that already write Spark batch jobs; by default it processes records in small batches.

## Check your understanding

1. Why does Flink not reread the shop’s earlier payments when £5 arrives?

   <details>
   <summary>Answer</summary>

   It keeps the £12 total as state and adds £5 to it.

   </details>

2. What does `keyBy` decide in the Java example?

   <details>
   <summary>Answer</summary>

   Which payments share one running total: those with the same shop and minute.

   </details>

3. Flink adds a payment, then crashes before the next checkpoint. Is that payment lost or counted twice?

   <details>
   <summary>Answer</summary>

   Neither. Flink restores the older total and rereads the payment, so it is counted once.

   </details>

4. Your app reads Kafka, filters records, and writes back to Kafka. Flink or Kafka Streams?

   <details>
   <summary>Answer</summary>

   Kafka Streams: it runs inside your app with no separate cluster.

   </details>

# Sources

- [Flink DataStream operators: keyBy and reduce](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/overview/) and [Kafka connector](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/datastream/kafka/)
- [Flink checkpoints](https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/checkpoints/)
- [Four billion records per second: Flink at Alibaba Double 11 (Alibaba Cloud, 2020)](https://www.alibabacloud.com/blog/four-billion-records-per-second-stream-batch-integration-implementation-of-alibaba-cloud-realtime-compute-for-apache-flink-during-double-11_596962)
- [Apache Flink architecture](https://flink.apache.org/what-is-flink/flink-architecture/) and [stateful stream processing](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/#what-is-state)
- [Flink DataStream programming guide](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/overview/#anatomy-of-a-flink-program)
- [Apache Flink use cases](https://flink.apache.org/what-is-flink/use-cases/)
- [Flink application interfaces](https://nightlies.apache.org/flink/flink-docs-release-2.3/docs/dev/overview/) and [project source code](https://github.com/apache/flink)
- [Kafka Streams introduction](https://kafka.apache.org/44/streams/introduction/)
- [Spark Structured Streaming overview](https://spark.apache.org/docs/latest/streaming/index.html)

# Caching strategies

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**Caching strategies decide who loads missing data into a cache and when writes reach the database.** A cache is a small, fast store, usually in memory, that keeps copies of data whose real home is a slower **source of truth**, such as a database. Every strategy trades speed against one of three risks: slow first reads, old data, or lost writes.

Why bother? A database read goes over the network, through a query engine, and often to disk, and every service shares that one database. Many applications read the same rows again and again: the same product page, the same user profile. Keeping a copy of those rows in memory answers repeated reads faster and stops them from piling onto the database. The hard part is keeping the copy correct, and that is what the five strategies below handle in different ways.

This article first defines the vocabulary, then walks through the five strategies: two for reads and three for writes. Each one gets a sequence diagram, the reason you would choose it, its cost, and at least one system that uses it in production. The last section shows how they combine.

[**Prerequisites:** Vocabulary and teaching topics](#prerequisites-vocabulary-and-teaching-topics)

**The five caching strategies:**

1. [Cache Aside](#1-cache-aside)
2. [Read Through](#2-read-through)
3. [Write Through](#3-write-through)
4. [Write Back](#4-write-back)
5. [Write Around](#5-write-around)

[**Advanced:** Choosing a combination](#advanced-choosing-a-combination)

## Prerequisites: Vocabulary and teaching topics

| Term | Meaning |
| --- | --- |
| **Hit** | The requested key is in the cache, so the cache answers by itself. |
| **Miss** | The key is not in the cache, so someone must read the database. A miss is slower than reading the database directly, because the cache lookup came first. |
| **Stale data** | A cached copy that still holds an older database value after the database changed. Readers see out-of-date data without any error. |
| **Invalidate** | Delete a cached copy so the next read is forced to miss and load the current value. |
| **TTL** | Time to live: the cache removes a value automatically after this time. Stale data therefore cannot survive longer than the TTL, even if every other mechanism fails. |

Every caching design answers two separate questions:

- **Read policy: who fills the cache after a miss?** Either the application does it (Cache Aside) or the cache layer does it (Read Through).
- **Write policy: when does the database receive a write, and what happens to the cached copy?** The database is updated before replying and the cache is updated too (Write Through), the cache replies first and the database is updated later (Write Back), or the database is updated and the cached copy is removed (Write Around).

A system usually picks one answer to each question, for example Cache Aside with Write Around. In every diagram below, read top to bottom; solid arrows are requests and dashed arrows are replies.

## 1. Cache Aside

**The application loads the cache itself.** The cache is a plain key-value store that knows nothing about the database, so the application code sits "aside" it and does the work. Cache Aside is also called **lazy loading**, because a value enters the cache only when someone first asks for it.

The diagram shows a read miss:

- **Steps 1–2:** the application asks the cache for the item, and the cache replies that it is absent.
- **Steps 3–4:** the application reads the item from the database.
- **Steps 5–6:** the application stores the value in the cache, so the next read is a hit, and then uses it.

On a hit, the application gets the value at step 2 and skips steps 3–6.

![cache-aside.svg](images/cache-aside.svg)

**Why choose it.** Only data that someone actually reads ends up in the cache, so memory is not wasted on rows nobody asks for. If the cache goes down, the application can still read the database: it is slower, not broken. And because the cache is just a key-value store, any cache server works, including a plain Redis server.

**What it costs.** Each miss makes three trips: cache, database, cache again. The cache does not hear about database updates either, so the application must pair Cache Aside with a write policy, usually Write Around in [§5](#5-write-around), plus a TTL as a safety net.

> Note: A **Redis** server has no way to load from a database by itself, so applications that use Redis directly use Cache Aside. The Java client **Redisson** adds a loader and a writer (`MapLoader`, `MapWriter`), which turns it into Read Through, covered in [§2](#2-read-through).

### Cache stampede on a popular key

When a heavily read key expires or is invalidated, hundreds of requests can miss at the same moment, and all of them query the database for the same row. This is called a **stampede** or **thundering herd**, and it can overload the database at exactly the moment the cache stops protecting it. The fix is to let one request load the value while the others wait for it. Facebook's memcache uses **leases** for this, and Spring's `@Cacheable(sync = true)` asks the cache provider to lock the entry so that only one thread computes the value.

### In production

#### **Facebook's memcache**

Facebook describes its memcache tier, which handles billions of requests per second, as a demand-filled look-aside cache. On a miss, the web server reads from the database or another backend service and then puts the key-value pair into memcache. This is Cache Aside at very large scale.

#### **Spring `@Cacheable` with Redis**

In a Spring Boot service, `@Cacheable` generates the Cache Aside code for you. Spring checks the cache before calling the method; on a hit, it returns the cached value without running the method, and on a miss, it runs the method and stores the result. Redis still knows nothing about the database: the loading logic is your method, which runs in your application. That is why this is Cache Aside rather than Read Through, even though your own code never calls the cache.

```java
@Cacheable(cacheNames = "products", key = "#id")
public Product findProduct(long id) {
    return productRepository.findById(id).orElseThrow(); // runs only on a miss
}
```

## 2. Read Through

**The cache layer loads missing data itself.** The application only ever talks to the cache. The cache layer is configured with a **loader**, a piece of code that knows how to read the database, and calls it on a miss.

The diagram shows a read miss:

- **Step 1:** the application asks the cache layer for the item, which is absent.
- **Steps 2–3:** the cache layer's loader reads the item from the database.
- **Step 4:** the cache layer stores the value and returns it to the application.

On a hit, the cache layer returns the value immediately and never touches the database.

![read-through.svg](images/read-through.svg)

**Why choose it.** The loading logic is written once, inside the cache layer, instead of in every place that reads data. Callers get simpler code and cannot forget to fill the cache.

**What it costs.** You need a cache product that supports a loader, and it must be configured. Misses still wait for the database, exactly as in Cache Aside. Read Through changes **who** loads, not **how fast** a miss is.

### In production

#### **A CDN in front of a website**

A content delivery network (CDN) such as Amazon CloudFront is a read-through cache for web content. A user's request goes to a nearby edge location, which checks its cache. On a hit, the edge location returns the file. On a miss, it forwards the request to the **origin**, such as an S3 bucket or the company's web server, sends the file on to the user, and adds it to its cache for the next request. The browser never talks to the origin directly; the CDN does the loading.

#### **DynamoDB Accelerator (DAX)**

DAX is an in-memory cache in front of Amazon DynamoDB. The application sends its normal reads to the DAX cluster. If the item is cached, DAX returns it immediately; if not, DAX reads it from DynamoDB, stores it in its item cache, and returns it. Cached items have a TTL of five minutes by default.

## 3. Write Through

**A write succeeds only after both the database and the cache are updated.** The cache layer has a **writer**, the write-side counterpart of the loader, that saves changes to the database.

The diagram shows a successful write in this database-first order:

- **Step 1:** the application sends the new value to the cache layer.
- **Steps 2–3:** the writer saves it to the database, which commits.
- **Step 4:** the cache layer updates its cached copy and only then reports success.

![write-through.svg](images/write-through.svg)

**Why choose it.** A read that follows a write finds the new value already in the cache, so recently written data is both fast and fresh. Nothing is acknowledged until the database has it, so a cache crash cannot lose an acknowledged write.

**What it costs.**

- Every write waits for the database **and** the cache, so writes are slower than a database write alone.
- Every written value is cached, even if nobody reads it. AWS's ElastiCache guide notes that most data is never read and recommends a TTL to limit that waste.
- An empty cache, for example a new node, stays empty for data that is not rewritten. So Write Through is usually combined with a read policy that fills misses.
- Two stores do not form one atomic transaction. If the database commits but an error stops the cache update, readers can keep finding the old value in the cache until it is invalidated or expires.

An application can also do Write Through without a cache layer, by writing the database and then updating the cache in its own code. Spring's `@CachePut` does that: it always runs the method and puts the result in the cache.

### In production

#### **DynamoDB Accelerator (DAX) writes**

DAX, the read-through cache from [§2](#2-read-through), is also write-through. Writes such as `PutItem` and `UpdateItem` go first to the DynamoDB table and then to the DAX cluster, and the operation succeeds only if both succeed. An application that reads its own recent writes through DAX therefore finds them already cached.

## 4. Write Back

**The cache acknowledges the write at once and saves it to the database later.** This is also called **write-behind**. The cache keeps a queue of changes, and a background writer sends them to the database, often in batches.

The diagram shows a successful write:

- **Step 1:** the application writes the value. The cache stores it and queues the change.
- **Step 2:** the cache replies "success" right away. At this moment the database still holds the previous value.
- **Steps 3–4:** later, the background writer saves the change to the database, which commits.

![write-back.svg](images/write-back.svg)

**Why choose it.** Writes are as fast as a memory write, because nobody waits for the database. The writer can also **batch** many changes into one database call, and can **coalesce** repeated changes to the same key, saving only the latest. A counter updated a thousand times a second can reach the database a few times a second instead. Hazelcast, for example, coalesces updates to the same key by default in write-behind mode.

**What it costs.**

- For a while, the database lags behind the cache. Anything that reads the database directly sees old data.
- If the cache loses its memory before the writer runs, writes that the application was told had succeeded are lost.
- If the later database write fails, the application never sees the error, because it already received "success". The cache must retry; Hazelcast, for example, retries and re-queues the entry.

Write Back is the right choice only when that window of risk is acceptable, or when another copy of the data covers it.

### In production

#### **The operating system's page cache**

Every file write on Linux is Write Back. When a Java program calls `FileOutputStream.write`, an ordinary `write` system call runs: the kernel copies the bytes into its in-memory **page cache**, marks the page **dirty**, and returns. Kernel flusher threads write dirty pages to disk later; the settings `vm.dirty_expire_centisecs` and `vm.dirty_writeback_centisecs` control how old the data may get and how often the threads wake up. If the machine loses power first, those writes are gone. That is why a program that must not lose data calls `FileChannel.force(true)` (`fsync` underneath), which returns only after the changes reach the storage device.

#### **Apache Kafka**

Kafka brokers build on that page cache instead of fighting it. A broker writes each message to its log file at once, which in effect only transfers the message to the page cache, and by default does not call `fsync` on every write. Kafka accepts Write Back's risk because it covers it with **replication**: a committed message is stored on several brokers, so a broker that crashes recovers the lost data from its replicas.

## 5. Write Around

**The write goes to the database and does not put the new value in the cache.** Instead, the application **invalidates** any older cached copy. The next read misses and loads the new value through Cache Aside or Read Through. Write Around is the usual write policy paired with Cache Aside.

The diagram shows a write with invalidation:

- **Steps 1–2:** the application writes the new value to the database, which commits.
- **Steps 3–4:** the application tells the cache to remove the old copy. Afterwards the key is absent; no new value is cached.

![write-around.svg](images/write-around.svg)

**Why invalidate instead of writing the new value to the cache?** Suppose two requests update the same row at nearly the same time. Each writes the database and then sets the cache, but the cache sets can arrive in the opposite order, leaving the older value in the cache indefinitely. A delete avoids this: two deletes in any order leave the same result, an absent key, and the next read loads whatever the database holds. This is the property Facebook relies on.

**Why choose it.** Data that is written but rarely read never takes up cache memory, and the database stays the single place where new values are created.

**What it costs.** The first read after every write is a miss and pays the database cost. Invalidation also has to happen: if the delete is skipped or fails, readers keep finding the old value until the TTL removes it.

A small race remains even with deletes: a reader can load the old value from the database just before a write, then put it in the cache just after the writer's delete. Facebook's leases also catch these **stale sets**, and a TTL bounds them everywhere else.

### In production

#### **Facebook's memcache writes**

Facebook's web servers send the SQL update to the database and then send a delete to memcache to invalidate stale data. Facebook chose delete over update because deletes are **idempotent**: repeating one gives the same result. Invalidation daemons on each database also read the committed SQL statements and broadcast the matching deletes to memcache in every frontend cluster of the region.

#### **Spring `@CacheEvict`**

In Spring, the update method saves to the database and `@CacheEvict` removes the cached entry after the method completes successfully. Paired with the `@Cacheable` read in [§1](#1-cache-aside), this is Cache Aside with Write Around.

```java
@CacheEvict(cacheNames = "products", key = "#product.id")
public Product updateProduct(Product product) {
    return productRepository.save(product); // the cached copy is removed after this succeeds
}
```

## Advanced: Choosing a combination

Pick one read policy and one write policy by asking what hurts most: slow first reads, stale reads, slow writes, or lost writes.

| Strategy | Question it answers | Main benefit | Main risk | Production example |
| --- | --- | --- | --- | --- |
| Cache Aside | Read: application fills misses | Works with any cache; cache outage only slows reads | Miss costs three trips; stampedes | Facebook memcache; Spring `@Cacheable` |
| Read Through | Read: cache layer fills misses | Loading logic in one place | Needs a cache with a loader | CloudFront CDN; DAX reads |
| Write Through | Write: database and cache before reply | Fresh reads right after a write | Slower writes; caches unread data | DAX writes |
| Write Back | Write: cache now, database later | Fast writes; batching | Acknowledged writes can be lost | Linux page cache; Kafka |
| Write Around | Write: database only, invalidate cache | No unread data cached; simple and safe | First read after a write misses | Facebook memcache deletes; Spring `@CacheEvict` |

Common pairings:

- **Cache Aside + Write Around + TTL** is the default for most web services, because it works with a plain Redis or memcached server. Facebook's memcache and a typical Spring Boot service both use it.
- **Read Through + Write Through** fits when a cache product offers both, such as DAX, Oracle Coherence, Hazelcast, or Redisson with a `MapLoader` and `MapWriter`. AWS's ElastiCache guide recommends adding a TTL here too, so unread data does not fill the cache.
- **Write Back** is chosen for speed only where losing a short window of writes is acceptable, or where another copy, such as Kafka's replicas, makes up for it.

## Check your understanding

1. A cache hit returns a value in 1 ms, but users still see the old price for an hour after an admin changes it. What is this data called, and which two mechanisms limit how long it can last?

   <details>
   <summary>Answer</summary>

   It is stale data. Invalidating the cached copy when the price is written removes it at once, and a TTL removes it after a fixed time even if the invalidation is missed.

   </details>

2. A Spring Boot service annotates `findProduct` with `@Cacheable` and uses a plain Redis server. Is this Cache Aside or Read Through, and why?

   <details>
   <summary>Answer</summary>

   Cache Aside. Redis cannot load from the database; Spring's proxy, inside the application, checks the cache, calls your method on a miss, and stores the result. The annotation only hides the Cache Aside code.

   </details>

3. A homepage key read 5,000 times a second expires, and the database CPU jumps to 100% for a few seconds. What happened, and how can you prevent it?

   <details>
   <summary>Answer</summary>

   A cache stampede: thousands of requests missed at once and all queried the database for the same row. Let a single request load the value while the others wait, for example with leases or Spring's `@Cacheable(sync = true)`.

   </details>

4. A CDN edge location does not have a requested image. Who fetches it from the origin, and why is that Read Through?

   <details>
   <summary>Answer</summary>

   The edge location fetches it from the origin, sends it to the user, and caches it. The browser never contacts the origin itself, so the cache layer fills its own misses, which is Read Through.

   </details>

5. With DAX, an application writes an item and immediately reads it back through DAX. Why does the read usually hit, and why are the writes slower than writing DynamoDB directly?

   <details>
   <summary>Answer</summary>

   DAX is write-through: the write goes to DynamoDB and then to the DAX cluster before success is reported, so the new value is already cached. The write is slower because it waits for both stores.

   </details>

6. A Java program writes an order to a file and the call returns. Seconds later the server loses power and the order is gone. Which caching strategy explains this, and what call would have prevented it?

   <details>
   <summary>Answer</summary>

   Write Back: `write` returned once the data was in the operating system's page cache, and the kernel had not yet flushed it to disk. Calling `FileChannel.force(true)` before reporting success waits until the data reaches the storage device.

   </details>

7. Kafka does not call `fsync` after every message by default. Why does it not lose committed messages when one broker crashes?

   <details>
   <summary>Answer</summary>

   A committed message is replicated to several brokers. The crashed broker recovers what it lost from its replicas, so replication covers the Write Back risk instead of a disk flush.

   </details>

8. Two requests update the same product almost simultaneously. Why does Facebook delete the cache key instead of writing the new value into memcache?

   <details>
   <summary>Answer</summary>

   Cache sets from concurrent writers can arrive in the wrong order and leave the older value cached. Deletes are idempotent: any order of deletes leaves the key absent, and the next read loads the current database value.

   </details>

9. A system logs millions of audit records that are almost never read back. Which write policy keeps them from filling the cache, and what does it cost?

   <details>
   <summary>Answer</summary>

   Write Around: the records go to the database only, so the cache keeps space for hot data. The cost is that the rare read of a recent record misses and pays the database cost.

   </details>

10. You use a plain Redis server and need fresh data soon after updates. Which read and write policies fit, and what safety net do you add?

    <details>
    <summary>Answer</summary>

    Cache Aside for reads, because Redis cannot load by itself, and Write Around with invalidation for writes. Add a TTL so that a missed invalidation or a stale set cannot keep old data forever.

    </details>

# Sources

- [AWS — ElastiCache caching strategies: lazy loading, write-through, and TTL](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html)
- [Microsoft Azure — Cache-Aside pattern, invalidation, expiration, and consistency limits](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
- [Oracle Coherence 14.1.2 — Read-Through, Write-Through, and Write-Behind caching](https://docs.oracle.com/en/middleware/fusion-middleware/coherence/14.1.2/develop-applications/caching-data-sources.html)
- [Hazelcast 5.1 — Write-through sequence, write-behind retries, batches, and coalescing](https://docs.hazelcast.com/hazelcast/5.1/data-structures/working-with-external-data)
- [Redis — Cache layer patterns, Write Around, combinations, TTL, and failure tradeoffs](https://redis.io/blog/cache-layer-architecture-guide/)
- [Redis — Cache-aside use case: the application loads a miss and invalidates on update](https://redis.io/docs/latest/develop/use-cases/cache-aside/)
- [Redis — `GET` returns nil for a missing key](https://redis.io/docs/latest/commands/get/)
- [Redisson — Map persistence: `MapLoader` read-through, `MapWriter` write-through and write-behind](https://redisson.pro/docs/data-and-services/collections/#persistence)
- [Nishtala et al., NSDI 2013 — Scaling Memcache at Facebook: look-aside reads, delete on write, leases, invalidation daemons](https://www.usenix.org/conference/nsdi13/scaling-memcache-facebook)
- [Spring Framework — Declarative caching: `@Cacheable`, `sync`, `@CachePut`, and `@CacheEvict`](https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html)
- [Amazon CloudFront — How CloudFront delivers content from edge caches and the origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
- [Amazon DynamoDB — DAX: item cache reads, write-through writes, and default TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.concepts.html)
- [Linux kernel — `/proc/sys/vm/` dirty page writeback settings](https://kernel.org/doc/html/latest/admin-guide/sysctl/vm.html)
- [Java SE 21 API — `FileChannel.force`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/FileChannel.html#force(boolean))
- [Apache Kafka — Design: persistence through the filesystem page cache, and replication](https://kafka.apache.org/44/design/design/)
- [Apache Kafka — Operations: application versus OS flush management](https://kafka.apache.org/44/operations/hardware-and-os/)

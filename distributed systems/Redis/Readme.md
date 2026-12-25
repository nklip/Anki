# Redis

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Redis (“REmote DIctionary Server”) is a network-accessible data structure store that keeps its working data in memory and lets applications read and change it with commands.** It provides shared caches, sessions, counters, rankings, messaging, and short-lived coordination across application servers.

Start with the data model and a shared counter, then explore what survives a failure, how to deploy Redis, and where to keep each kind of data. [Redis. Patterns](../Redis.%20Patterns/Readme.md) shows how one online shop uses Redis in eight situations, from loading a product page to handling a checkout retry.

1. [Models and internals](#1-models-and-internals)
2. [Atomicity and transactions](#2-atomicity-and-transactions)
3. [Memory and durability](#3-memory-and-durability)
4. [Deployment topologies](#4-deployment-topologies)
5. [Placement: Redis, CDN, durable](#5-placement-redis-cdn-durable)

The examples describe core Redis Open Source behavior; managed products can offer additional architectures. Version requirements are stated beside newer commands. Example lifetimes and keys are design choices, not Redis defaults.

## 1. Models and internals

Imagine a shop with two application servers, A and B. A shopper opens product page 42 to look at a mug. Server A handles this request and saves the product details in Redis. When the next request reaches B, B can ask Redis for the same mug. Both servers are **clients** of Redis. They form the shop’s **backend**, the part of the application that handles requests on the server. Redis acts like a shared dictionary the backend can look things up in over the network.

### Keys, types, and lifetimes

A **key** is the name an application uses to find a value. In `product:42`, the shop chose `product:` to make the key easy to recognize, and `42` is the product ID. Redis treats that whole name as one key. The **value** is the data stored under it. The value's **type** determines which commands Redis can run on it.

| Redis type | What one key holds | What the shop or another application might do |
|---|---|---|
| String | A sequence of bytes, such as text or an integer written as digits | Read a product with `GET` or add one page view with `INCR` |
| Hash | Named fields and their values | Change just the `name` field of a product with `HSET` |
| List | A sequence that keeps its order and allows repeats | Add jobs with `LPUSH`. Taking a job with `RPOP` removes it immediately. If the worker crashes before finishing, the job is lost from this queue. |
| Set | Distinct members in no particular order | Add a shopper with `SADD` and check membership with `SISMEMBER` |
| Sorted set | Distinct members, each with a numeric score | Update a player's score with `ZADD` and read the ranking with `ZRANGE` |
| Stream | A sequence of entries, each with an ID and named fields | Append a job with `XADD` and deliver it to a worker with `XREADGROUP` |

A **cache** holds a copy the application can use again. Finding a usable copy is a **hit**. If the copy is missing, the application has a **miss** and can look up the original. Setting a **time to live (TTL)** tells Redis when the key should expire.

### A concrete key/value example

Try these three commands in the interactive Redis command-line client, `redis-cli`. The shop stores the mug's name as JSON (JavaScript Object Notation), a text format for named fields and their values.

```text
SET product:42 '{"name":"Mug"}' EX 60
GET product:42
TTL product:42
```

`SET` replies `OK`. It stores the text and starts a 60-second lifetime (`EX 60`). Run `GET` before the minute is up and it returns `{"name":"Mug"}`. The braces are part of the string. If the shop wants to read and change individual fields, it could store the same name in a hash under a different key. `HSET product-fields:42 name Mug` sets the field. `HGET product-fields:42 name` returns `Mug`.

`TTL` reports how many seconds remain. Once the key expires, `GET` returns nil (no value) and `TTL` returns `-2` (key absent). A TTL of `-1` means the key exists and has no expiry.

### Inside one Redis instance

Follow `GET product:42` from left to right. The backend sends the command. Redis finds the value in random-access memory (RAM) and sends it back.

![redis-internals.svg](images/redis-internals.svg)

The **event loop** picks up work from client connections that are ready. On one Redis instance, the main thread normally executes core commands one at a time. A slow command makes other clients wait. Networking and background tasks can use other threads or processes. The Redis serialization protocol (RESP) defines how clients send commands and how the server formats replies.

In RAM, Redis uses a dictionary to find a value by its key. It can also choose a compact layout for the value itself. For example, a small hash can keep its fields close together in a *listpack* to save memory. A larger hash can use a hash table. The layout is internal. The application uses the same hash commands in either case.

### Why it is fast

Redis can look up `product:42` directly in RAM. It can also change a value where it lives. To count a page view, the shop can send `INCR views:42` and get back the new total in one round trip.

Finding the key for a `GET` takes about the same amount of work on average whether Redis holds a thousand keys or a million. Sending a large string still takes longer than sending a small one. Adding a member to a sorted set takes more work as the set grows. Reading an entire collection can keep other clients waiting.

When a client has several independent commands ready, **pipelining** lets it send them before waiting for the replies. This saves network round trips. Other clients' commands can still run between those operations.

## 2. Atomicity and transactions

The mug's page has 10 views. Two shoppers open it at the same time, one through server A and one through B. If both servers read 10 and each writes back 11, the shop loses one view. Each server can instead ask Redis to add one to the value it holds.

```text
INCR views:42
```

Redis reads the integer, adds one, and stores the result as one **atomic operation**. Another client's command can run only before or after that change. One caller gets `11`, the other gets `12`, and both views count. If the key is missing, the first `INCR` starts from zero and returns `1`.

### Choose where the decision runs

Sometimes an update needs more than one command. A Redis **transaction** lets one client queue commands with `MULTI` and run them together with `EXEC`. For a decision that depends on a value, the choice is where to read that value and act on it.

| What needs to happen? | Mechanism | How it works |
|---|---|---|
| Add one, or create a key only if it is absent | One command | `INCR` adds one. `SET key value NX` sets an absent key. Both changes are atomic. Either can still be lost after a crash. |
| Run several commands already chosen by the client | `MULTI` and `EXEC` | Redis runs the queued commands in order, without serving another client's commands between them. |
| Read a value, then let application code decide what to write | `WATCH` before the read, then `MULTI` and `EXEC` | Redis checks whether the watched key changed. If it did, the client can reread and decide again. |
| Read, decide, and update entirely inside Redis | A short Lua script or Redis Function | Lua is a language Redis can execute on the server. A Function is loaded there and called by name. Other clients wait until the invocation finishes. |

### Why an earlier read needs protection

Each of the three examples starts at 10. On the left, A calculates 11 before its transaction begins. B then increments the counter to 11. Even if A wraps its `SET views:42 11` in a transaction, the final count is still 11. A has saved an answer calculated from an old value.

![redis-transaction-choices.svg](images/redis-transaction-choices.svg)

In the middle example, A asks Redis to watch the key **before** reading it. A and B below are separate client connections. The text after each arrow is Redis's reply.

```text
A: WATCH views:42    → OK
A: GET views:42      → "10"
B: INCR views:42     → 11
A: MULTI             → OK
A: SET views:42 11   → QUEUED
A: EXEC              → null
```

B was free to write. Its increment causes A's `EXEC` to skip the entire queue and clear the watch. A can watch again, read 11, and try its decision again. Expiration or removal under memory pressure can also invalidate the watch. For a plain counter, the example on the right is simpler. Each caller sends `INCR` and Redis uses the current value.

A transaction can also encounter a command error. Redis can reject the whole queue if it finds a bad command while queuing. If a command fails *during* execution, the other queued commands still run and successful changes remain in place.

### Conditional string changes: `IFEQ` and `DELEX`

Redis Open Source 8.4.0 introduced two shortcuts for acting on an expected string value. Read this example as “set the counter to 11 **if it equals** 10.”

```text
SET views:42 11 IFEQ 10
```

The reply is `OK` if Redis makes the replacement. A missing key or a different string gives a null reply. This tests the value at that moment. If someone changed 10 to 9 and then back to 10, the condition would still pass.

Suppose a worker has taken a [short lease to rebuild a report](../Redis.%20Patterns/Readme.md#8-reduce-duplicate-work-with-a-short-lease) by storing a unique token under `lock:report`. It can use its actual token in place of the placeholder below to release its own reservation.

```text
DELEX lock:report IFEQ <unique-token>
```

Redis returns `1` if it deletes the matching key, or `0` if the key is missing or holds a different string. The conditional form reports an error for a non-string value. On older versions, a short Lua script can compare and delete in one operation. Sending `GET` and `DEL` separately leaves time for another worker to take the reservation between commands.

### Atomicity has a location

Redis Cluster divides keys among servers. It assigns each key to a numbered bucket called a **hash slot**. For ordinary multi-key commands, transactions, and scripts, related keys must share a slot. The names `cart:{u42}` and `cart-version:{u42}` use the same **hash tag**, `{u42}`, so Redis places both in the same slot.

Saving an order in a separate database is a second operation outside the Redis transaction. A lost reply poses a different problem. If the network drops the reply to `INCR`, the shop cannot tell from the timeout whether Redis counted the view. Sending the command again could count it twice. For a purchase, the shop can [recognize a retry by its request ID](../Redis.%20Patterns/Readme.md#7-make-order-retries-idempotent).

**Atomicity and durability answer different questions.** When `INCR views:42` returns `12`, Redis has completed the increment without another command interrupting it. That reply alone tells the shop nothing about whether 12 has reached disk or another Redis server. A crash could still erase the last view.

## 3. Memory and durability

If the server that returned `12` fails, can the shop recover all 12 views? That is a question of **durability**. A key can also disappear while Redis is running because its time is up or Redis needs the memory.

### Memory: expiration and eviction

**Expiration** follows the key's clock. With `EX 60`, the mug stops being available after a minute even if plenty of memory is free. Redis checks the deadline on access and also cleans up expired keys in the background. A fresh `SET` replaces the value and clears its old expiry unless the command supplies a new expiry or `KEEPTTL`.

**Eviction** follows memory pressure. With a `maxmemory` limit and an eviction policy, Redis can remove the mug after only ten seconds to make room for another write. A policy can favor keys used least recently (LRU) or least frequently (LFU). With `noeviction`, Redis rejects writes that need more memory once it reaches the limit. Keys with deadlines still expire.

Losing the mug's cached details costs another database lookup. Losing a signed-in user's session may force them to sign in again. Separate Redis deployments can give disposable copies and required state different memory policies.

### Durability: persistence, replicas, and failover

**Persistence** saves data to disk so the same server can recover it after a restart. Consider a counter whose most recent snapshot holds 10. The application has since counted views 11 and 12.

| Persistence choice | What happens on restart? |
|---|---|
| Redis Database (RDB) snapshots | Redis loads the last completed snapshot. If that snapshot holds 10, the two later increments are lost. |
| Append-only file (AOF) | Redis reconstructs the data from the saved writes. With `appendfsync everysec`, a crash can lose roughly the latest second of writes. |
| AOF with `appendfsync always` | Redis waits for writes to be synchronized to disk before replying. This improves local durability and adds time to writes. |
| Persistence disabled | The server needs another copy or the original data source to rebuild its in-memory state. |

**Replication** keeps a copy on another Redis server. The server that accepts the writes is the **primary**. A **replica** receives the changes asynchronously, so it can briefly show 11 while the primary shows 12. After a short disconnect it can catch up from changes the primary has kept. If those changes are gone, it needs a full copy.

**Failover** means a replacement takes over serving requests. Suppose the primary confirms 12 and fails while its replica still holds 11. If that replica becomes the new primary, the shop will read 11, even if the old primary saved 12 to its own disk. With `WAIT 1 1000`, the client gives one replica up to 1,000 milliseconds to acknowledge its earlier writes on that connection. Redis returns how many replicas have acknowledged them. Waiting can reduce the risk of loss. Acknowledging receipt does not prove the write reached disk or that one of those replicas will take over.

### Capacity and operational checks

Leave room in memory for more than the keys themselves. While a child process writes a snapshot or rewrites an AOF, it initially shares memory pages with the main process. If the main process changes a shared page, the system must keep a separate copy. This **copy-on-write** behavior and network buffers can raise peak memory use.

The symptoms suggest where to look. For vanishing cache entries, check memory use and the eviction count. For slow replies, check command times. For recovery, check replica lag, persistence errors, and whether you can restore an independent backup. A replica will copy an accidental deletion too.

## 4. Deployment topologies

A **topology** is the arrangement of Redis servers and their roles. **Replication** puts a copy of the same data on another server. Keeping the service available through failures is called **high availability**. **Sharding** divides different keys among servers. A **shard** is one such share. Decide first whether you need service to resume automatically after a failure, more room for data, or both.

### Single Redis instance

The single red node holds all the keys.

![redis-deployment-standalone.svg](images/redis-deployment-standalone.svg)

One instance holds every key and handles every request. It is a simple choice for development or for a cache that can be offline for a while. Persistence can help it recover its data. Clients still have to wait for it to restart or for a replacement to come online.

### Primary with a replica

The arrow runs from the primary to the replica. Each new write travels in that direction.

![redis-deployment-replica.svg](images/redis-deployment-replica.svg)

Both servers hold the same set of keys, subject to replication lag. A replica can serve reads where a slightly older answer is acceptable, such as a product listing. If the primary fails, a person or a controller must promote a replica and direct clients to it. Replication alone leaves that work to you.

### Redis Sentinel

The dark nodes are **Sentinels**, processes that monitor Redis. The dashed lines show monitoring. The solid arrows show data being copied to the replicas.

![redis-deployment-sentinel.svg](images/redis-deployment-sentinel.svg)

Sentinel adds **automatic failover** for a dataset that fits on one primary. A configured number of Sentinels, called a **quorum**, must agree that the primary is down. A majority of all Sentinels must also authorize one Sentinel to lead the failover. It can then promote a replica. Three Sentinels in separate failure locations are a common setup.

A Sentinel-aware client asks Sentinel for the current primary's address. It sends `GET` and `SET` directly to that Redis server. The Sentinels themselves hold monitoring information.

### Redis Cluster

The red servers in the left column are primaries. Each holds different keys. Follow a horizontal arrow to see the replica that copies that primary’s share.

![redis-deployment-cluster.svg](images/redis-deployment-cluster.svg)

Redis Cluster divides 16,384 hash slots among its primaries. A cluster-aware client calculates the slot for a key and sends its command to the server that owns it. The usual calculation is `CRC16(key) mod 16384`, which converts the key name into a slot number. The client follows a redirect if ownership has moved. The dashed **gossip** links let nodes exchange information about membership and failures.

Cluster handles its own failover. It can promote a suitable replica with votes from a majority of primaries. Sharding adds capacity when traffic or data can be spread across **different keys**. One busy leaderboard is still one key on one primary. Giving many busy keys the same hash tag can concentrate the work there too.

| What does the application need? | Topology | What to plan for |
|---|---|---|
| A simple, interruptible cache | Single instance | Requests lose access during a restart. |
| A second copy or extra reads | Primary with a replica | Reads on the replica can lag. Promotion needs a person or controller. |
| Automatic failover for one dataset | Primary, replicas, and Sentinel | The full dataset still needs to fit on one primary. |
| More capacity across many keys | Redis Cluster, with replicas for failover | Choose key names so operations that must run together use the same slot. |

## 5. Placement: Redis, CDN, durable

Opening the mug’s product page takes both a price and a photo. The database owns the product record, including the price used at checkout. Redis can hold a copy of frequently requested fields. An object store keeps the original product photo as a file. A **content delivery network (CDN)** can keep copies of the photo near shoppers and serve it over the web using the Hypertext Transfer Protocol (HTTP).

The **source of truth** is the place whose answer the application trusts when copies disagree. In the diagram, follow the upper path for a public file and the lower path for a shopper's private cart. The browser sends its cart request to the backend’s **application programming interface (API)**. The backend looks up the cart in Redis.

![redis-versus-cdn.svg](images/redis-versus-cdn.svg)

| Question | Redis | CDN | Durable database or object store |
|---|---|---|---|
| Who asks for data? | A backend using commands such as `GET` | A browser or other HTTP client requesting a URL | The service that owns a record or needs a file |
| What is stored here? | A value under an application key, such as `product:42` | A reusable HTTP response, such as the bytes for `/mug-v3.webp` | Original records and files, such as prices, orders, and photos |
| What does it do well? | Lets backends read and change shared values quickly | Serves copies near users and saves trips to the origin | Keeps the records and original files the application needs to recover |
| Good examples | Sessions, counters, scores, frequently read product fields | Images, CSS, JavaScript, fonts, cacheable public pages | Orders, inventory, and payment records in the database. Original photos and reports in object storage. |
| What happens when data changes? | The backend updates or deletes the cached value. A TTL can also expire it. | For a new photo, publish a versioned URL such as `/mug-v4.webp` and update the page link. For the same URL, use expiry, revalidation, or invalidation. | Commit the new record in the database or save the new file in object storage. |
| What happens if data goes missing? | The effect depends on the key. A cache can be refilled. A missing session may require sign-in. | The CDN requests another copy from the origin. | Recovery depends on the store's durability and backups. |

### Backend state in Redis

Redis fits small values that several trusted application servers need to read or change quickly. All of them can update the same view counter without fetching a whole product record. Allow only trusted clients to reach Redis, with authentication, access controls, and encrypted connections as appropriate. Budget memory for keys and their overhead as well as values.

Redis can store a large image as a string of bytes. That makes poor use of RAM when shoppers only need to download the photo. Keep the original file in object storage, serve it through the CDN, and cache its URL alongside the product fields in Redis.

### Response and file delivery through a CDN

The **origin** is where the CDN fetches a response when its cache has a miss. For a photo, the origin can be an object store. For a public product page, it can be the shop's web server. After a usable copy reaches the CDN, later shoppers can receive it without another origin request.

### Cache keys, access, and freshness

A CDN **cache key** decides which requests may reuse a response. If the shop serves the same product URL in euros and pounds, its CDN must distinguish the two prices, for example by including the currency in the cache key. Likewise, two shoppers asking for `/cart` must each receive their own cart.

For a public product page, the shop might send this HTTP response header.

```http
Cache-Control: public, max-age=0, s-maxage=30
```

Here a shared cache such as a CDN can treat the response as fresh for 30 seconds (`s-maxage`). A browser's own copy becomes stale immediately (`max-age=0`). For personalized responses, `private` restricts storage to private caches such as the user's browser. `no-store` tells caches to skip storage altogether. `no-cache` allows storage but requires validation before reuse. The CDN configuration must honor the intended policy.

A private file can still travel through a CDN if the backend checks access and issues a signed download URL or cookie, and the origin restricts direct access.

**Freshness adds up across caches.** Imagine the database price changes just after Redis caches the old price for 60 seconds. At second 59, the CDN misses and the backend builds a page from that old Redis value. The CDN may serve that page for another 30 seconds, until second 89. Expiring or deleting the Redis key helps future page builds. The existing CDN copy has its own deadline.

## Check your understanding

1. The shop often changes the mug’s price on its own. Which Redis type would let it update the price while leaving the name and photo URL in place?

   <details>
   <summary>Answer</summary>

   A hash gives each product field its own name. For example, `HSET product-fields:42 price 14` changes the price under that key and preserves the other fields.

   </details>

2. A page has 10 views. Two servers each read 10, add one, and write back 11. What command should each server send so the final count is 12?

   <details>
   <summary>Answer</summary>

   Each sends `INCR views:42` once. Redis adds one to the value it holds when each command runs. The first increment takes the count to 11 and the second takes it to 12.

   </details>

3. A primary saves a counter value of 12 to disk and confirms the write. It then fails. How could the shop read 11 after failover?

   <details>
   <summary>Answer</summary>

   The replica may still have held 11 when it took over. Saving 12 to the primary’s disk protects that server’s local copy. Sending 12 to the replica is a separate step.

   </details>

4. The shop’s data fits on one primary with room to spare. It already has a replica. What could it add so the replica takes over automatically if the primary fails?

   <details>
   <summary>Answer</summary>

   Redis Sentinel can monitor the primary and replicas and coordinate promotion when the primary fails. A Sentinel-aware client can then discover the new primary and reconnect to it.

   </details>

5. The shop corrects the mug’s price in its database and deletes the old Redis entry. A shopper still sees the old price on a public page served by the CDN. Where could that price be coming from?

   <details>
   <summary>Answer</summary>

   The CDN may still have a complete page built before the correction. It can serve that page until its own freshness period ends. Deleting the Redis entry affects the next backend lookup, while invalidating the CDN copy lets the shop refresh the page sooner.

   </details>

# Sources

- [Redis FAQ: the name means REmote DIctionary Server](https://redis.io/docs/latest/develop/get-started/faq/#where-does-the-name-redis-come-from)
- [Redis keys and values: naming conventions and expiration](https://redis.io/docs/latest/develop/using-commands/keyspace/)
- [Redis TTL: remaining lifetime and special return values](https://redis.io/docs/latest/commands/ttl/)
- [Redis data types: strings, hashes, lists, sets, sorted sets, and streams](https://redis.io/docs/latest/develop/data-types/)
- [Redis strings](https://redis.io/docs/latest/develop/data-types/strings/) — values, counters, and command costs.
- [Redis memory optimization](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/) — compact encodings and hash representations.
- [Redis event library](https://redis.io/docs/latest/operate/oss_and_stack/reference/internals/internals-rediseventlib/) — event-loop rationale; historical implementation details are not a current source-code contract.
- [Redis serialization protocol](https://redis.io/docs/latest/develop/reference/protocol-spec/) — client commands and server responses.
- [Redis benchmarking](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/) — execution model, network cost, and workload-dependent performance.
- [Redis pipelining](https://redis.io/docs/latest/develop/using-commands/pipelining/) — reducing round trips.
- [Redis transactions](https://redis.io/docs/latest/develop/using-commands/transactions/) — isolation, `WATCH`, and lack of rollback.
- [Redis Functions: loaded libraries, named functions, and atomic execution](https://redis.io/docs/latest/develop/programmability/functions-intro/)
- [Redis Lua scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/) — atomic execution and blocking semantics.
- [Redis EXPIRE](https://redis.io/docs/latest/commands/expire/) and [SET](https://redis.io/docs/latest/commands/set/) — expiration, TTL replacement, conditional writes, and the Redis 8.4.0 introduction of `IFEQ`.
- [Redis DELEX: conditional deletion introduced in Redis Open Source 8.4.0](https://redis.io/docs/latest/commands/delex/)
- [Redis key eviction](https://redis.io/docs/latest/develop/reference/eviction/) — memory limits, policies, and operational metrics.
- [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) — RDB, AOF, synchronization, copy-on-write, and backups.
- [Redis replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/) — asynchronous copies, resynchronization, and `WAIT` limitations.
- [Redis WAIT](https://redis.io/docs/latest/commands/wait/) — replica acknowledgments and timeout behavior.
- [Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/) — monitoring, quorum, and failover.
- [Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) — slots, hash tags, routing, failover, and write-loss windows.
- [Scaling with Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/) — partitioning, client routing, and replica topology.
- [Redis cache-aside](https://redis.io/docs/latest/develop/use-cases/cache-aside/) — shared cache reads and invalidation.
- [Redis session store: shared user state, expiry, and durability](https://redis.io/docs/latest/develop/use-cases/session-store/)
- [Redis INCR](https://redis.io/docs/latest/commands/incr/) — atomic counters and initial values.
- [Redis ZADD](https://redis.io/docs/latest/commands/zadd/) and [ZRANGE](https://redis.io/docs/latest/commands/zrange/) — score updates and ranked reads.
- [Redis XADD](https://redis.io/docs/latest/commands/xadd/) and [XREADGROUP](https://redis.io/docs/latest/commands/xreadgroup/) — adding stream entries and delivering them to workers.
- [Redis distributed locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) — releasing a reservation with a matching token.
- [HTTP caching, RFC 9111](https://httpwg.org/specs/rfc9111.html) — shared/private caches, cache keys, freshness, and response directives.
- [MDN HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) — practical caching, versioned resources, and managed-cache behavior.
- [Amazon CloudFront cache keys](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html) — response variants and edge-cache reuse.
- [Amazon CloudFront file versioning](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/UpdatingExistingObjects.html) — publishing updated files under new URLs.
- [Amazon CloudFront origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html) — object-store and HTTP origins.
- [How CloudFront delivers content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html) — viewer requests, cache hits, and origin fetches on misses.
- [Amazon CloudFront private content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html) — authorized file delivery with signed URLs or cookies.
- [Redis security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/) — trusted clients, network access, authentication, and encryption.
- [Ignas Pangonis: Redis — Introduction, Caching and Transactions (2022)](https://levelup.gitconnected.com/redis-introduction-caching-and-transactions-aa32d385aa2b)

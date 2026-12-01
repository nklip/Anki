# Redis

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Redis (“REmote DIctionary Server”) is a network-accessible data structure store that keeps its working data in memory and lets applications read and change it with commands.** It provides shared caches, sessions, counters, rankings, messaging, and short-lived coordination across application servers.

Start with the data model and a shared-counter example, then separate memory and recovery guarantees, choose a topology, and establish data ownership before applying the patterns.

1. [Models and internals](#1-models-and-internals)
2. [Atomicity and transactions](#2-atomicity-and-transactions)
3. [Memory and durability](#3-memory-and-durability)
4. [Deployment topologies](#4-deployment-topologies)
5. [Placement: Redis, CDN, durable](#5-placement-redis-cdn-durable)
6. [Patterns](#6-patterns)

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

Suppose a worker has temporarily reserved a report by storing a unique token under `lock:report`. It can use its actual token in place of the placeholder below to release its own reservation.

```text
DELEX lock:report IFEQ <unique-token>
```

Redis returns `1` if it deletes the matching key, or `0` if the key is missing or holds a different string. The conditional form reports an error for a non-string value. On older versions, a short Lua script can compare and delete in one operation. Sending `GET` and `DEL` separately leaves time for another worker to take the reservation between commands.

### Atomicity has a location

Redis Cluster divides keys among servers. It assigns each key to a numbered bucket called a **hash slot**. For ordinary multi-key commands, transactions, and scripts, related keys must share a slot. The names `cart:{u42}` and `cart-version:{u42}` use the same **hash tag**, `{u42}`, so Redis places both in the same slot.

Saving an order in a separate database is a second operation outside the Redis transaction. A lost reply poses a different problem. If the network drops the reply to `INCR`, the shop cannot tell from the timeout whether Redis counted the view. Sending the command again could count it twice.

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

## 6. Patterns

For each pattern, ask two questions. **What does Redis hold? What would the application do if that data disappeared?** The answers differ for a copy of a mug's price, a user's session, and a job someone is waiting for.

The numbered arrows trace a request through the backend. Where there is a **gateway**, it receives client requests or connections and passes them on. Letters such as **L** for login and **R** for a later read mark separate flows.

### 6.1. Group: Disposable copies

A disposable copy has an original elsewhere. If Redis loses the copy, the shop can still answer from the original.

#### **Pattern 1. Cache-aside: accelerate repeated reads**

When the mug is missing from the cache, the first shopper waits for a database read. The backend can leave a copy in Redis so the next shopper gets a faster reply. This is called **cache-aside** because the application manages the cache alongside the database.

![redis-cache-aside.svg](images/redis-cache-aside.svg)

**Request sequence.** Read **1–3** first. The shopper asks for product 42 and the API checks `GET product:42`. The reply determines the next step.

- **Hit.** Go straight to **7** and return the cached product.
- **Miss.** Read the database at **4–5**. The API can save a copy in Redis at **6**, then return the product at **7**.

**Required and optional.** A miss needs the database read. Filling Redis is optional for this shopper. If the fill fails after the database answered, the shopper can still see the mug.

**Redis data.** A small string such as `{"name":"Mug","price":12,"imageUrl":"/mug-v3.webp"}` with a 60-second TTL. Include currency in the key if the price varies by currency.

**Placement.** The database owns the catalog and the price used at checkout. The CDN can deliver the photo from object storage. Redis only needs its URL.

**Main trap.** If the price changes, the cached copy can show the old price. Even deleting the key after a database update has a race. A reader that fetched the old price just before the update might fill Redis just after the deletion. Check the price at its source for checkout. When freshness matters elsewhere, the application can use record versions to reject older fills.

If many shoppers miss the same popular key at once, all of them may hit the database. This is a **cache stampede**. Letting concurrent requests share one database lookup limits the load. During a Redis outage, also limit how many requests can fall back to the database at once.

### 6.2. Group: State Redis holds for a while

A session represents a signed-in user. A quota counter represents requests already used. A leaderboard represents scores from the current season. All three have a useful lifetime, but losing each has a different effect.

#### **Pattern 2. Shared sessions: any application instance can recognize the user**

A shopper signs in through server A and opens their account through server B. A **session** lets B recognize the shopper from a cookie containing a random session ID. The user's private session data stays on the server.

![redis-sessions.svg](images/redis-sessions.svg)

**Request sequences.** Follow the login and later visit separately.

- **Login (L1–L6).** The backend verifies the credentials against the account database. After verification it creates a Redis session with an expiry, waits for Redis to confirm storage, and sends the ID to the browser in a cookie.
- **Later visit (R1–R4).** The browser sends the cookie. Any backend can look up the ID in Redis and check that the user may access the requested page. A missing or expired session sends the shopper back to sign-in.

**Required and optional.** A protected request needs a valid session. Reading the session does not automatically extend its lifetime. The shop may choose to refresh an idle timeout on activity and still enforce an absolute deadline measured from login.

**Redis data.** A key such as `session:s8` can hold a user ID and login time. The backend sets the TTL on creation and deletes the key on logout.

**Placement.** The database owns accounts and password hashes. The CDN can serve shared login-page assets. The shopper's private account page needs its own cache controls.

**Main trap.** Losing a session can sign someone out. Losing a logout deletion during failover can have the opposite effect. A promoted replica may still recognize the old session. Choose recovery and revocation rules with both outcomes in mind.

#### **Pattern 3. Rate limiting: share a quota across gateways**

Suppose a user may make 100 requests per minute. If a request reaches gateway B after 100 have already passed through A, B needs to see that the user has spent the quota.

![redis-rate-limiting.svg](images/redis-rate-limiting.svg)

**Request sequence.** At **1–3**, the gateway asks Redis to check and update the shared counter. If Redis allows the request, **4A–6A** forward it to the backend and return its reply. If the limit is reached, **4B** returns HTTP `429 Too Many Requests`. The backend receives only allowed requests.

**Required and optional.** Every gateway must check the same quota before forwarding. A short Lua script can check the limit, count an allowed request, and set expiry together. If a client instead sends `INCR` and crashes before `EXPIRE`, the counter can remain in memory indefinitely.

**Redis data.** A fixed window uses one counter per user and period, such as `rate:u42:minute-123`. The next minute gets a new key. Another design, a **token bucket**, stores a balance that refills over time and spends a token on each allowed request.

**Placement.** The database owns the user's plan and its 100-request limit. Redis tracks usage in the current window. Some CDNs can also enforce limits at the edge, separately from caching responses.

**Main trap.** A user could send 100 requests at the end of one minute and 100 at the start of the next. Both windows obey the rule. Also decide what an unreachable Redis means for this endpoint. A gateway can allow requests, reject them, or temporarily apply a stricter local limit. Failover can lose recent counts, so keep billing records separately.

#### **Pattern 4. Derived views: leaderboards and counters**

A **derived view** is data calculated from records kept elsewhere. A game can save match results once and maintain a Redis ranking so visitors can see the leaders without recalculating every player's score.

![redis-leaderboard.svg](images/redis-leaderboard.svg)

**Request sequences.** Follow **W1–W6** for a score submission. The service validates the result, commits it to the database, updates Redis, and replies to the player. Follow **R1–R4** for a separate visitor who asks for the current leaders.

**Required and optional.** Save the result before updating the ranking. If a short delay is acceptable, the game can confirm the saved result after **W3** and update Redis at **W4–W5** in the background.

**Redis data.** These commands set two players’ scores and ask for the top ten. Positions start at zero. `REV` (Redis 6.2+) reads from highest to lowest and `WITHSCORES` includes each player's score.

```text
ZADD board:season9 950 player7 880 player2
ZRANGE board:season9 0 9 REV WITHSCORES
```

If those are the only players, Redis returns `player7` with 950 first, then `player2` with 880. The sorted set answers “Who ranks first?” For “How many matches have we played this season?”, a single string counter is enough. Run `INCR matches:season9` once per completed match.

**Placement.** The database or a durable event log keeps the match results needed to rebuild the ranking. The CDN can serve player avatars or a briefly cached public ranking.

**Main trap.** The game can crash after saving the result and before updating Redis. A **transactional outbox** covers that gap. The database saves the result and a “ranking update due” record in one transaction. A worker later reads that record and updates Redis. The worker must handle repeats and older events arriving late. Applying the same score increase twice would inflate the ranking.

### 6.3. Group: Messaging

A chat notification is useful while a user is online. An export job still needs a worker even if every worker disconnects for a minute. Pub/Sub delivers live notifications. A stream keeps jobs available for workers to pick up later.

#### **Pattern 5. Pub/Sub: deliver live notifications to connected subscribers**

**Publish/subscribe (Pub/Sub)** lets a sender publish to a named channel. Redis forwards the message to clients listening to that channel at the time. In the diagram, a gateway subscribes to `chat:room:9` at **S1** and keeps the subscription open.

![redis-pubsub.svg](images/redis-pubsub.svg)

**Request sequence.** A user sends “Hello.” The API checks room access and saves the message in the chat database (**1–3**). After the database confirms the save, the API publishes the message ID (**4**). Redis sends it to subscribed gateways (**5**), which can push it to connected users over an open WebSocket connection (**6**).

**Required and optional.** Saving first means that even a user who misses the live notification can find “Hello” in the room history. Downloading an attachment is a separate request (**A1–A4**). On a CDN hit, the download skips the trip to object storage (**A2–A3**).

**Redis data.** The channel carries a small event, such as `{"messageId":84}`. Delivery is **at most once** for a subscription. A gateway that was disconnected when the event arrived cannot ask the channel to replay it.

**Placement.** The database owns chat history. Object storage keeps attachments, and the CDN can deliver them to authorized users.

**Main trap.** A successful `PUBLISH` gives no confirmation from a user's device. If the API crashes between saving and publishing, an outbox can help it publish later. Offline users still need the saved history. In Cluster, ordinary Pub/Sub broadcasts across the cluster. **Sharded Pub/Sub** (Redis 7.0+) uses `SSUBSCRIBE` and `SPUBLISH` to limit that traffic to the shard responsible for the channel. Delivery remains at most once.

#### **Pattern 6. Streams and consumer groups: process background work**

A **stream** keeps entries that workers can read later. A **consumer group** lets several workers share the work and tracks which entries they have received. If a worker crashes halfway through an export, another worker can reclaim its pending job. With a plain list, `RPOP` would already have removed the job. To recover it using lists, a worker can use `LMOVE` to move the job into a processing list and remove it after success. The application must also requeue abandoned jobs.

In the export diagram, follow the numbered arrows from the request to the finished file. The group already exists when the workers begin reading.

![redis-streams.svg](images/redis-streams.svg)

**Request sequence.**

- **Submit (1–4).** The API saves job 42 in the database, appends a small entry to `jobs:exports` with `XADD`, and returns the job ID. The ID lets the user check on an export that may still be running.
- **Process (5–8).** A worker receives the entry with `XREADGROUP`, writes the report to object storage, and commits the file reference and ready status to the database. Only then does it acknowledge the delivery with `XACK`.
- **Check or download (P1–P3, D1–D2).** The user can check the status at any time. Once the file is ready, an authorized user can download it through the CDN. The CDN fetches the file from storage on a miss.

**Required and optional.** A worker can start as soon as the stream entry exists. It can finish even if the user never checks the status. Saving a job and appending to Redis are separate writes. An outbox lets the application recover a saved job that still needs to be added to the stream.

**Redis data.** The stream entry can hold just a job ID and a reference to the input. The group's **pending entries list** tracks deliveries waiting for acknowledgment. `XACK` removes the delivery from that list. The entry remains in the stream for later reads. Trimming the stream removes old entries. Other groups can read the same stream independently.

**Placement.** The database owns the request and its outcome. Object storage owns the report bytes. Choose retention and persistence for the stream so required work can survive an outage or be reconstructed.

**Main trap.** A worker can save the report and crash just before `XACK`. Another worker can reclaim an idle pending entry with `XAUTOCLAIM` (Redis 6.2+) and receive job 42 again. This is how **at-least-once processing** can repeat work. Make processing **idempotent**, meaning that a retry produces the same business outcome. For example, record a single completed report per job ID and return that report on a retry. Define when to retry or set a failed job aside.

### 6.4. Group: Coordination

Sometimes two requests refer to one intended action. For an order, charging twice would be a serious error. For a report, doing the same calculation twice may just waste time. That difference determines how much protection is needed.

#### **Pattern 7. Idempotency: make repeated API requests safe**

A shopper orders one mug. The shop saves order 901, but the connection drops before the shopper sees the confirmation. The client retries with the **same request ID**, `req7`, so the shop can recognize the same purchase and return order 901 again.

![redis-idempotency.svg](images/redis-idempotency.svg)

**Request sequence.** The client submits `POST /orders` with its request ID (**1**). The API checks Redis for a matching completed result (**2**). A hit returns order 901 at **5**. On a miss, the database finds the saved order or creates it and records the request ID in the same transaction (**3**). The API can cache that confirmed result (**4**) and return it (**5**).

**Required and optional.** The database enforces a unique pair of user ID and request ID. Even if two copies of the request arrive together, only one can create an order for that pair. The Redis lookup and fill are optional. Reusing the same ID with a different order should produce an error.

**Redis data.** `idempotency:u42:req7` can hold the saved order ID and a **request fingerprint** that describes the inputs, such as the mug ID and quantity. Set a TTL on this cached result. The API checks the fingerprint before returning a saved result. A request still in progress has no completed response to return.

**Placement.** The order and the record that prevents duplicates belong together in the database. The CDN can serve checkout scripts and styles (**D1**). Each confirmation belongs to the shopper who placed the order.

**Main trap.** A Redis key created with `SET ... NX` can disappear after the order is saved. If it were the only record of `req7`, a retry could create another order. Keep the durable record for the full period in which the shop accepts retries. A payment provider needs its own way to recognize a repeated charge because it runs outside the order database transaction.

#### **Pattern 8. Short-lived locks: reduce duplicate recomputation**

Suppose a popular report drops out of the cache and several workers try to rebuild it. A **lease** gives one worker a temporary claim. Other workers can wait briefly and look for the result instead of repeating the calculation immediately.

![redis-locks.svg](images/redis-locks.svg)

**Request sequence.** After the cache miss (**1**), each worker can try to acquire the lease (**2**). The winner (**3**) requests the report inputs and receives them from the database (**4a–4b**), rebuilds the summary, and fills the cache (**5**). It then tries to release its lease (**6**). Other callers can read and return the cached summary (**7–8**).

**Required and optional.** A cache hit skips the lease entirely. A worker that loses the claim can retry the cache or serve an older result if the application permits it. Once the winner has cached the summary, readers can use it even before release. If the winner crashes, the lease eventually expires.

**Redis data.** `SET lock:report <unique-token> NX PX 30000` means “set this key only if it is absent, with a lifetime of 30,000 milliseconds.” Each acquisition uses a fresh random token. On Redis 8.4+, `DELEX lock:report IFEQ <unique-token>` deletes the lease only if that token still matches. On earlier versions, a short Lua script can do the same. Only Redis checks this token when releasing the lease. Its random value carries no acquisition order, and the database never checks it on a write.

**Placement.** The database owns the report inputs. Redis holds the lease and the cached summary. A separately requested report file can go from object storage to the CDN and then to the user (**D1–D2**).

**Main trap.** Worker A can pause for longer than 30 seconds. Its lease expires, B acquires a new one, and A wakes up while B is still working. Both can still produce a result. Failover can also lose a lease. Use this design where overlap is acceptable.

When a stale writer could corrupt data, the database must enforce which writes it accepts. It can check the record’s version in the transaction that updates it. Another option is **fencing**. A fencing token increases with each new lease, and the worker includes it in every write to the protected resource. If the database has accepted B’s write with token 42, it rejects A’s later write carrying 41. The random token used by `DELEX` alone cannot provide that protection.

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

6. The shop saves order 901, but the shopper’s connection drops before the confirmation arrives. By the time the client retries, the cached response in Redis has expired. How can the shop return order 901 without placing a second order?

   <details>
   <summary>Answer</summary>

   The client retries with the same request ID. The shop looks up that ID for the same user in the order database. Because it saved the unique request record and the order in one transaction, it can check that the order details match and return the original confirmation.

   </details>

# Sources

- [Redis FAQ: the name means REmote DIctionary Server](https://redis.io/docs/latest/develop/get-started/faq/#where-does-the-name-redis-come-from)
- [Redis keys and values: naming conventions and expiration](https://redis.io/docs/latest/develop/using-commands/keyspace/)
- [Redis TTL: remaining lifetime and special return values](https://redis.io/docs/latest/commands/ttl/)
- [Redis data types: strings, hashes, lists, sets, sorted sets, and streams](https://redis.io/docs/latest/develop/data-types/)
- [Redis LMOVE and the reliable queue pattern](https://redis.io/docs/latest/commands/lmove/#pattern-reliable-queue) — worker crashes, processing lists, and retries.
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
- [Redis cache consistency](https://redis.io/blog/cache-consistency-strategies/) — stale values, fill races, and update ordering.
- [Redis session store: shared user state, expiry, and durability](https://redis.io/docs/latest/develop/use-cases/session-store/)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — authentication, session validation, and idle versus absolute expiration.
- [Redis INCR](https://redis.io/docs/latest/commands/incr/) — counters and rate-limiter atomicity.
- [Redis rate limiter](https://redis.io/docs/latest/develop/use-cases/rate-limiter/) — shared quotas, fixed windows, and token buckets.
- [Redis ZADD](https://redis.io/docs/latest/commands/zadd/) and [ZRANGE](https://redis.io/docs/latest/commands/zrange/) — score updates and ranked reads.
- [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/) — channels, subscriber delivery, and message-loss semantics.
- [Redis Sharded Pub/Sub](https://redis.io/docs/latest/develop/pubsub/#sharded-pubsub), [SPUBLISH](https://redis.io/docs/latest/commands/spublish/), and [SSUBSCRIBE](https://redis.io/docs/latest/commands/ssubscribe/) — Redis 7.0 introduction, channel slots, and propagation within one shard.
- [Redis XADD](https://redis.io/docs/latest/commands/xadd/), [XREADGROUP](https://redis.io/docs/latest/commands/xreadgroup/), [XACK](https://redis.io/docs/latest/commands/xack/), and [XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/) — enqueueing, consumer groups, pending work, acknowledgments, and recovery.
- [Redis distributed locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) — lease acquisition, token-checked release, failover hazards, and fencing guidance.
- [Martin Kleppmann, How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) — fencing tokens and how storage rejects stale writes.
- [AWS: Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) — request identifiers, atomic recording, and retry semantics.
- [PostgreSQL unique constraints](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-UNIQUE-CONSTRAINTS) — durable uniqueness enforcement.
- [AWS transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) — coordinating database changes with event publication.
- [HTTP caching, RFC 9111](https://httpwg.org/specs/rfc9111.html) — shared/private caches, cache keys, freshness, and response directives.
- [MDN HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) — practical caching, versioned resources, and managed-cache behavior.
- [Amazon CloudFront cache keys](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html) — response variants and edge-cache reuse.
- [Amazon CloudFront file versioning](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/UpdatingExistingObjects.html) — publishing updated files under new URLs.
- [Amazon CloudFront origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html) — object-store and HTTP origins.
- [How CloudFront delivers content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html) — viewer requests, cache hits, and origin fetches on misses.
- [Amazon CloudFront private content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html) — authorized file delivery with signed URLs or cookies.
- [Redis security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/) — trusted clients, network access, authentication, and encryption.
- [Ignas Pangonis: Redis — Introduction, Caching and Transactions (2022)](https://levelup.gitconnected.com/redis-introduction-caching-and-transactions-aa32d385aa2b)

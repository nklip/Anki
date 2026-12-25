# Redis. Patterns

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Choose a Redis pattern by asking what Redis holds and what the application should do if that data disappears.** An online shop can reload a mug's price from its catalog. A missing session may send a shopper back to sign-in. If a cached order confirmation disappears, the shop still needs to recognize a retry and return the original order.

These eight patterns follow one shop from browsing to checkout, including its seasonal game, support chat, and sales reports. Each section explains what the shop needs, what Redis does, where the data lives, and what can go wrong.

[Redis](../Redis/Readme.md) introduces keys, atomic commands, expiration, and failover. In the diagrams, the shop's **application programming interface (API)** receives requests. Follow the numbered arrows for one request. Letters distinguish separate paths, such as **L** for login and **R** for a later read.

1. [Speed up product reads with cache-aside](#1-speed-up-product-reads-with-cache-aside)
2. [Share a login across servers](#2-share-a-login-across-servers)
3. [Enforce one rate limit across gateways](#3-enforce-one-rate-limit-across-gateways)
4. [Rank players with a sorted set](#4-rank-players-with-a-sorted-set)
5. [Send live chat alerts with Pub/Sub](#5-send-live-chat-alerts-with-pubsub)
6. [Run background jobs with Redis Streams](#6-run-background-jobs-with-redis-streams)
7. [Make order retries idempotent](#7-make-order-retries-idempotent)
8. [Reduce duplicate work with a short lease](#8-reduce-duplicate-work-with-a-short-lease)

## 1. Speed up product reads with cache-aside

**The need.** Hundreds of shoppers open the page for product 42, a mug. The shop wants one database read to serve many visits. With **cache-aside**, the application looks for a saved copy first and loads the original only when it needs to.

Follow **1–3** to the cache lookup. Finding a copy is a **hit** and takes the API straight to **7**. A missing copy is a **miss**, so the API reads the database at **4–5**. Even if saving a copy at **6** fails, the shopper can still get the mug's details at **7**.

![redis-cache-aside.svg](images/redis-cache-aside.svg)

**In Redis.** The API sends `GET product:42`. After a miss it can save the result with a 60-second **time to live (TTL)**. The next request can use the copy until it expires or is removed.

```text
SET product:42 '{"name":"Mug","price":12,"imageUrl":"/mug-v3.webp"}' EX 60
```

**Where the data lives.** The catalog database owns the price used at checkout. If prices vary by currency, include the currency in the cache key. Redis keeps the photo's address. A **content delivery network (CDN)** can serve the photo from a nearby copy of the file in object storage.

**The trap.** Server A reads a price of 12 dollars from the database. Before A can fill the cache, server B updates the price to 14 dollars and deletes the Redis key. Then A writes the old price back into Redis. Check the price against the catalog at checkout. To reject older copies, the shop can compare record versions, provided it keeps the latest version number even when it removes the cached value.

If many requests miss together, they may all query the database. This is a **cache stampede**. Let callers share one lookup for the same key, as in [the short lease example](#8-reduce-duplicate-work-with-a-short-lease). Limit concurrent database lookups during a Redis outage too.

## 2. Share a login across servers

**The need.** A shopper signs in through server A. The next request lands on B. Both servers need access to the same **session**, the shop's record of that sign-in.

Read **L1–L6** for login, then **R1–R4** for the account page. Only the login path checks the password against the account database.

![redis-sessions.svg](images/redis-sessions.svg)

**In Redis.** After verifying the credentials, A creates a session under a random, unpredictable identifier (ID). A key such as `session:<id>` holds the user ID and login time and has a TTL. Once Redis confirms the write, A sends the session ID to the browser in a cookie. B uses that cookie to find the session, checks access, and serves the page. If the session is missing or expired, B asks the shopper to sign in again.

**Where the data lives.** The account and password hash stay in the database. Redis holds the active session. The CDN can share the login page's public files. The account page is private to the shopper.

**The trap.** Reading a session leaves its expiry unchanged. Suppose the shop allows 15 minutes of inactivity and at most eight hours from login. On each visit, the server resets the **idle timeout** to 15 minutes, capped at the original eight-hour **absolute deadline**.

Logout deletes the session. If a replica takes over before receiving that deletion, it may still recognize the old session. Decide how to enforce logout even when the new primary has an older copy.

## 3. Enforce one rate limit across gateways

**The need.** The shop allows 100 requests per user per clock minute. A **gateway** receives a request and decides whether to forward it. If gateway A has already allowed 100, gateway B must also know the quota is spent.

At **1–3** the gateway checks the shared count. Follow **4A–6A** for an allowed request or **4B** for a rejection. Only the first path reaches the backend.

![redis-rate-limiting.svg](images/redis-rate-limiting.svg)

**In Redis.** A **fixed window** gives each user a counter for each minute, such as `rate:user7:minute-123`. A short Lua script checks the count, increments it if the request is allowed, and sets an expiry when it creates the key. Redis runs the script atomically. If two requests arrive when the count is 99, one takes it to 100. The other gets the Hypertext Transfer Protocol (HTTP) response `429 Too Many Requests`.

A client that sends `INCR` and `EXPIRE` separately could crash between them and leave the counter in memory indefinitely.

**Where the data lives.** The database keeps the user's plan and its limit. Redis counts usage in the current window. The next minute has a new key. The shop can also set separate limits at the CDN before requests reach its gateways.

**The trap.** A client could send 100 requests at the end of one minute and 100 at the start of the next. Both windows obey the rule. To control bursts, a **token bucket** holds a limited supply of tokens, refills at a steady rate, and spends one token per allowed request.

Decide whether a gateway should allow traffic, reject it, or use a stricter local limit when Redis is unreachable. Failover can lose recent counts, so keep billing records separately.

## 4. Rank players with a sorted set

**The need.** The shop runs a seasonal game. Players want to see the top ten after each match. Recalculating every player's score for every visitor would repeat the same work.

Follow the write **W1–W6** and the separate read **R1–R4**. The game saves the validated match result at **W2–W3** before updating the ranking at **W4**.

![redis-leaderboard.svg](images/redis-leaderboard.svg)

**In Redis.** A **sorted set** gives each player one numeric score. `ZADD` sets or replaces scores. `ZRANGE` reads positions 0 through 9, including both ends. `REV` (Redis 6.2+) puts the highest score first, and `WITHSCORES` includes the numbers.

```text
ZADD board:season9 950 player7 880 player2
ZRANGE board:season9 0 9 REV WITHSCORES
```

With only these two players, the result is `player7` with 950, then `player2` with 880. To count matches, a single counter is enough. Run `INCR matches:season9` once per completed match.

**Where the data lives.** The ranking is a **derived view**, a result the shop can rebuild from the match records in its database. If a slight delay is acceptable, the game can confirm a saved match at **W3** and update the ranking in the background. The CDN can serve player avatars.

**The trap.** The game could crash after **W3** and before **W4**. A [transactional outbox](../Patterns.%20Transactional%20Outbox/Readme.md) saves the match and a request to update the ranking in one database transaction. A worker retries outstanding updates. Applying the same increase twice inflates a score. Setting the same total twice is safe, but a late, older total could still overwrite a newer one. The worker can check the player's score version and apply only newer updates in one atomic operation.

## 5. Send live chat alerts with Pub/Sub

**The need.** A shopper writes “Hello” in support chat. Everyone in the room should see it right away. Someone who reconnects later should find it in the conversation history.

Start at **S1**. A gateway that keeps connections open to users subscribes to `chat:room:9`. Follow **1–3** as the chat API checks access and saves message 84, then **4–6** as the alert reaches connected users.

![redis-pubsub.svg](images/redis-pubsub.svg)

**In Redis.** **Publish/subscribe (Pub/Sub)** sends messages to clients currently listening on a named channel. The gateway runs `SUBSCRIBE chat:room:9`. After the database confirms the save, the API publishes a small alert.

```text
PUBLISH chat:room:9 '{"messageId":84}'
```

Redis forwards the alert to subscribed gateways. Each can push it to users over a WebSocket, an open connection to the browser. In Redis Cluster, ordinary Pub/Sub sends messages across the cluster. **Sharded Pub/Sub** (Redis 7.0+) uses `SSUBSCRIBE` and `SPUBLISH` to keep that traffic within the group of servers responsible for the channel.

**Where the data lives.** The database keeps the conversation. Attachments live in object storage. Downloading one is a separate request (**A1–A4**). If the CDN has a usable copy, the download skips **A2–A3**.

**The trap.** Delivery is **at most once** per subscription. A disconnected gateway misses the alert, and the channel has no history to replay. A successful `PUBLISH` cannot confirm that a shopper saw “Hello.” An outbox can help if the API crashes between saving and publishing. A reconnecting shopper still needs to load the saved conversation.

## 6. Run background jobs with Redis Streams

**The need.** A merchant requests a sales export. The shop should accept job 42 immediately, even if every worker is offline for a minute. The job must remain available until a worker can take it.

Follow **1–4** for submission. The API saves the job, adds it to a stream, and returns the job ID. Work at **5–8** can start as soon as **3** succeeds. Checking the status (**P**) and downloading the file (**D**) are separate requests.

![redis-streams.svg](images/redis-streams.svg)

**In Redis.** A **stream** keeps entries for later reads. The API adds the job ID and a reference to its input. The `*` asks Redis to assign a stream entry ID, separate from the shop's job ID.

```text
XADD jobs:exports * jobId 42 inputRef obj7
```

The shop has already created a **consumer group** called `export-workers`. Workers use `XREADGROUP` to share new entries. The group keeps delivered entry IDs on a **pending entries list** until a worker acknowledges them. At **8**, `XACK` removes the ID from that list. The stream entry remains available to other groups until it is trimmed or deleted.

With a plain list, `RPOP` would remove the job as soon as a worker took it. A recoverable list queue can use `LMOVE` to move it to a processing list instead. The application then removes finished jobs and requeues abandoned ones.

**Where the data lives.** The database owns the request and its status. The worker writes the file to object storage at **6**, saves its address and marks the job ready at **7**, then acknowledges the entry. An authorized merchant can check progress at any time and download the finished file through the CDN.

**The trap.** A worker may finish **7** and crash before **8**. Another worker can use `XAUTOCLAIM` (Redis 6.2+) to take over a pending entry that has been idle long enough. This **at-least-once** approach can repeat work. Make the result **idempotent** so retries have the same effect. Keep one completed report per job ID and reuse it on retry. Set a retry limit for jobs that keep failing.

An outbox can recover the earlier gap between saving the job and calling `XADD`. Keep stream entries long enough to survive worker outages, and choose persistence or a way to requeue unfinished jobs if Redis loses data.

## 7. Make order retries idempotent

**The need.** Shopper `u42` orders one mug. The shop saves order 901, but the connection drops before the confirmation arrives. When the shopper retries, the shop should return order 901.

Follow **1–2** as the shopper sends `POST /orders` with the same request ID, `req7`, on both attempts. A matching completed result goes straight to **5**. On a miss, the API checks the database at **3** and can cache the result at **4**.

![redis-idempotency.svg](images/redis-idempotency.svg)

**In Redis.** The API can cache a confirmed order ID under `idempotency:u42:req7` with a TTL and a **request fingerprint**, a record of the inputs that identify the purchase. If the shopper reuses `req7` for two mugs instead of one, reject the changed request. A request still in progress has no completed confirmation to return.

**Where the data lives.** The order database requires both IDs and enforces `UNIQUE (user_id, request_id)`. It saves the request inputs, order, and result in one transaction. Even if two attempts arrive together, only one order for that pair can commit. On a retry the API checks the saved inputs and returns the original result. The CDN can serve shared checkout files (**D1**). Each confirmation is private.

**The trap.** A Redis key created with `SET ... NX` can expire, be evicted, or disappear during failover. A cache miss tells the API to check the database. It gives no evidence that the purchase failed. Keep the durable request record for the full retry period. A payment provider operates outside the database transaction, so use its idempotency mechanism for charge retries too.

## 8. Reduce duplicate work with a short lease

**The need.** Several members of the sales team open the same summary just after its cached copy expires. Rebuilding it once would save repeated database queries. A **lease** is a lock that gives one worker a temporary claim on the job.

Follow **1–3** to see who gets the lease. The winner reads the inputs at **4a–4b**, rebuilds the summary, fills the cache at **5**, and tries to release the lease at **6**. Other callers can read the summary at **7–8** as soon as the fill succeeds.

![redis-locks.svg](images/redis-locks.svg)

**In Redis.** A cache hit skips the lease. On a miss each worker tries the following command, replacing `<unique-token>` with a fresh random value for this attempt.

```text
SET lock:report <unique-token> NX PX 30000
```

`NX` creates the key only if it is absent. `PX 30000` gives it 30 seconds to live. Other workers can wait briefly and check the cache again, or serve an older result if the shop permits it. If the winner crashes, the lease expires.

On Redis 8.4+, the winner can release the lease with `DELEX lock:report IFEQ <unique-token>`. Redis deletes the key only if the token still matches. On older versions, use a short Lua script to compare and delete atomically. A separate `GET` followed by `DEL` could delete a new owner's lease.

**Where the data lives.** Redis holds the lease and the cached summary at `report:42`. The database keeps the report inputs. A separate file download (**D1–D2**) can use the CDN and object storage.

**The trap.** Worker A pauses for 35 seconds. Its lease expires, B takes over, and A wakes up while B is still working. Failover can also lose a lease. Use this pattern when occasional duplicate work is acceptable.

The random token protects the release. It cannot tell the database which worker is newer. If a stale write could corrupt data, the database can check the record version on update or enforce **fencing**. With fencing, each lease gets a strictly increasing number that accompanies every write. Once the database accepts B's write with token 42, it rejects A's later write with token 41.

## Check your understanding

Try answering each question before expanding its answer.

1. The database returns the mug's details, but the attempt to cache them fails. What should the shopper see? What happens on the next visit?

   <details>
   <summary>Answer</summary>

   The API can return the database result immediately. If the key is still missing on the next visit, the API reads the database again.

   </details>

2. A shopper signs in on A and stays active. Seven hours and 55 minutes later, B receives a request with a valid session cookie. Can B extend the session by another 15 minutes under the shop's eight-hour rule?

   <details>
   <summary>Answer</summary>

   B can read the shared session and its login time. Only five minutes remain before the absolute deadline, so B can extend the session at most to that deadline.

   </details>

3. A user sends 100 requests at 12:00:59 through gateway A and 100 at 12:01:00 through B. Both gateways share Redis. How can all 200 pass?

   <details>
   <summary>Answer</summary>

   They fall in two fixed windows. Even one gateway would allow the burst because the new minute has a fresh counter.

   </details>

4. A worker retries a match update for `player7`. How does setting the total to 950 twice differ from adding 50 twice? What if the player's total has since reached 980?

   <details>
   <summary>Answer</summary>

   Setting 950 twice leaves one score of 950. Adding 50 twice awards 100 points. A late update to 950 could still overwrite 980, so check the update's version before applying it.

   </details>

5. The chat gateway disconnects just before the API publishes message 84. Where can the shopper find “Hello” after reconnecting?

   <details>
   <summary>Answer</summary>

   Load the conversation through the chat API. The database has message 84 because the API saved it before publishing. Pub/Sub cannot replay the missed alert.

   </details>

6. A worker saves the finished report for job 42 and crashes before `XACK`. What should a worker that reclaims the entry do?

   <details>
   <summary>Answer</summary>

   Check job 42 in the database, reuse the completed report, and acknowledge the stream entry. The crash left the delivery pending even though the report was ready.

   </details>

7. The shop saves order 901, but the shopper's connection drops before the confirmation arrives. By the time the client retries, the cached response in Redis has expired. How can the shop return order 901 without placing a second order?

   <details>
   <summary>Answer</summary>

   The client retries with the same request ID. The shop looks up that ID for the same user in the order database. Because it saved the unique request record and the order in one transaction, it can check that the order details match and return the original confirmation.

   </details>

8. A's lease expires and B gets a new one. What stops A from deleting B's lease? What would stop A from overwriting a newer database result?

   <details>
   <summary>Answer</summary>

   The token check on release fails because B stored a different token. The database needs its own check, such as rejecting a fencing token below the highest one it has already accepted.

   </details>

# Sources

- [Redis cache-aside](https://redis.io/docs/latest/develop/use-cases/cache-aside/) and [cache consistency strategies](https://redis.io/blog/cache-consistency-strategies/) — cache hits, invalidation, stale reads, and stampedes.
- [Meta Engineering, Cache made consistent](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/) — competing updates, versions, and eviction.
- [AWS, Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/) — protecting databases during cache outages.
- [Redis SET](https://redis.io/docs/latest/commands/set/) and [EXPIRE](https://redis.io/docs/latest/commands/expire/) — conditional writes, expiry, and timeout renewal.
- [Redis session store](https://redis.io/docs/latest/develop/use-cases/session-store/) and [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — session IDs, server-side state, logout, and timeouts.
- [Redis replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/), [key eviction](https://redis.io/docs/latest/develop/reference/eviction/), and [persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) — data loss and recovery.
- [Redis rate limiter](https://redis.io/docs/latest/develop/use-cases/rate-limiter/) and [token buckets and fixed windows](https://redis.io/docs/latest/develop/use-cases/rate-limiter/nodejs/) — shared quotas and boundary bursts.
- [Redis INCR](https://redis.io/docs/latest/commands/incr/) and [Lua scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/) — counters, expiry races, and atomic updates.
- [MDN, 429 Too Many Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429) and [Cloudflare rate limiting rules](https://developers.cloudflare.com/waf/rate-limiting-rules/) — rejecting excess requests and limiting traffic at the edge.
- [Redis ZADD](https://redis.io/docs/latest/commands/zadd/) and [ZRANGE](https://redis.io/docs/latest/commands/zrange/) — score updates and ranked reads.
- [AWS transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) — reliable publication and duplicate handling.
- [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/) and [PUBLISH](https://redis.io/docs/latest/commands/publish/) — channels, recipients, and delivery guarantees.
- [Sharded Pub/Sub](https://redis.io/docs/latest/develop/pubsub/#sharded-pubsub), [SPUBLISH](https://redis.io/docs/latest/commands/spublish/), and [SSUBSCRIBE](https://redis.io/docs/latest/commands/ssubscribe/) — channel routing in Redis Cluster.
- [MDN, WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) — sending and receiving messages over an open connection.
- [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/) and [XADD](https://redis.io/docs/latest/commands/xadd/) — entry IDs, consumer groups, and retention.
- [Redis XREADGROUP](https://redis.io/docs/latest/commands/xreadgroup/), [XACK](https://redis.io/docs/latest/commands/xack/), and [XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/) — pending deliveries, acknowledgments, and recovery.
- [Redis LMOVE and the reliable queue pattern](https://redis.io/docs/latest/commands/lmove/#pattern-reliable-queue)
- [AWS, Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) and [PostgreSQL unique constraints](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-UNIQUE-CONSTRAINTS) — recording a request and its outcome together.
- [Stripe idempotent requests](https://docs.stripe.com/api/idempotent_requests) — safe payment retries and parameter checks.
- [Redis distributed locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) and [DELEX](https://redis.io/docs/latest/commands/delex/) — leases, failover, and token-checked release.
- [Martin Kleppmann, How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) — paused workers and fencing tokens.
- [MDN, HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching), [CloudFront content delivery](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html), and [private downloads](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html) — public files, cache hits, and access checks.

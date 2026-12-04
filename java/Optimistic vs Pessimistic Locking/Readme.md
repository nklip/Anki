# Optimistic vs. Pessimistic Locking

<sub>[Back to Java](../Readme.md#content)</sub>

**Choose optimistic locking when conflicts are rare and retrying is cheap.** A writer can read and calculate without holding a lock on the item. It saves the result only if the expected value or version still matches.

**Choose pessimistic locking when conflicts are frequent or redoing the work is expensive.** A writer takes a lock before reading the value it will change and holds it through the update. Competing writers may have to wait, so keep that work short.

Suppose a shop has eight units left. One order asks for two and another asks for seven. Each order fits on its own, but the shop can fill only one. The same decision arises whether two Java threads share a stock counter or two servers share a database row.

1. [How a reservation gets lost](#1-how-a-reservation-gets-lost)
2. [What the second order sees](#2-what-the-second-order-sees)
3. [Protecting stock in one Java process](#3-protecting-stock-in-one-java-process)
4. [Protecting a database row with Jakarta Persistence](#4-protecting-a-database-row-with-jakarta-persistence)
5. [Choosing a strategy](#5-choosing-a-strategy)

## 1. How a reservation gets lost

Suppose both checkouts read 8, check availability, and save the stock count they calculated. The first saves `8 − 2 = 6`. The second still remembers 8 and saves `8 − 7 = 1`. Both customers receive a confirmation for a total of nine units. The stock counter still shows one left.

This is a **lost update**. The second write overwrote the effect of the first. Protecting just the final assignment leaves a gap between checking availability and acting on it.

Read each column from top to bottom. On the left, checking the original value and saving its replacement form one **atomic** operation. Another writer cannot slip in between those two actions. On the right, one lock covers the whole decision, from reading stock through saving the result. The bottom panel compares the work repeated after a conflict with the time spent waiting for a lock.

![locking-strategies-overview.svg](images/locking-strategies-overview.svg)

| Dimension | Optimistic | Pessimistic |
|---|---|---|
| Assumption | Most writers will finish without a conflict. | Conflicts are likely or costly to discover late. |
| Coordination | Check the expected value or version as part of the write. | Acquire the lock before checking availability. |
| Contender | Can calculate concurrently, then retry or report a conflict if validation fails. | Waits for the lock, times out, or fails immediately. |
| Main cost | Repeating work after a failed check. | Acquiring the lock and waiting while another writer holds it. |
| Main risks | A **retry storm** when many writers repeatedly collide. One writer can suffer **starvation** if it keeps losing while others succeed. | **Convoying** when waiters pile up behind a delayed lock holder. A waiter can also suffer starvation, and transactions taking multiple locks can deadlock. |
| Good fit | Occasional edits to the same record, or a calculation that is cheap and safe to repeat. | Many requests for the same item with a short check and update. |

## 2. What the second order sees

Call the two database transactions T1 and T2. Each transaction groups changes so they commit together or roll back together. Assume T1 secures its two units first. The **version** starts at 5 and identifies the revision of the stock row that each checkout read.

Follow T2, the order for seven, down each side of the timeline. The database example uses PostgreSQL’s Read Committed isolation level and a waiting lock request.

![locking-conflict-timeline.svg](images/locking-conflict-timeline.svg)

- **Optimistic.** T2 reads 8 at version 5 and calculates 1. T1 commits 6 at version 6. T2’s write requires version 5, so it changes zero rows. That tells T2 its calculation is stale. Only after reloading 6 can it conclude that seven units are unavailable.
- **Pessimistic.** T1 locks the row before it reads 8. T2’s request for the same write lock waits. When T1 commits, T2 acquires the lock and reads 6. It declines the order on its first availability check.

Both paths leave six units. If T2 had asked for **one** unit, the optimistic version check would still have failed. Retrying that smaller reservation against 6 would succeed and leave 5.

## 3. Protecting stock in one Java process

### Optimistic updates with compare-and-set

`AtomicReference.compareAndSet` (CAS) takes an expected object and a replacement. It installs the replacement only if the current reference still points to the exact object the caller read. This is why `before` must stay immutable. Changing a field on the shared object would change stock before validation, and the reference would still match. Constructing a separate `after` keeps the proposed change private until CAS succeeds.

```java
import java.util.concurrent.atomic.AtomicReference;

class OptimisticStock {
    private record Stock(int available) {}

    private final AtomicReference<Stock> current =
            new AtomicReference<>(new Stock(8));

    boolean reserve(int units) {
        if (units <= 0) {
            throw new IllegalArgumentException("units must be positive");
        }

        while (true) {
            Stock before = current.get();
            if (before.available() < units) {
                return false;
            }

            Stock after = new Stock(before.available() - units);
            if (current.compareAndSet(before, after)) {
                return true;
            }
        }
    }
}
```

A failed CAS sends the caller around the loop to read stock and check availability again. A `false` return from **`reserve`** means that read found too few units. The loop can run several times, so keep actions such as charging a customer outside it.

Under heavy contention, threads can burn CPU calculating replacements that lose the next CAS. A retry limit bounds the work per request, and a short, randomized delay between attempts (**backoff**) can spread retries out. If unrelated products compete to update one shared inventory object, **sharding** splits it into independently updated groups. If contention centers on one product, queue its reservations or serialize them with a shared lock.

### Pessimistic updates with a shared lock

`ReentrantLock` lets one thread at a time enter the **critical section**, the code from acquiring the lock through releasing it. Every access to `available` here uses the same lock. The `finally` block releases it even when the method returns early.

```java
import java.util.concurrent.locks.ReentrantLock;

class LockedStock {
    private final ReentrantLock lock = new ReentrantLock();
    private int available = 8;

    boolean reserve(int units) {
        if (units <= 0) {
            throw new IllegalArgumentException("units must be positive");
        }

        lock.lock();
        try {
            if (available < units) {
                return false;
            }
            available -= units;
            return true;
        } finally {
            lock.unlock();
        }
    }
}
```

`lock()` can wait indefinitely. Use `tryLock(timeout, unit)` to get `false` if the wait expires, or `lockInterruptibly()` to let an interrupt end the wait with `InterruptedException`.

Try either class in JShell. Share **one instance** between the threads. Exactly one call returns `true` and either order can win.

```java
var stock = new OptimisticStock();  // Or: new LockedStock()
var first = new Thread(() -> System.out.println("2 units: " + stock.reserve(2)));
var second = new Thread(() -> System.out.println("7 units: " + stock.reserve(7)));
{
    first.start();
    second.start();
    first.join();
    second.join();
}
```

A `synchronized` method on the shared instance could also protect the count. A Java lock coordinates threads that share that lock object. Two servers selling from the same database row need to coordinate at the database. Conversely, locking the row leaves threads in either server free to change a shared Java object. Its mutable fields still need thread-safe access.

## 4. Protecting a database row with Jakarta Persistence

### Checking an entity version

Jakarta Persistence, originally the Java Persistence API (JPA), maps a Java object called an **entity** to database data. A field such as `@Version private long version;` identifies which revision of the product the object represents. The JPA implementation, called the **provider**, checks and advances that version when it writes a changed entity.

Here is one way the provider could express T2’s write for product 42. The proposed stock of 1 came from the earlier read of 8. The version check and the change belong in the same SQL statement.

```sql
UPDATE product
SET stock = 1, version = version + 1
WHERE id = 42 AND version = 5;
```

Once T1 has committed version 6, this statement updates zero rows. The provider raises `OptimisticLockException` and marks T2’s transaction for rollback. The exception can surface during a JPA method call, at `flush` when pending changes go to the database, or at commit. For example, calling `lock()` to obtain a pessimistic lock on a versioned entity already managed by the provider also requires a version check. If retrying makes sense, start a fresh transaction, reload the product, and check the **requested quantity** again.

A version check also works across an editing session. Carry the revision the user actually saw through to the save. If you load the newest revision and blindly copy old form fields onto it, the provider can accept the stale edit because you gave it the newest version. An HTTP client can carry the original revision in a similar way by returning the server’s strong entity tag in an `If-Match` header.

### Taking a write lock

In an active transaction, T2 can request a write lock as it first loads the product. This fragment assumes an existing product and an entity manager participating in the transaction.

```java
Product product = entityManager.find(
        Product.class, productId, LockModeType.PESSIMISTIC_WRITE);
```

Check stock and apply the reservation in that same transaction. Commit or rollback releases the lock. In PostgreSQL, a provider can implement this with `SELECT … FOR UPDATE`. A plain `SELECT` can still read committed data while a competing update or locking read waits. Even an optimistic SQL update may wait for another writer before the database can recheck its version condition.

| JPA lock mode | What the caller requests |
|---|---|
| `PESSIMISTIC_READ` | Request a shared lock. Other readers can hold compatible read locks on the same row while writers wait. A provider may use a stronger write lock. |
| `PESSIMISTIC_WRITE` | Reserve the entity for an update and serialize competing writers. |
| `PESSIMISTIC_FORCE_INCREMENT` | Take write protection and advance a versioned entity’s version even if its fields stay the same. |

If lock acquisition fails, `LockTimeoutException` means the database rolled back only the statement. `PessimisticLockException` means the transaction is marked for rollback. The standard JPA lock timeout is a hint whose effect depends on the provider and database.

A pessimistic lock covers specific rows and relationships. If the `Product` row holds a foreign key to a `Supplier`, locking the product protects that stored reference. Another transaction can still change the supplier’s details. If the reservation depends on those details staying stable, explicitly lock the supplier too.

## 5. Choosing a strategy

| Situation | A reasonable choice | Why |
|---|---|---|
| Two people occasionally edit the same product description | Keep the version from when each editor opened the form. On conflict, show the current text and let the editor reconcile the changes. | A person can spend minutes composing an edit. Holding a database lock that long makes other writers wait. |
| Many checkouts repeatedly compete for one product | Consider a write lock around the short availability check and reservation. | Each checkout makes its decision once it has the lock. Measure lock waits and timeouts alongside the retries this saves. |
| A reservation also charges a card | Give retries of the same payment a stable idempotency key if the payment service supports it. | Either locking strategy can protect stock. A database rollback cannot reverse a charge already accepted by a separate service. |

Match the protection to the **rule**. If stock is split across two warehouse rows, checking the version of just one row leaves the other free to change. If the decision depends on both, one option is to lock both rows in a consistent order before checking the total. Consistent ordering reduces the risk of **deadlock**, where each transaction holds a lock the other needs.

Measure conflicts and retries **per product**, along with time spent waiting for locks. If most products see few conflicts and one popular product accounts for most retries, use a **hybrid strategy**. Keep optimistic checks for ordinary reservations and route all reservations for the busy product through one queue or the same write lock. Bound automatic database retries so a customer can receive an answer even while contention remains high.

## Check your understanding

1. Two checkouts read 8 and then write 6 and 1. How can the shop oversell even though the stored count stays positive?

   <details>
   <summary>Answer</summary>

   Each checkout approved its order against the same eight units. Writing 1 erased the first order’s two-unit deduction, so the shop promised nine units.

   </details>

2. T2’s write against version 5 changes zero rows. Does that tell you whether its order can be filled?

   <details>
   <summary>Answer</summary>

   It tells you that the expected revision no longer matches in this example. Reloading reveals six units. An order for seven must be declined, while an order for one can be tried again.

   </details>

3. In the Java loop, why is it safe to construct a new stock object on every attempt but unsafe to charge the customer there?

   <details>
   <summary>Answer</summary>

   A failed CAS discards the candidate without changing shared stock. The loop may run again after a payment has already reached the payment service, creating a second charge.

   </details>

4. A browser form opened at version 5. At save time the server loads version 6 and copies all the old form fields onto it. Which version should the server use to detect a stale edit?

   <details>
   <summary>Answer</summary>

   Version 5, the revision the user edited. The save must be conditional on that revision. Using version 6 for the check can overwrite someone else’s changes.

   </details>

5. Two servers reserve stock from the same database row. Each uses its own Java lock. Where should they coordinate, and what would favor a pessimistic lock?

   <details>
   <summary>Answer</summary>

   Coordinate on the shared database row. If competing writes frequently force retries and the reservation transaction is short, locking the row before reading stock can save repeated work.

   </details>

# Sources

- [Java SE API — AtomicReference and compareAndSet](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html)
- [Java SE API — ReentrantLock](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)
- [Intel oneTBB Developer Guide — Lock convoying](https://www.intel.com/content/www/us/en/docs/onetbb/developer-guide-api-reference/2021-9/lock-pathologies.html)
- [Jakarta Persistence 3.2 specification, §3.5 — Locking and concurrency](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html#a2052)
- [Jakarta Persistence API — LockModeType](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/LockModeType.html)
- [Jakarta Persistence API — OptimisticLockException](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/OptimisticLockException.html)
- [AWS Architecture Blog — Optimistic contention, backoff, and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [PostgreSQL — Read Committed isolation](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED)
- [PostgreSQL — Row-level locks and deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-ROWS)
- [RFC 9110, §13.1.1 — If-Match and lost updates](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.1)
- [Stripe API — Idempotent requests](https://docs.stripe.com/api/idempotent_requests)

# Concurrency. LongAdder

<sub>[Back to Java](../Readme.md#content)</sub>

**`LongAdder` was added in Java 8 as part of JEP 155.**

Use a `LongAdder` when many threads count events and someone occasionally asks for the total. Think of a web server counting completed requests. Each worker just needs to record “one more.” Workers can add to different parts of the counter, and the dashboard adds those parts together when it calls `sum()`. Once every worker finishes, the total is exact. A dashboard reading taken while workers are active can miss an update made during the read.

1. [Counting requests from two threads](#1-counting-requests-from-two-threads)
2. [How striping helps writers](#2-how-striping-helps-writers)
3. [What a live sum can see](#3-what-a-live-sum-can-see)
4. [Time complexity](#4-time-complexity)
5. [Counting requests per route](#5-counting-requests-per-route)
6. [Choosing a counter in an interview](#6-choosing-a-counter-in-an-interview)

## 1. Counting requests from two threads

A plain `count++` reads a value, adds one, and writes it back. If two workers both read `40` before either writes, both can write `41`. One request disappears from the count. A shared `LongAdder` keeps both increments.

```java
import java.util.concurrent.atomic.LongAdder;

public class RequestCount {
    public static void main(String[] args) throws InterruptedException {
        LongAdder requests = new LongAdder();
        Runnable worker = () -> {
            for (int i = 0; i < 1_000; i++) {
                requests.increment();
            }
        };

        Thread first = new Thread(worker);
        Thread second = new Thread(worker);
        first.start();
        second.start();
        first.join();
        second.join();

        System.out.println(requests.sum()); // 2000
    }
}
```

The counter starts at zero. Each worker adds 1,000 to the same counter. Each `join()` waits for one worker to finish, so by the time the main thread calls `sum()`, all 2,000 increments are complete. Use `increment()` for one event, `add(n)` for a batch, and `decrement()` to subtract one. All three return `void`.

## 2. How striping helps writers

**Contention** occurs when threads compete to update the same memory location. OpenJDK 25 starts with one value, called `base`. If writers compete, it can spread later additions across several partial counters called **cells**. Splitting one logical counter this way is called **striping**. In the diagram, the first eight requests are already in `base`. Follow the four cell values down to see how `sum()` gets `8 + 5 + 4 + 7 + 2 = 26`.

![longadder-striped-cells.svg](images/longadder-striped-cells.svg)

To add one to a cell holding `5`, a writer can use **compare-and-set (CAS)**. It asks to replace `5` with `6` only if the cell still holds `5`. If another writer changed it first, the attempt fails and the writer can retry on another cell. Threads can share cells or change which cell they use.

With `AtomicLong`, every writer needs write access to the same block of cached memory (a **cache line**), so its ownership can pass back and forth between processor cores. With `LongAdder`, two writers that pick different cells can both succeed on their first CAS attempt because neither changes the value the other is checking.

In OpenJDK 25, a failed CAS on `base` prompts `Striped64` to try creating the first two cell slots. Repeated collisions can cause it to double the array, up to a limit based on the available processors. A small internal guard coordinates creating cells and growing the array. OpenJDK also pads cells to reduce **false sharing**, where writes to independent values interfere because the values share a cache line. This layout costs extra memory and can change between JDK versions.

## 3. What a live sum can see

An **atomic snapshot** would give the total as it stood at one instant during the call. `sum()` reads the base and each cell in turn. Consider an adder whose base and two cells all hold zero.

| In time order | Actual total |
|---|---:|
| The reader sees `0` in the base and `0` in the first cell. | 0 |
| A worker adds `10` to the first cell. | 10 |
| Another worker adds `1` to the second cell. | 11 |
| The reader sees `1` in the second cell and returns `0 + 0 + 1 = 1`. | 11 |

The total went from 0 to 10 to 11. The reader returned 1 because it saw the first cell early and the second cell late. Both updates are still there. A later `sum()` with no overlapping updates returns 11. `longValue()` has the same behavior as `sum()`.

**Reset between batches.** Once all writers have finished and before the next batch starts, `sumThenReset()` returns the completed total and resets the counter to zero. Use `reset()` when you only want to clear it.

The Java API describes `sumThenReset()` as equivalent in effect to calling `sum()` and then `reset()`. OpenJDK 25 uses an atomic exchange to read and clear the base and each cell it visits. If one reporter calls `sumThenReset()` while workers increment the counter, an overlapping increment is either collected by this call or left for a later one. Each part has its own cutoff, so the report can put a request on the wrong side of a minute boundary.

**Count by arrival time on a live server.** Record when each request arrives and count it in the minute containing that timestamp. Use a metrics library or reporting system that manages those intervals and can update an earlier minute when a request is reported late.

## 4. Time complexity

For **OpenJDK 25**, let **s** be the length of the cell array, counting empty slots. Before the array exists, **s = 0**. These costs describe work per call. The number of requests counted can grow without changing the cost of a read.

| Operation | Time | Where the work goes |
|---|---|---|
| `add(x)`, `increment()`, `decrement()` | **O(1)** on the fast path | One successful update to the base or a selected cell. Under contention, a call can retry any number of times. |
| Growing the array during an update | **O(s)** per resize | Doubling the array copies the old slot references. |
| `sum()`, `longValue()` | **O(1 + s)** | Read the base and visit every slot, even an empty one. |
| `reset()`, `sumThenReset()` | **O(1 + s)** | Visit the same slots and clear each populated cell. |

With no cells, a read costs **O(1)**. Once cells exist, the scan is **O(s)**. For example, after a million increments, an adder with eight slots checks eight slots plus the base. The adder itself occupies **O(1 + s)** space. This trade-off favors frequent updates and occasional reads.

## 5. Counting requests per route

For separate totals for `/login` and `/search`, use a `ConcurrentHashMap` whose keys are routes and whose values are adders. The map finds or creates the counter for a route. Workers hitting a popular route can then increment that same adder concurrently.

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.LongAdder;

public final class RequestMetrics {
    private final LongAdder total = new LongAdder();
    private final ConcurrentHashMap<String, LongAdder> byRoute =
            new ConcurrentHashMap<>();

    public void record(String route) {
        total.increment();
        LongAdder count = byRoute.computeIfAbsent(route, key -> new LongAdder());
        count.increment();
    }

    public long total() {
        return total.sum();
    }

    public long countFor(String route) {
        LongAdder count = byRoute.get(route);
        return count == null ? 0L : count.sum();
    }
}
```

If two workers record the first requests to `/login`, `computeIfAbsent` installs one adder for the key and returns it to both callers. Once both finish, that route has a count of 2. A live dashboard can see the overall count change before the route count because `record` updates the two adders separately.

## 6. Choosing a counter in an interview

**What must each caller get back?** Follow the arrows in the diagram. With `AtomicLong`, all four writers update one value. Starting at 24, `incrementAndGet()` returns 25. Starting at the same 24, `getAndIncrement()` returns 24 and leaves 25 for the next caller. A `LongAdder` writer updates just one part. Once the counter is striped, no single field holds the total, so `LongAdder` has no `incrementAndGet()`, `getAndIncrement()`, or `compareAndSet()` method.

![longadder-vs-atomiclong.svg](images/longadder-vs-atomiclong.svg)

| Requirement | Choice | Why |
|---|---|---|
| Count requests for a dashboard with many writers | `LongAdder` | Spreading writes can increase the number of updates completed per second. |
| Hand each caller a distinct sequence number | `AtomicLong.getAndIncrement()` | It returns the previous value and increments it in one indivisible operation. |
| Read one current value frequently, with few writers | `AtomicLong.get()` | Each read looks at one value. There is little writer contention to relieve. |
| Admit at most ten jobs at once | A `Semaphore` with ten permits | `tryAcquire()` claims an available permit in one operation. Each admitted job releases its permit when finished. |

Why does `if (inUse.sum() < 10)` followed by `inUse.increment()` fail as a limit? Two workers can both see 9 before either adds one, so both enter. With an `AtomicLong`, a worker can read the count into `seen`, check that it is below 10, and call `compareAndSet(seen, seen + 1)`. Only one caller can claim the last slot this way. A caller whose CAS fails must read the count and check the limit again, as in [the CAS retry-loop pattern](../Concurrency.%20CAS/Readme.md#the-cas-retry-loop-pattern).

For a running maximum across workers, use `new LongAccumulator(Long::max, Long.MIN_VALUE)`, and for a sum of `double` values, use `DoubleAdder`.

**A short interview answer.** “I'd choose `LongAdder` for a busy request counter. Writers can update different cells. An increment takes constant time when it succeeds on the first try. Reading the total scans the cells, so a live read can miss a concurrent update. For ticket numbers I'd use `getAndIncrement()` on a shared `AtomicLong` so each caller gets its own number.”

## Check your understanding

1. Two workers each call `increment()` 1,000 times. Why does the example always print 2,000?

   <details>
   <summary>Answer</summary>

   Both workers share one adder, which keeps each increment. The main thread joins both workers before reading, so there are no updates in progress.

   </details>

2. Two writers choose the same cell. What stops one increment from overwriting the other?

   <details>
   <summary>Answer</summary>

   Each checks the expected cell value as part of its update. Once one changes the value, the other's attempt with the old value fails. It can retry, possibly on another cell.

   </details>

3. A dashboard calls `sumThenReset()` every minute while workers keep counting. Can it assign every request to the exact minute it arrived?

   <details>
   <summary>Answer</summary>

   No. The reporter clears different cells at different times. Group requests by their arrival timestamps so a request received at `12:00:59` counts toward the 12:00 minute even if its worker reports it at `12:01:01`.

   </details>

4. An adder has 16 slots, only three of which contain cells. How much work do one `sum()` and one successful first-attempt increment do?

   <details>
   <summary>Answer</summary>

   The sum reads the base and checks all 16 slots, so it is linear in the array length. The increment updates one location in constant time. A contended increment may have to retry.

   </details>

5. Two workers record the first two requests for the same route. What does the map protect, and what does the adder protect?

   <details>
   <summary>Answer</summary>

   The map installs one shared adder for the route. The adder records both increments. Once both workers finish, the route count is 2.

   </details>

6. Two cashiers each call `increment()` and then `sum()` to issue a ticket. Can they print the same number?

   <details>
   <summary>Answer</summary>

   Yes. Both increments can finish before either cashier reads the total. Have both cashiers call `getAndIncrement()` on the same `AtomicLong` to assign each one a distinct number.

   </details>

# Sources

- [OpenJDK JEP 155 — Concurrency Updates](https://openjdk.org/jeps/155)
- [Oracle Java Tutorial — Thread Interference](https://docs.oracle.com/javase/tutorial/essential/concurrency/interfere.html)
- [Java SE 25 — LongAdder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html)
- [OpenJDK 25 — LongAdder update, sum, and reset implementation](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/atomic/LongAdder.java)
- [OpenJDK 25 — Striped64 cells, retries, and resizing](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/atomic/Striped64.java)
- [Apache Beam Programming Guide — Fixed time windows](https://beam.apache.org/documentation/programming-guide/#fixed-time-windows)
- [Java SE 25 — Thread.join](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html#join())
- [Java SE 25 — ConcurrentHashMap.computeIfAbsent](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html#computeIfAbsent(K,java.util.function.Function))
- [Java SE 25 — AtomicLong](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicLong.html)
- [Java SE 25 — LongAccumulator and the running maximum example](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/LongAccumulator.html)
- [Java SE 25 — DoubleAdder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/DoubleAdder.html)
- [Java SE 25 — Semaphore](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Semaphore.html)

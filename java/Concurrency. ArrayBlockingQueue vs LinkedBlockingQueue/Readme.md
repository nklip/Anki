# Concurrency. ArrayBlockingQueue vs LinkedBlockingQueue

<sub>[Back to Java](../Readme.md#content)</sub>

**Java 5 introduced the array-backed `ArrayBlockingQueue` and the node-based `LinkedBlockingQueue` as part of its concurrency utilities (JSR 166).**

Both let threads hand off jobs in **first-in, first-out (FIFO)** order. A **producer** adds jobs at the back (the tail). A **consumer** takes the oldest job from the front (the head). If the queue is empty, a consumer can wait for work. If the queue is full, a producer can wait for space.

Both can cap the number of waiting jobs. `ArrayBlockingQueue` requires a capacity and reuses its slots behind one lock. `LinkedBlockingQueue` takes an optional capacity and allocates a node for each job. In OpenJDK 25 it uses separate locks so a producer can add a job while a consumer removes another.

1. [What happens when the queue fills?](#1-what-happens-when-the-queue-fills)
2. [How the two queues store jobs](#2-how-the-two-queues-store-jobs)
3. [Time complexity of the main methods](#3-time-complexity-of-the-main-methods)
4. [Which queue would you choose?](#4-which-queue-would-you-choose)
5. [A queue in Java code](#5-a-queue-in-java-code)
6. [What changes in a thread pool?](#6-what-changes-in-a-thread-pool)

## 1. What happens when the queue fills?

Suppose a queue holds two jobs, A and B, in that order. A producer calls `put(C)` and waits. When a consumer calls `take()`, it gets A and frees one slot. The producer can now add C behind B. Follow the top row for the full queue and the bottom row for a consumer waiting on an empty queue.

![blocking-queue-backpressure.svg](images/blocking-queue-backpressure.svg)

Both classes implement `BlockingQueue<E>`, where `E` is the type of item. Choose the method by what the calling thread should do if it cannot make progress.

| What should the caller do? | Insert at the tail when full | Remove the head when empty |
| --- | --- | --- |
| Use a failure value | `offer(e)` returns `false` | `poll()` returns `null` |
| Wait until the operation can succeed | `put(e)` waits for space | `take()` waits for an item |
| Give up after a timed wait | `offer(e, time, unit)` returns `false` on timeout | `poll(time, unit)` returns `null` on timeout |
| Treat failure as an error | `add(e)` throws `IllegalStateException` | `remove()` throws `NoSuchElementException` |

To *read* the head and leave it in place, use `peek()` (returns `null` when empty) or `element()` (throws `NoSuchElementException` when empty). Both queues reject `null` items, so a `null` result from `peek()` or `poll()` means the queue was empty.

The waiting and timed methods can throw `InterruptedException` if the thread is interrupted. Untimed `offer()` and `poll()` skip the wait for space or data. They can still wait to acquire an internal lock. Lock acquisition and thread scheduling can also extend the elapsed time of a timed call.

## 2. How the two queues store jobs

A **lock** lets one thread at a time change the state it protects. Both panels show the same two jobs, A and B. Look for where the next job would go and which lock a producer needs to put it there. These details describe OpenJDK 25.

![blocking-queue-storage-and-locks.svg](images/blocking-queue-storage-and-locks.svg)

**ArrayBlockingQueue.** Its fixed-size array of job references works as a **ring buffer** (also called a **circular buffer**). A producer writes at `putIndex` and advances it. A consumer takes the job at `takeIndex`, clears that slot, and advances `takeIndex`. Each index wraps back to slot 0 after the last slot. Both updates use one lock, which the consumer releases before processing the job.

For example, start with an empty three-slot queue and add A, B, then C. The array holds `[A, B, C]`, and `putIndex` has wrapped to slot 0. Taking A frees slot 0, so adding D reuses it. The array now holds `[D, B, C]`. Since `takeIndex` points to slot 1, the next three calls to `take()` return **B, C, D** in FIFO order. B and C stayed in their original slots.

**LinkedBlockingQueue.** Each queued job has a node holding the job reference and a link to the next node. The queue remembers its tail, so a producer can append a node directly. A consumer advances the head from a dummy node to the first job's node and clears that node's job reference. Separate locks, `putLock` and `takeLock`, let these updates overlap. Signalling the opposite end can require its lock, and `remove(value)` takes both locks.

### How the queues coordinate producers and consumers

Both ends share an `AtomicInteger` named `count`. After linking a node, `put()` calls `count.getAndIncrement()` under `putLock`. After removing the head item, `take()` calls `count.getAndDecrement()` under `takeLock`. Each call returns the previous count and changes it by one in a single atomic step, so concurrent updates cannot overwrite each other.

Both queues use `ReentrantLock` to protect insertions and removals. Inside `ReentrantLock`, **compare-and-set (CAS)** lets a thread acquire a free lock by changing the lock’s state to `1` (held) only if it is still `0` (free). The check and the change happen in one indivisible step. **Neither queue is lock-free.** If a producer pauses while holding the lock for insertion, another producer must wait to insert, even when the queue has room.

When a queue is full, a waiting producer releases its lock so a consumer can free space. The queue uses two **conditions**, `notFull` and `notEmpty`, to wake the appropriate side. A woken thread reacquires the lock and checks again because another thread may have taken the opportunity, or the thread may have woken without a signal.

## 3. Time complexity of the main methods

**Adding at the tail and removing from the head take O(1) queue work in both implementations. Finding a particular job can take O(n).** Here `n` is the number of queued items. O(1) means the amount of work stays constant as the queue grows. O(n) means the work can grow in proportion to the number of items.

| Method | Cost for both queues | Why |
| --- | --- | --- |
| `add(e)`, `offer(e)`, `put(e)`, timed `offer` | O(1) | Write one array slot or link one node at the known tail. |
| `remove()`, `poll()`, `take()`, timed `poll` | O(1) | Advance one array index or move the head to the next node. |
| `peek()`, `element()` | O(1) | Read the head directly. |
| `size()`, `isEmpty()`, `remainingCapacity()` | O(1) | Both keep an item count. The array queue reads it under its lock. The linked queue reads its atomic counter. |
| `contains(value)`, `remove(value)` | O(n) worst case | Scan for a match. For an interior removal, the array shifts later entries and the linked queue relinks the neighbors it found. |
| `drainTo(batch, limit)`, `drainTo(batch)` | O(k) for `k` items transferred | Visit each transferred item once. The limited form stops at the limit or when the available items run out. |
| `clear()`, `toArray()` | O(n) | Clear each queued reference or copy each one into the result. |
| Iterate over the whole queue | O(n) for a stable queue | Visit each item once. |

These costs count the work on queue elements in OpenJDK 25. They assume constant-time equality checks and destination inserts, and exclude thread coordination and bookkeeping for active iterators. For example, `take()` on an empty queue may wait indefinitely. Once an item is available and the thread gets the lock, the head update still takes O(1) work.

A useful interview distinction is **taking the next job versus cancelling a named job**. Even in a linked queue, unlinking a known node is cheap, but `remove(job)` starts with a value. It may visit every node looking for that job.

## 4. Which queue would you choose?

### Capacity is an application decision

Suppose producers submit 120 jobs per second and consumers can take 100. At steady rates, 20 extra jobs accumulate each second. An empty 100-slot queue fills in about five seconds. More slots buy time during a burst. If that rate difference persists, any fixed queue eventually fills.

**Both queues have a fixed capacity.** With `ArrayBlockingQueue`, you must choose it. With `LinkedBlockingQueue`, you can choose it or use the default.

- `new ArrayBlockingQueue<>(100)` holds up to 100 jobs and reserves all 100 array slots up front.
- `new LinkedBlockingQueue<>(100)` also holds up to 100 jobs. It allocates a node for each job as it arrives.
- `new LinkedBlockingQueue<>()` defaults to `Integer.MAX_VALUE` (2,147,483,647 jobs). This is called **effectively unbounded** because the application can run out of memory long before the queue reaches that limit.

Only jobs **currently in the queue** count toward its capacity. A job still held by a waiting producer or already taken by a worker uses memory outside the queue.

When callers should slow down as workers fall behind, use a bounded queue and `put()`. Making producers wait this way is **backpressure**. When callers have a time budget, use timed `offer()` and decide what to do when it returns `false`.

### An interview answer

> “For a worker that can buffer 100 jobs, I'd start with an `ArrayBlockingQueue` of capacity 100. It reuses those slots and avoids allocating a queue node for every job. If the one lock is making producers and consumers wait on each other, I'd test a `LinkedBlockingQueue` with the same capacity. Its two locks allow overlap, at the cost of allocating nodes. Either way, I'd decide what the producer should do when all 100 places are taken.”

If the queue usually holds ten jobs but must allow a million, the linked queue can start small. The array queue reserves a million reference slots up front. To compare speed, measure **throughput** (jobs handed off per second) and **latency** (how long one handoff takes) with the same capacity and realistic numbers of producers and consumers. Linked queues often deliver higher throughput, but allocating nodes can make latency more variable.

**Fairness** controls which waiting thread gets its turn. `new ArrayBlockingQueue<>(100, true)` grants waiting threads access in FIFO order, usually at a throughput cost. Its default is nonfair. `LinkedBlockingQueue` has no public fairness switch. Jobs still leave the head in FIFO order with either implementation. Two workers can finish out of order if the first job takes longer.

## 5. A queue in Java code

### One thread makes the order easy to see

Save this as `QueueMethodsDemo.java`. Both calls print `false`, `A`, `true`, `B`, `B`, `C`, then `null`. Trace the two appearances of B to see the difference between inspecting and removing the head.

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;

public final class QueueMethodsDemo {
    public static void main(String[] args) throws InterruptedException {
        demonstrate(new ArrayBlockingQueue<>(2));
        demonstrate(new LinkedBlockingQueue<>(2));
    }

    private static void demonstrate(BlockingQueue<String> queue)
            throws InterruptedException {
        queue.put("A");
        queue.put("B");
        System.out.println(queue.offer("C")); // false, both slots are full
        System.out.println(queue.take());     // A
        System.out.println(queue.offer("C")); // true, C joins behind B
        System.out.println(queue.peek());     // B stays at the head
        System.out.println(queue.take());     // B
        System.out.println(queue.take());     // C
        System.out.println(queue.poll());     // null
    }
}
```

Replacing the first `offer("C")` with `put("C")` would leave the only thread waiting for a slot. It could never reach the `take()` that frees one.

### A worker can wait while the producer runs

In `QueueWorkerDemo.java`, the main thread submits three jobs. The worker takes and processes them one at a time. A reserved value, `STOP`, tells it when to exit.

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;

public final class QueueWorkerDemo {
    private static final String STOP = "<STOP>";

    public static void main(String[] args) throws InterruptedException {
        boolean useLinked = args.length > 0 && args[0].equals("linked");
        BlockingQueue<String> queue = useLinked
                ? new LinkedBlockingQueue<>(2)
                : new ArrayBlockingQueue<>(2);

        Thread consumer = new Thread(() -> {
            try {
                while (true) {
                    String job = queue.take();
                    if (STOP.equals(job)) {
                        return;
                    }
                    System.out.println("Processed " + job);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "consumer");

        consumer.start();
        try {
            queue.put("report-A");
            queue.put("report-B");
            queue.put("report-C");
            queue.put(STOP);
            consumer.join();
        } finally {
            consumer.interrupt();
            consumer.join();
        }
    }
}
```

Compile both examples and run the worker with either queue.

```bash
javac QueueMethodsDemo.java QueueWorkerDemo.java
java QueueMethodsDemo
java QueueWorkerDemo
java QueueWorkerDemo linked
```

Both worker runs print the three reports in order. `join()` waits for the worker to exit. On interruption, the worker restores its interrupt status and exits. The `finally` block also lets main interrupt and join the worker if main's own wait is interrupted.

A blocking queue has no built-in `close()`. This stop message, often called a **poison pill**, must be distinct from every real job. With several workers that each exit after consuming one stop message, send one per worker after all producers finish. A worker failure needs its own handling, since a producer can remain blocked if nobody drains a full queue.

### What is safe across threads?

- **Handing off a job.** Writes a producer makes before putting a job into the queue are visible to the consumer after it takes that job. This is a *happens-before* guarantee. If the producer keeps modifying the same object afterward, those later writes need their own coordination.
- **Claiming a slot.** `remainingCapacity()` is a snapshot. If two producers see one free slot, both might call `add(job)` and one could get an exception. Call `offer(job)` once and use its result. Similarly, `poll()` checks for work and claims it in one call.
- **Looking at queued jobs.** Iterators are *weakly consistent*. They can run while the queue changes and may reflect those changes. A worker claims a job by removing it from the queue.

## 6. What changes in a thread pool?

A `ThreadPoolExecutor` normally starts workers up to its `corePoolSize`, then tries to queue incoming tasks with `offer()`. If a bounded queue fills, the executor tries to start another worker up to `maximumPoolSize`. If that also fails, it calls its rejection handler.

For example, a pool with 2 core workers, a maximum of 8, and a default `LinkedBlockingQueue` can keep accumulating tasks while only 2 workers process them. The successful calls to `offer()` give the executor no reason to create worker 3. A bounded queue lets the pool reach the worker-growth decision sooner. The full-queue path is growth or rejection, so submitting a task does **not** implicitly wait for a free slot.

## Check your understanding

1. A linked queue of capacity two contains A and B. What happens if a producer calls `offer(C)`? What changes if it calls `put(C)`?

   <details>
   <summary>Answer</summary>

   With both slots occupied, `offer(C)` returns `false`. `put(C)` waits for a free slot unless interrupted. If a consumer takes A and the producer adds C, the queue holds B then C.

   </details>

2. Can a producer enqueue while a consumer processes a job from the array queue? What extra overlap can the linked queue allow?

   <details>
   <summary>Answer</summary>

   Yes. The array queue releases its lock before `take()` returns. In the linked queue even the tail update and head update can overlap. Both ends share the count, and a full queue can still make a producer wait.

   </details>

3. Why can `remove()` be O(1) while `remove(job)` is O(n), even with linked nodes? How can an O(1) `take()` last a minute?

   <details>
   <summary>Answer</summary>

   Both queues know their head. Finding a specific job can require scanning every item before removing it. An empty queue can leave `take()` waiting a minute for a producer even though the eventual head update takes constant work.

   </details>

4. With 120 jobs arriving per second and 100 leaving, which queue prevents overload? What would a capacity of 100 change?

   <details>
   <summary>Answer</summary>

   Either queue gains about 20 jobs per second until it fills, about five seconds from empty. With either bounded queue the producer can wait, time out, or handle a failed offer. The consumers still have the same processing capacity.

   </details>

5. If a nonfair array queue serves A before B, can B finish first? Would turning on fairness change that?

   <details>
   <summary>Answer</summary>

   Yes. A second worker can finish B while the first worker is still processing A. Fairness changes the order in which waiting threads gain access to the queue. It does not schedule their work after removal.

   </details>

6. Two producers each see one free slot. How should they submit their jobs if neither can wait for space?

   <details>
   <summary>Answer</summary>

   Each calls `offer(job)` and handles its result. If no consumer frees another slot, only one offer can succeed. Reading the free-slot count never reserves it.

   </details>

7. A busy pool has two core workers, a maximum of eight, and a default linked queue. Why might it stay at two workers while its backlog grows?

   <details>
   <summary>Answer</summary>

   After reaching the core size the executor tries `offer()`. As long as the queue accepts the task, the pool normally keeps the existing workers. A failed offer can trigger growth up to eight workers, followed by rejection if the task still cannot be accepted.

   </details>

# Sources

- [Java Community Process — JSR 166, Concurrency Utilities](https://jcp.org/en/jsr/detail?id=166)
- [Java SE 25 — BlockingQueue operations, memory visibility, and shutdown](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/BlockingQueue.html)
- [Java SE 25 — ArrayBlockingQueue capacity and fairness](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ArrayBlockingQueue.html)
- [Java SE 25 — LinkedBlockingQueue capacity and performance characteristics](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/LinkedBlockingQueue.html)
- [OpenJDK 25 — ArrayBlockingQueue storage, locks, and method implementations](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ArrayBlockingQueue.java)
- [OpenJDK 25 — LinkedBlockingQueue storage, locks, and method implementations](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/LinkedBlockingQueue.java)
- [OpenJDK 25 — ReentrantLock acquisition with compare-and-set](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/locks/ReentrantLock.java)
- [OpenJDK 25 — AtomicInteger increment and decrement operations](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/atomic/AtomicInteger.java)
- [Java SE 25 — AbstractQueue implementations of add, remove, and element](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/AbstractQueue.html)
- [Java SE 25 — Condition waits and signals](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Condition.html)
- [Java SE 25 — Concurrency utilities and weakly consistent iteration](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html)
- [Java SE 25 — Thread interruption and join](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html)
- [Java SE 25 — ThreadPoolExecutor queuing and rejection](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)
- [OpenJDK 25 — ThreadPoolExecutor task admission in execute](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ThreadPoolExecutor.java)

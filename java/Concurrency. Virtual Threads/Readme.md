# Concurrency. Virtual Threads

<sub>[Back to Java](../Readme.md#content)</sub>

**Virtual threads became final in JDK 21 with JEP 444.**

**Why this matters.** A classic Java server gives each request its own platform thread, which is an operating-system thread. Those are expensive, so servers keep a pool of about 200. When requests spend most of their time waiting for a database or another service, the pool runs out long before the CPU does. A **virtual thread** is a cheap `java.lang.Thread` managed by the JVM. You can have one per request, even a million of them, and keep writing plain blocking code.

**The running example.** An order service receives 5,000 requests per second. Each request calls a stock service and waits 200 ms for the answer, using about 1 ms of CPU. We follow these orders through every section.

[**Prerequisites:** Vocabulary](#prerequisites-vocabulary)

**The six steps to using virtual threads well:**

1. [Why platform threads run out](#1-why-platform-threads-run-out)
2. [Mount, block, and resume](#2-mount-block-and-resume)
3. [Creating virtual threads](#3-creating-virtual-threads)
4. [Do not pool virtual threads](#4-do-not-pool-virtual-threads)
5. [Pinning since JDK 24](#5-pinning-since-jdk-24)
6. [Where virtual threads help](#6-where-virtual-threads-help)

## Prerequisites: Vocabulary

| Term | Meaning |
|---|---|
| **Platform thread** | A Java thread wrapped around one OS thread for its whole life |
| **Virtual thread** | A Java thread with its own stack and identity, run by the JVM on borrowed platform threads |
| **Carrier** | A platform thread that is currently running a virtual thread |
| **Mount / unmount** | Put a virtual thread on a carrier / take it off while it waits |
| **Pinned** | A blocked virtual thread that cannot unmount, so its carrier waits too |

## 1. Why platform threads run out

Concurrency needed = arrival rate × time per request (Little's Law). For our service: 5,000/s × 0.2 s = **1,000 orders in flight**.

With a pool of 200 platform threads, at most 200 orders run at once, so the service peaks at 200 ÷ 0.2 s = **1,000 orders/s**. The other 4,000 per second queue up, while the CPU is almost idle: each thread spends 199 of every 200 ms asleep.

A pool of 1,000 OS threads is possible but costly: each reserves a large native stack. The old fix was asynchronous code (`CompletableFuture` chains, reactive streams), which scales but is hard to read and debug. Virtual threads keep simple one-thread-per-request code and remove the limit.

## 2. Mount, block, and resume

Many virtual threads share a few carriers, by default about one per CPU core. Read the top half of the diagram for this M:N structure, then follow virtual thread A along the bottom.

![concurrency-virtual-thread-mounting.svg](images/concurrency-virtual-thread-mounting.svg)

1. **Running.** The JVM scheduler mounts order A on carrier 1, which runs its Java code.
2. **Blocking.** Order A calls the stock service. Instead of holding carrier 1, it saves its stack to the heap and unmounts.
3. **Reused.** Carrier 1 runs order B in the meantime.
4. **Resumed.** The answer arrives. Order A is mounted again, possibly on carrier 2, and continues with the same stack and variables.

`Thread.currentThread()` returns the virtual thread, never the carrier. A waiting virtual thread costs only some heap memory, so millions fit.

## 3. Creating virtual threads

This program handles 10,000 orders, each waiting 200 ms. On a 4-core laptop it finished in about 0.3 s. A fixed pool of 200 platform threads took 10 s for the same work.

```java
import java.time.Duration;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class OrderDemo {
    public static void main(String[] args) {
        long start = System.nanoTime();
        try (ExecutorService executor =
                 Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 10_000; i++) {
                int order = i;
                executor.submit(() -> handle(order));
            }
        } // close() waits until all 10,000 tasks finish
        long ms = (System.nanoTime() - start) / 1_000_000;
        System.out.println("10,000 orders in " + ms + " ms");
    }

    static String handle(int order) throws InterruptedException {
        Thread.sleep(Duration.ofMillis(200)); // the stock-service wait
        return "order " + order + " done";
    }
}
```

The executor creates a **new** virtual thread for every task. Other ways to start one:

* `Thread.startVirtualThread(task)` for a single thread.
* `Thread.ofVirtual().name("order-", 0).start(task)` for named threads.
* In Spring Boot 3.2 and later, `spring.threads.virtual.enabled=true` runs web requests on virtual threads.

## 4. Do not pool virtual threads

A pool exists to reuse something scarce. Virtual threads are not scarce, so each task gets its own. What **is** scarce is the stock service: say it handles at most 20 calls at once. Limit that resource, not the threads.

![concurrency-virtual-thread-resource-limit.svg](images/concurrency-virtual-thread-resource-limit.svg)

The diagram uses three permits to stay small. Every task has its own virtual thread, and the `Semaphore` lets only three into the service at a time. The red box shows the mistake: a fixed pool of three would also slow down work that never touches the service.

```java
import java.util.concurrent.Semaphore;

class StockClient {
    private final Semaphore permits = new Semaphore(20);

    int reserve(int order) throws InterruptedException {
        permits.acquire();          // the 21st caller waits here
        try {
            return callStockService(order);
        } finally {
            permits.release();
        }
    }

    private int callStockService(int order) {
        return 1; // stands in for the HTTP call
    }
}
```

A virtual thread waiting in `acquire()` unmounts, so 1,000 waiting orders still cost no carriers.

## 5. Pinning since JDK 24

A virtual thread is **pinned** when it blocks but cannot unmount, so its carrier blocks too. With few carriers, a handful of pinned orders can stall the service. Pinning hurts speed, never correctness.

In JDK 21 to 23, blocking inside a `synchronized` block pinned the thread, so advice was to switch to `ReentrantLock`. **JDK 24 removed that limit with JEP 491**, so it applies to JDK 25 LTS but not JDK 21 LTS.

![concurrency-virtual-thread-pinning-jdk24.svg](images/concurrency-virtual-thread-pinning-jdk24.svg)

* **Green box:** the virtual thread holds a monitor, blocks on `socket.read()`, and unmounts. The carrier runs other work.
* **Red box:** a native method or foreign function is on the stack. The thread cannot unmount, so both wait.

To find pinning that matters, run with JDK Flight Recorder. Its `jdk.VirtualThreadPinned` event is on by default and reports pins longer than 20 ms, with the reason.

## 6. Where virtual threads help

Virtual threads help when **many tasks mostly wait**: HTTP calls, JDBC queries, message queues, like our order service.

They do **not** help:

* **CPU-heavy work.** Image resizing or number crunching needs cores, not more threads. Use a pool sized to the core count or a parallel stream.
* **A handful of tasks.** If 50 platform threads were never the bottleneck, nothing changes.

Habits that still apply:

* **Data races remain.** Shared state still needs locks, atomics, or immutability.
* **`ThreadLocal` caches multiply.** A per-thread cache was shared by 200 pool threads; now each of 1,000 orders builds its own. Keep `ThreadLocal` for per-request context, or use `ScopedValue` (final in JDK 25).
* **Virtual threads are daemon threads.** They do not keep the JVM alive, so wait for them with `join()`, a `Future`, or the executor's `close()`.

## Check your understanding

1. What is the difference between a virtual thread and its carrier?

   <details>
   <summary>Answer</summary>

   The virtual thread is the task: its stack, variables, and `Thread` identity. The carrier is a platform thread it borrows only while running, and it can be a different carrier after each wait.

   </details>

2. A service with 200 platform threads gets 3,000 requests/s, each waiting 100 ms. Can it keep up?

   <details>
   <summary>Answer</summary>

   It needs 3,000 × 0.1 = 300 threads in flight but has 200, so it peaks at 2,000 requests/s and the queue grows, even though the CPU is mostly idle.

   </details>

3. Order A waits 200 ms for the stock service. What happens to its carrier during that time?

   <details>
   <summary>Answer</summary>

   Order A unmounts, and the carrier runs other virtual threads. When the answer arrives, A is mounted again, maybe on another carrier.

   </details>

4. Why did 10,000 sleeping tasks finish in about 0.3 s with virtual threads but take 10 s with 200 platform threads?

   <details>
   <summary>Answer</summary>

   Each task got its own virtual thread, so all 10,000 waits overlapped. The pool ran only 200 at a time: 50 rounds of 200 ms.

   </details>

5. The stock service allows 20 concurrent calls. Why use a `Semaphore(20)` instead of a pool of 20 virtual threads?

   <details>
   <summary>Answer</summary>

   The pool would limit every task, including work that never calls the stock service. The semaphore limits only the scarce call, and waiting for a permit costs no carrier.

   </details>

6. On JDK 25 a team replaces every `synchronized` with `ReentrantLock` "to avoid pinning". Is that needed?

   <details>
   <summary>Answer</summary>

   No. Since JDK 24 (JEP 491) blocking inside `synchronized` unmounts normally. Check `jdk.VirtualThreadPinned` events first; native or foreign calls are the main remaining cause.

   </details>

7. A batch job resizes 10,000 images on an 8-core machine. Will virtual threads make it faster?

   <details>
   <summary>Answer</summary>

   No. The work is CPU-bound; 8 cores compute the same however many threads exist. Use about 8 platform threads or a parallel stream.

   </details>

# Sources

- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- [Oracle Java SE 27 Guide: Virtual Threads](https://docs.oracle.com/en/java/javase/27/core/virtual-threads.html)
- [JEP 506: Scoped Values](https://openjdk.org/jeps/506)
- [Java SE 27 API: `Executors.newVirtualThreadPerTaskExecutor()`](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/Executors.html#newVirtualThreadPerTaskExecutor())
- [Spring Boot reference: Virtual threads](https://docs.spring.io/spring-boot/reference/features/spring-application.html#features.spring-application.virtual-threads)

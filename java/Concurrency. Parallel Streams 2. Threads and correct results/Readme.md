# Concurrency. Parallel Streams 2. Threads and correct results

<sub>[Back to Java](../Readme.md#content)</sub>

**The Stream API, including parallel streams, was introduced in Java 8 under JSR 335.**

**The chunks of a parallel stream run on `ForkJoinPool.commonPool()`, a small thread pool shared by the whole JVM, and the result is correct only if the partial results can be merged in any grouping.** This part covers who runs the chunks, why sharing that pool is a production risk, and the rules that keep the parallel answer equal to the sequential one.

[Part 1](../Concurrency.%20Parallel%20Streams%201.%20Splitting%20the%20work/Readme.md) showed how the source is cut into chunks, and that each chunk runs the whole pipeline as a plain loop. In the receipts picture from part 1, this part is about the friends: how many there are, how they share out the stacks, and how their subtotals are added. [Part 3](../Concurrency.%20Parallel%20Streams%203.%20Order%20and%20speed/Readme.md) covers ordering and speed.

**Four questions about threads and results:**

1. [Who runs the chunks](#1-who-runs-the-chunks)
2. [The shared pool is a production risk](#2-the-shared-pool-is-a-production-risk)
3. [Combining partial results](#3-combining-partial-results)
4. [Collecting without locks](#4-collecting-without-locks)

## 1. Who runs the chunks

The Stream API never asks you for an executor. Behind the scenes, a terminal operation called from an ordinary thread runs its tasks on **`ForkJoinPool.commonPool()`**. By default that pool has **one thread fewer than the number of cores**, so a 12-core machine gets 11 worker threads. The `java.util.concurrent.ForkJoinPool.common.parallelism` system property changes that number.

Why one fewer? Because **the calling thread works too**. It does not just wait for the answer: it runs the first task itself and then helps with the rest. So 11 workers plus the caller keep 12 cores busy. You can see it by recording thread names:

```java
Set<String> threads = ConcurrentHashMap.newKeySet();
data.parallelStream().forEach(v -> threads.add(Thread.currentThread().getName()));
```

```text
[ForkJoinPool.commonPool-worker-1, ..., ForkJoinPool.commonPool-worker-11, main]
```

How many workers show up varies from run to run, but `main` is there every time.

**How do 64 chunks get shared out among 12 threads?** By **work stealing**. Each thread keeps its own queue of tasks. When a task splits, the thread puts one half in its queue and keeps working on the other half itself. A thread that runs out of work takes a task from the far end of another thread's queue, where the oldest and biggest pieces sit.

![concurrency-parallel-stream-work-stealing.svg](images/concurrency-parallel-stream-work-stealing.svg)

Read the diagram in three parts. On the left is one task tree: the calling thread keeps one half of each split and a worker steals the other half. On the right, each thread owns a queue, and worker 2, which ran out of work, steals from the far end of worker 1's queue. The three boxes at the bottom are the facts to remember: the caller helps, there are many more tasks than threads, and the common pool is the default.

**Why steal instead of handing out work centrally?** Each thread mostly works from its own queue, so threads rarely compete for the same lock. They only touch another thread's queue when they would otherwise sit idle, and one steal of a big task moves a lot of work at once.

## 2. The shared pool is a production risk

There is one common pool per JVM, and every parallel stream started from an ordinary thread uses it. It is not only streams: `CompletableFuture.supplyAsync(...)` and the other async methods called **without** an executor run on the same pool.

**Why this matters:** the pool has only about as many threads as cores. If tasks in it **block**, for example waiting on a database or an HTTP call, they hold those few threads while doing no work. Everything else that needs the pool waits behind them.

A typical incident looks like this. A Spring service handles each request with:

```java
List<Price> prices = productIds.parallelStream()
        .map(priceClient::fetch)      // blocking HTTP call
        .toList();
```

Under load, a handful of requests take all 11 workers, each waiting on the network. Unrelated code that uses `CompletableFuture.supplyAsync(...)` without an executor now queues behind them, and latency rises in places that look innocent.

The rule: **use parallel streams for CPU work on data already in memory.** For blocking I/O, use an executor you own, with a size limit and timeouts, or virtual threads.

**Can you choose a different pool?** In practice, yes. If you start the stream from inside your own `ForkJoinPool`, its tasks stay in that pool:

```java
ForkJoinPool pool = new ForkJoinPool(4);
long total = pool.submit(() -> orders.parallelStream()
        .mapToLong(Order::amountInCents)
        .sum()).get();
```

This works because fork/join keeps subtasks in the pool of the thread that creates them. It is an implementation behaviour, not part of the `Stream` contract, so treat it as a workaround rather than a design.

## 3. Combining partial results

Chunk boundaries are decided at run time, so **the answer must not depend on where they fall**. In the receipts picture, four subtotals added in pairs give the same total as one person adding every receipt, because addition does not care how numbers are grouped.

A reduction such as `reduce(identity, op)` relies on two rules:

- **Associative operation:** `(a op b) op c` equals `a op (b op c)`, so any grouping of chunks gives the same result.
- **Neutral identity:** `identity op x` equals `x`. Every chunk starts from the identity, so it must add nothing.

![concurrency-parallel-stream-reduction-contracts.svg](images/concurrency-parallel-stream-reduction-contracts.svg)

The top half of the diagram shows both rules. On the left, the partial sums `10`, `15`, `20` and `5` grouped two different ways both give `50`. On the right, a wrong starting value gives a different answer in each mode. The bottom row shows the three ways a terminal operation turns partial results into one: `reduce()`, an ordinary `collect()`, and a concurrent collector (covered in the next section).

Break a rule and the two modes disagree, with no exception. For the numbers 1 to 8:

| Reduction | Sequential | Parallel | Why |
|---|---|---|---|
| `reduce(0, Integer::sum)` | `36` | `36` | Correct: `+` is associative and `0` adds nothing |
| `reduce(5, Integer::sum)` | `41` | `76` | `5` is not neutral. Each of the 8 chunks starts from 5: `36 + 8 × 5` |
| `reduce(0, (a, b) -> a - b)` | `-36` | `0` | Subtraction is not associative |

A test on a small list can pass by accident, because a tiny source may not be split at all.

**Watch out for `double`.** Floating-point addition rounds after each step, so grouping changes the last digits. Summing `1/1 + 1/2 + … + 1/100000` with `reduce(0.0, Double::sum)` printed `…863335` sequentially and `…863427` in parallel. Neither is wrong, but never compare such results with `==`.

## 4. Collecting without locks

`Collectors.toList()` fills an `ArrayList`, which is not thread-safe. Yet it is safe in a parallel stream, because **each chunk gets its own list**. Threads fill their own lists, and the lists are joined only after each chunk is finished. No two threads ever touch the same list.

The opposite is the classic bug: sharing one list yourself.

```java
List<Integer> output = new ArrayList<>();
IntStream.range(0, 100_000).boxed().parallel().forEach(output::add); // data race
```

```text
run 1: size = 16406      (expected 100000)
run 2: size = 12748
run 3: threw ArrayIndexOutOfBoundsException
```

Elements are silently lost, and sometimes the list breaks with an exception. The fix is to let the collector own the partial results:

```java
List<Integer> output = IntStream.range(0, 100_000).boxed().parallel()
        .collect(Collectors.toList()); // correct, every run
```

The general rule for lambdas in a stream: **do not change shared state, and do not change the source while the stream runs.** Let a reduction or a collector build the result.

Joining per-chunk containers costs copying. **Concurrent collectors** such as `Collectors.groupingByConcurrent` skip that step: all chunks write into one shared `ConcurrentHashMap`, so there is nothing to join. The library takes that path only when the stream is parallel, the collector is marked `CONCURRENT`, and either the stream is unordered or the collector does not care about order. [Part 3](../Concurrency.%20Parallel%20Streams%203.%20Order%20and%20speed/Readme.md) measures the difference.

## Check your understanding

1. On a 12-core machine, how many threads can run a parallel stream by default, and which one is easy to forget?

   <details>
   <summary>Answer</summary>

   Up to 12: the common pool's 11 workers, one fewer than the cores, plus the calling thread, which runs the first task and then helps.

   </details>

2. A worker thread has finished all its own tasks. What does it do next?

   <details>
   <summary>Answer</summary>

   It steals a task from the far end of another thread's queue, where the oldest and biggest pieces of work sit.

   </details>

3. A Spring service calls a slow REST endpoint inside `parallelStream().map(...)` on every request. Why can unrelated `CompletableFuture.supplyAsync(...)` calls become slow?

   <details>
   <summary>Answer</summary>

   Both use the JVM-wide common pool by default. Blocked stream tasks hold its few threads, so the async tasks wait behind them.

   </details>

4. Is running a stream inside `customPool.submit(...)` a guaranteed way to choose its pool?

   <details>
   <summary>Answer</summary>

   No. It works because of how fork/join schedules subtasks, but the `Stream` API does not promise it.

   </details>

5. `reduce(5, Integer::sum)` over 1 to 8 gives `41` sequentially and `76` in parallel. What went wrong?

   <details>
   <summary>Answer</summary>

   `5` is not the identity of `+`. Every chunk starts from it, so it is added once per chunk. Only `0` adds nothing.

   </details>

6. Why is `Collectors.toList()` safe in a parallel stream, while `forEach(list::add)` on a shared `ArrayList` is not?

   <details>
   <summary>Answer</summary>

   The collector gives each chunk its own list and joins them afterwards. `forEach(list::add)` makes many threads write to one unsynchronised list, which loses elements or throws.

   </details>

7. What does `groupingByConcurrent` save compared with `groupingBy`?

   <details>
   <summary>Answer</summary>

   The join step. All chunks write into one shared `ConcurrentHashMap`, instead of building one map per chunk and merging them.

   </details>

# Sources

- [Java SE 26 `java.util.stream` package specification](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/package-summary.html)

  Defines non-interference, stateless behaviour, side effects, and reduction.

- [Java SE 26 `Stream` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html)

  Specifies the identity and associativity requirements of `reduce`.

- [Java SE 26 `Collector` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.html)

  Defines per-chunk containers and the `CONCURRENT` and `UNORDERED` characteristics.

- [Java SE 26 `ForkJoinPool` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ForkJoinPool.html)

  Documents work stealing, the common pool and its parallelism property, and the limits around blocking.

- [Java SE 26 `CompletableFuture` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/CompletableFuture.html)

  States that async methods without an explicit `Executor` run on `ForkJoinPool.commonPool()`.

- [OpenJDK `ForkJoinTask` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ForkJoinTask.java)

  Shows that `fork()` keeps a subtask in the current pool when called from a pool thread, and that `invoke()` runs the task on the calling thread.

- [OpenJDK `ForkJoinPool` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ForkJoinPool.java)

  Describes own-queue LIFO and steal-side FIFO scheduling, and the `availableProcessors() - 1` default.

- [JSR 335 final specification page](https://www.jcp.org/en/jsr/detail?id=335)

  Records the Java 8 work that introduced lambdas and the Stream API.

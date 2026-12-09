# Concurrency. Parallel Streams 3. Order and speed

<sub>[Back to Java](../Readme.md#content)</sub>

**The Stream API, including parallel streams, was introduced in Java 8 under JSR 335.**

**A parallel stream is faster only when there is enough work to share, the source splits well, the partial results merge cheaply, and you do not force the chunks to wait for each other to keep order.** This part covers ordering first, because it is the hidden cost, and then the checks to make before calling `parallel()`.

[Part 1](../Concurrency.%20Parallel%20Streams%201.%20Splitting%20the%20work/Readme.md) showed how the source is cut into chunks. [Part 2](../Concurrency.%20Parallel%20Streams%202.%20Threads%20and%20correct%20results/Readme.md) showed which threads run them and how results are merged. All timings here were measured on one 12-core machine with JDK 25. They show the mechanism, not numbers your machine will reproduce.

**Four questions about order and speed:**

1. [Order is a contract, not a schedule](#1-order-is-a-contract-not-a-schedule)
2. [Dropping order you do not need](#2-dropping-order-you-do-not-need)
3. [When parallel pays](#3-when-parallel-pays)
4. [A checklist before calling parallel()](#4-a-checklist-before-calling-parallel)

## 1. Order is a contract, not a schedule

A `List` has an **encounter order**: the order its elements appear in. In a parallel stream, chunks finish in whatever order the threads happen to get to them. So the question is not "what order do things run in?" but "which operations promise to respect the list's order anyway?"

**Why this matters:** keeping order makes chunks wait for the chunks before them. That waiting is a cost you pay only if you ask for it.

![concurrency-parallel-stream-ordering.svg](images/concurrency-parallel-stream-ordering.svg)

The diagram runs four terminal operations over the list 1 to 12 in parallel. The two panels labelled **ORDER PRESERVED** pay for coordination; the two labelled **ORDER NOT PRESERVED** do not:

| Call | Result | What it costs |
|---|---|---|
| `forEach(print)` | `8 9 7 11 4 12 10 2 5 6 3 1` | Nothing. Order is not promised, so it changes every run |
| `forEachOrdered(print)` | `1 2 3 … 12` | `filter` and `map` still run in parallel; only the printing waits for earlier chunks |
| `filter(x % 3 == 0).findFirst()` | `3`, every run | Must return the first match in list order |
| `filter(x % 3 == 0).findAny()` | `9` here; `3`, `6`, `9` or `12` on other runs | Nothing. Any match is a correct answer |

`forEachOrdered` does **not** switch parallelism off. The expensive stages still run on many threads; only the final action is replayed in order.

The bottom panel of the diagram is a separate surprise: `list.stream().peek(print).count()` printed nothing. The list already knows its size, so `count()` returned it without reading any element. Never put real logic in `peek()`.

## 2. Dropping order you do not need

If you do not care about order, call `.unordered()` or pick an operation that does not promise it, such as `findAny()`. That lets the library choose a cheaper strategy.

`distinct()` shows the effect clearly. One million values with 50 000 different keys:

```text
distinct().count()
  sequential            11 967 us
  parallel, ordered     14 483 us   // slower than sequential
  parallel, unordered    3 818 us   // 3.1x faster than sequential
```

Ordered `distinct()` must keep the first copy of each value in list order, so each chunk builds its own ordered set and the sets are merged in order. Unordered `distinct()` lets every chunk write into one shared `ConcurrentHashMap`. Same operation, different promise, nearly four times faster.

The same idea applies to grouping. `groupingBy` builds one map per chunk and merges them; `groupingByConcurrent` writes into one shared map and skips the merge. The concurrent one does **not** keep list order inside each group, so swap it in only when you do not need that order.

## 3. When parallel pays

Parallel work has a fixed cost: splitting, scheduling tasks, and merging results. It pays only when the real work is big enough to cover that cost.

A useful estimate is **total work ≈ N × Q**: the number of elements times the cost per element. Doug Lea's guidance for parallel streams says to expect a benefit only when `N × Q` is **at least 10 000**. For a trivial `Q`, like adding a number, that means about 10 000 elements. For an expensive `Q`, like parsing a document, a few hundred elements can be enough.

Summing an `ArrayList<Integer>` is about the cheapest work there is:

| Elements | Sequential | Parallel | Result |
|---|---|---|---|
| 100 | 0.8 µs | 2.5 µs | 3.3× **slower** |
| 1 000 | 2.9 µs | 3.5 µs | 1.2× **slower** |
| 10 000 | 29 µs | 9.0 µs | 3.2× faster |
| 1 000 000 | 2 940 µs | 434 µs | 6.8× faster |

Even on 12 cores the best result was about 7×, not 12×. Three more things decide how much of the speedup you keep:

- **The source.** On one million elements, `ArrayList` gave 7.0× but `LinkedList` only 1.4×, because a `LinkedList` spends the win copying itself into batches ([part 1](../Concurrency.%20Parallel%20Streams%201.%20Splitting%20the%20work/Readme.md)).
- **The merge.** Grouping one million values into 100 000 keys: `groupingBy` was 1.2× faster in parallel, `groupingByConcurrent` 3.2×. Merging 64 big maps ate most of the win.
- **Order plus stopping early.** Finding the first 1000 primes with `filter(isPrime).limit(1000)` took 288 µs sequentially and **2 566 µs in parallel, 9× slower**. The sequential stream stops near the start. The parallel one splits the whole range, tests numbers far past the answer, and buffers results so it can return the correct first 1000.

That last case is where `parallel()` most often backfires.

## 4. A checklist before calling parallel()

The diagram turns everything in this series into three gates, checked in order.

![concurrency-parallel-stream-decision-checklist.svg](images/concurrency-parallel-stream-decision-checklist.svg)

1. **Correctness.** Are the lambdas free of shared mutable state, and does every reduction have an associative operation and a neutral identity ([part 2](../Concurrency.%20Parallel%20Streams%202.%20Threads%20and%20correct%20results/Readme.md))? If not, stop: the result can be wrong even if a test passes.
2. **Semantics.** Do you really need encounter order? If not, say so with `unordered()`, `findAny()` or `forEach()`.
3. **Performance.** Is the source an array, `ArrayList` or range? Is `N × Q` large? Is the work CPU-bound rather than waiting on I/O? Is the common pool free? If the answer is "maybe", measure both versions on realistic data, with warm-up.

The running example from part 1 passes all three gates when the list is large:

```java
long total = orders.parallelStream()
        .filter(Order::isCompleted)          // stateless
        .mapToLong(Order::amountInCents)     // stateless, CPU only
        .sum();                              // associative, cheap merge
```

## Check your understanding

1. A parallel stream prints `8 9 7 11 4 …` with `forEach`. Is that a bug?

   <details>
   <summary>Answer</summary>

   No. `forEach` does not promise encounter order in a parallel stream. Use `forEachOrdered` if the order matters.

   </details>

2. Does `forEachOrdered` make the whole stream sequential?

   <details>
   <summary>Answer</summary>

   No. Earlier stages still run in parallel; only the final action waits for earlier chunks so it runs in list order.

   </details>

3. When should you prefer `findAny()` over `findFirst()` in a parallel stream?

   <details>
   <summary>Answer</summary>

   When any match will do. `findAny()` takes the first match any thread finds, while `findFirst()` must make sure no earlier element also matched.

   </details>

4. Why did parallel `distinct()` become almost four times faster after adding `.unordered()`?

   <details>
   <summary>Answer</summary>

   Without order to keep, every chunk can write into one shared `ConcurrentHashMap` instead of building ordered sets and merging them in order.

   </details>

5. You sum 500 integers with a parallel stream. Will it be faster than a sequential one?

   <details>
   <summary>Answer</summary>

   Probably not. `N × Q` is far below 10 000, so splitting and scheduling cost more than the work saved. At 100 and 1 000 elements the parallel sum was slower.

   </details>

6. Why was `filter(isPrime).limit(1000)` nine times slower in parallel?

   <details>
   <summary>Answer</summary>

   The sequential stream stops as soon as it has 1000 matches. The parallel one splits the whole range, does work far past the answer, and buffers results to return them in order.

   </details>

7. Name the three gates to pass before calling `parallel()`, in order.

   <details>
   <summary>Answer</summary>

   Correctness (no shared state, valid reductions), semantics (do you need order?), and performance (good source, enough CPU work, free pool, measured).

   </details>

# Sources

- [Java SE 26 `java.util.stream` package specification](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/package-summary.html)

  Defines encounter order and when relaxing it with `unordered()` helps parallel performance.

- [Java SE 26 `Stream` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html)

  Specifies `forEach`, `forEachOrdered`, `findFirst`, `findAny`, and the `count()` note that a pipeline may not be traversed.

- [Java SE 26 `Collectors` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html)

  Documents `groupingBy` and the concurrent `groupingByConcurrent`.

- [Doug Lea: When to use parallel streams](https://gee.cs.oswego.edu/dl/html/StreamParallelGuidance.html)

  Guidance written with Brian Goetz, Paul Sandoz and others: the `N × Q` model and the 10 000 rule of thumb.

- [OpenJDK `DistinctOps` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/DistinctOps.java)

  Shows the ordered `LinkedHashSet` merge and the unordered `ConcurrentHashMap` path.

- [OpenJDK `SliceOps` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/SliceOps.java)

  Shows the buffering task used for an ordered `limit()` whose size is no longer known.

- [OpenJDK `ForEachOps` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/ForEachOps.java)

  Shows how `forEachOrdered` replays actions in encounter order.

- [JSR 335 final specification page](https://www.jcp.org/en/jsr/detail?id=335)

  Records the Java 8 work that introduced lambdas and the Stream API.

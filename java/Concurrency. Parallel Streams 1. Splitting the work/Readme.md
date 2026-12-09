# Concurrency. Parallel Streams 1. Splitting the work

<sub>[Back to Java](../Readme.md#content)</sub>

**The Stream API, including parallel streams, was introduced in Java 8 under JSR 335.**

**A parallel stream cuts its source into chunks, runs the same pipeline over each chunk at the same time, and merges the partial results.** This part covers the first half of that sentence: when the work starts, how the source is cut, and what runs inside one chunk.

Picture four friends adding up a shoebox of receipts. Nobody hands out receipts one at a time. The pile is split into stacks, each friend totals their own stack, and the subtotals are added at the end: **split**, **work on your own stack**, **combine**.

This series follows one running example, the total of all completed orders in cents:

```java
long total = orders.parallelStream()   // the only change from orders.stream()
        .filter(Order::isCompleted)
        .mapToLong(Order::amountInCents)
        .sum();
```

The diagram follows it from start to finish. Read the top row first: you write a recipe, and `sum()` starts it. Then read the bottom row left to right: the source is cut into chunks **A** to **D**, each chunk runs `filter → map → local sum` on its own, and the local sums `10`, `15`, `20` and `5` are combined into `50`.

![concurrency-parallel-stream-execution-pipeline.svg](images/concurrency-parallel-stream-execution-pipeline.svg)

**Parallel streams in three parts:** this is part 1. [Part 2](../Concurrency.%20Parallel%20Streams%202.%20Threads%20and%20correct%20results/Readme.md) covers which threads run the chunks and why the answer stays correct. [Part 3](../Concurrency.%20Parallel%20Streams%203.%20Order%20and%20speed/Readme.md) covers ordering and when parallel is actually faster.

**Four steps, from the first call to one chunk's work:**

1. [Nothing runs until the last call](#1-nothing-runs-until-the-last-call)
2. [Cutting the source into chunks](#2-cutting-the-source-into-chunks)
3. [Some sources cut well, some badly](#3-some-sources-cut-well-some-badly)
4. [Inside one chunk: a plain loop](#4-inside-one-chunk-a-plain-loop)

## 1. Nothing runs until the last call

`filter()` and `map()` do not touch any data. They only **record** what to do, like writing down a recipe. The last call in the chain, the **terminal operation** such as `sum()`, `collect()` or `forEach()`, starts all the work and decides what the result is.

**Why this matters:** the library sees the whole pipeline before it starts. That is what lets it decide to split the source, and it explains two surprises.

**A pipeline can be used once.** It is a one-shot recipe, not a collection:

```java
Stream<Order> completed = orders.stream().filter(Order::isCompleted);
completed.count();
completed.count();   // IllegalStateException: stream has already been operated upon or closed
```

**`parallel()` switches the whole pipeline, not one step.** The mode is read only when the terminal operation starts, so the last `parallel()` or `sequential()` call wins for every stage, even the stages written before it:

```java
numbers.stream()
       .map(this::expensive)   // written before parallel(), still runs in parallel
       .parallel()
       .forEach(System.out::println);
```

You cannot make "just the expensive `map()`" parallel. The whole pipeline is either sequential or parallel.

## 2. Cutting the source into chunks

When the terminal operation starts, a **`Spliterator`** cuts the source. The name means "splittable iterator": it can walk the elements like an `Iterator`, and it can also hand away part of them with `trySplit()`. Each call halves what is left, if the source allows it.

**How many chunks?** The library aims for about **four chunks per worker thread** and keeps splitting until each chunk is small enough:

```text
target number of chunks = 4 x number of worker threads
target chunk size       = number of elements / target number of chunks
keep calling trySplit() while a chunk is bigger than the target size
```

![concurrency-parallel-stream-leaf-sizing.svg](images/concurrency-parallel-stream-leaf-sizing.svg)

Read the diagram's three panels left to right, with real numbers for 100 000 elements on a 12-core machine:

1. **Who can run work.** The shared thread pool gets 11 worker threads by default, one fewer than the cores, and the calling thread helps too. [Part 2](../Concurrency.%20Parallel%20Streams%202.%20Threads%20and%20correct%20results/Readme.md) explains both.
2. **Target chunk size.** Four chunks per worker gives 44, so a chunk should hold at most 100 000 / 44 = 2272 elements.
3. **Split while too big.** An `ArrayList` halves cleanly: 50 000, 25 000 … 3125, 1562. After six halvings every chunk is small enough, so there are 2^6 = **64 chunks** of about 1562 elements.

Each chunk becomes one **leaf task**, the unit of work a thread picks up. 64 tasks share 12 threads, so one thread processes many chunks.

**Why more chunks than threads?** With exactly one chunk per thread, a thread that finishes early would have nothing to do, while a thread with a slow chunk holds up the whole answer. Spare chunks let fast threads take over work from slow ones.

The four-per-worker rule is how OpenJDK works today, not a promise in the API. Use it to understand the behaviour, not to write tests against.

## 3. Some sources cut well, some badly

A source is good for parallel work when `trySplit()` is **cheap** and gives **two halves of similar size**.

The diagram compares two sources of 16 elements. In the top panel each split halves the remaining work, so four workers end up with four elements each. In the bottom panel each split peels off one element and leaves a big remainder, so the small chunks finish at once while one thread is still stuck with the rest.

![concurrency-parallel-stream-splitting-quality.svg](images/concurrency-parallel-stream-splitting-quality.svg)

You can watch real sources split by calling `trySplit()` yourself on 10 000 elements:

| Source | First four splits hand away | Why |
|---|---|---|
| `ArrayList` | 5000, 2500, 1250, 625 | Splitting is index arithmetic: free, and both halves are equal |
| `LinkedList` | 1024, 2048, 3072, 3856 | It cannot jump to the middle, so it walks the list and copies elements into growing batches |

Arrays, `ArrayList` and `IntStream.range` split well. `LinkedList`, sources built from an `Iterator`, and `Stream.iterate` split badly: they hand out uneven batches and pay to copy them. They still run in parallel, but you keep only a small part of the possible speedup ([part 3](../Concurrency.%20Parallel%20Streams%203.%20Order%20and%20speed/Readme.md) measures it).

## 4. Inside one chunk: a plain loop

Once a thread has a chunk, it runs **every stage of the pipeline over that chunk**, using the same code a sequential stream uses. Each stage becomes a small object called a **sink**, and each sink passes elements to the next one.

![concurrency-parallel-stream-sink-chain.svg](images/concurrency-parallel-stream-sink-chain.svg)

The middle row of the diagram is what matters: one element at a time travels the whole chain. (The dashed arrow above it only shows that the chain is built from the end backwards, so each sink knows the next one.) The chunk pushes an order into the `filter` sink, which passes it to the `map` sink, which adds it to the running total, before the next order is read. The bottom-right panel shows a completed order going all the way and a cancelled one stopping at `filter`. There is no list in between the stages. This is called **operation fusion**.

So for the running example, one chunk does exactly what this loop does:

```java
long localSum = 0;
for (Order order : chunk) {
    if (order.isCompleted()) {
        localSum += order.amountInCents();
    }
}
```

You can see fusion with `peek()`, which prints what passes through:

```java
List.of("ann", "bob", "cy").stream()
    .peek(n -> System.out.println("filter sees " + n))
    .filter(n -> n.length() == 3)
    .peek(n -> System.out.println("   map sees " + n))
    .map(String::toUpperCase)
    .forEach(n -> System.out.println("      got " + n));
```

```text
filter sees ann
   map sees ann
      got ANN
filter sees bob
   map sees bob
      got BOB
filter sees cy
```

The lines interleave: each element goes all the way through before the next one starts, and `cy` is dropped by `filter`, so `map` never sees it.

**The exception: operations that need everything first.** `sorted()` cannot emit its first element until it has seen every element. Such a **stateful** operation splits the pipeline into two parts: first all elements are collected and sorted, then the rest of the pipeline runs. `distinct()` and `limit()` can behave similarly. They still work in parallel, but they cost an extra pass and extra memory.

## Check your understanding

1. You chain `filter()` and `map()` on a parallel stream but never call a terminal operation. How many elements are processed?

   <details>
   <summary>Answer</summary>

   None. Intermediate operations only record a recipe; the terminal operation starts the work.

   </details>

2. You write `list.stream().map(this::expensive).parallel().forEach(...)`. Does `map()` run in parallel?

   <details>
   <summary>Answer</summary>

   Yes. The mode is read when the terminal operation starts, and the last `parallel()` or `sequential()` call applies to the whole pipeline.

   </details>

3. On a 12-core machine, how many chunks does a parallel stream make from an `ArrayList` of 100 000 elements, and why not just 11?

   <details>
   <summary>Answer</summary>

   64. The library aims for about four chunks per worker so that threads which finish early can take spare chunks instead of waiting for a slow one.

   </details>

4. Why is `LinkedList` a weak parallel source, while `ArrayList` is a good one?

   <details>
   <summary>Answer</summary>

   `ArrayList` splits by index arithmetic into equal halves for free. `LinkedList` cannot jump to its middle, so it walks the list and copies elements into uneven batches.

   </details>

5. In one chunk, does `filter` run over all elements before `map` starts?

   <details>
   <summary>Answer</summary>

   No. Each element passes through `filter` and then `map` before the next element is read, like one `for` loop with an `if` inside.

   </details>

6. Why does `sorted()` break that one-pass picture?

   <details>
   <summary>Answer</summary>

   It must see every element before it can emit the first one, so the stream is collected and sorted before the later stages run.

   </details>

# Sources

- [Java SE 26 `java.util.stream` package specification](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/package-summary.html)

  Defines laziness, single use, parallel mode, and stateless versus stateful operations.

- [Java SE 26 `Spliterator` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html)

  Defines `trySplit()`, size estimates and characteristics, and explains why balanced splitting matters.

- [OpenJDK `AbstractTask` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/AbstractTask.java)

  Shows the four-leaves-per-worker target and the splitting loop.

- [OpenJDK `Sink` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/Sink.java)

  Documents the chain of sinks that each pass elements downstream.

- [OpenJDK `Spliterators` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/Spliterators.java)

  Shows the growing batch splits used by iterator-backed sources and `Stream.iterate`.

- [JSR 335 final specification page](https://www.jcp.org/en/jsr/detail?id=335)

  Records the Java 8 work that introduced lambdas and the Stream API.

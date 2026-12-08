# Concurrency. Parallel Stream Internals

<sub>[Back to Java](../Readme.md#content)</sub>

**The Stream API, including parallel streams, was introduced in Java 8 under JSR 335.**

In one sentence: **a parallel stream cuts the source into chunks, runs the same pipeline over each chunk on a shared pool of threads, and merges the partial results.**

Picture four friends adding up a shoebox of receipts. Nobody hands out receipts one at a time. Instead the pile is split into four stacks, each friend totals their own stack, and the four subtotals are added at the end. A parallel stream works the same way, and almost every rule in this article comes from one of those three moves: **split**, **work on your own stack**, **combine**.

Why does Java bother? A modern server has many cores, but an ordinary loop uses one of them. Before Java 8, spreading a loop across cores meant writing thread pools, task splitting and result merging yourself. A parallel stream lets you keep the same pipeline you would write anyway and ask the library to do that work:

```java
long total = orders.parallelStream()          // was: orders.stream()
        .filter(Order::isCompleted)
        .mapToLong(Order::amountInCents)
        .sum();
```

This **running example** — the total of all completed orders, in cents — appears throughout the article. The diagram follows it from start to finish. Read the top row first: you write a recipe, and `sum()` starts it. Then read the bottom row left to right: the source is cut into chunks **A** to **D**, each chunk runs `filter → map → local sum` on its own, and the four local sums `10`, `15`, `20` and `5` are combined in pairs into `50`.

![concurrency-parallel-stream-execution-pipeline.svg](images/concurrency-parallel-stream-execution-pipeline.svg)

Three things follow from the picture, and they are what interviews probe:

1. Nothing runs while you chain `filter()` and `map()`. The **last** call — `sum()`, `collect()`, `forEach()` — starts everything.
2. Elements do **not** get one thread each. Chunks get tasks, and a small pool of threads runs those tasks.
3. `parallel()` is **not** a promise of speed. Cutting, scheduling and merging all cost something.

The numbers in this article were measured on one 12-core machine. The **counts** — 11 workers, 64 leaf tasks, `41` versus `76` — are deterministic and come out the same on JDK 25 and JDK 26. The **timings** are from JDK 25 and illustrate the mechanism; they are not constants your machine will reproduce.

[**Prerequisites:** Vocabulary](#prerequisites-vocabulary)

**Eight sections, following the work from the first call to the final answer:**

1. [The pipeline is a lazy recipe](#1-the-pipeline-is-a-lazy-recipe)
2. [Splitting the source into chunks](#2-splitting-the-source-into-chunks)
3. [What runs inside one chunk](#3-what-runs-inside-one-chunk)
4. [Which threads run the chunks](#4-which-threads-run-the-chunks)
5. [Merging partial results into one answer](#5-merging-partial-results-into-one-answer)
6. [Encounter order and stopping early](#6-encounter-order-and-stopping-early)
7. [When parallel is actually faster](#7-when-parallel-is-actually-faster)
8. [Putting it together](#8-putting-it-together)

[**Advanced:** API guarantee versus implementation detail](#advanced-api-guarantee-versus-implementation-detail)

## Prerequisites: Vocabulary

These six words carry the whole article. Each is explained properly in the section named on its right; the table is here so that no word surprises you before then.

| Term | Plain meaning | In the receipts picture | Explained in |
|---|---|---|---|
| **Pipeline** | The chain of calls you write. A recipe, not a running computation | The instructions "total the paid receipts" | [§1](#1-the-pipeline-is-a-lazy-recipe) |
| **Terminal operation** | The last call. It starts the work and decides what the result is | Saying "go" and naming what you want back | [§1](#1-the-pipeline-is-a-lazy-recipe) |
| **Spliterator** | A "splittable iterator": an object that walks a source and can cut it in two | The person who divides the shoebox | [§2](#2-splitting-the-source-into-chunks) |
| **Chunk / leaf task** | One slice of the source, and the unit of work that processes it | One stack of receipts | [§2](#2-splitting-the-source-into-chunks) |
| **Sink** | One pipeline stage at run time, wired to the stage after it | One step a friend does to each receipt | [§3](#3-what-runs-inside-one-chunk) |
| **Fork/join** | The scheduler that runs leaf tasks on a shared pool of threads | The friends, and how they share out stacks | [§4](#4-which-threads-run-the-chunks) |

## 1. The pipeline is a lazy recipe

**Why this comes first:** everything a parallel stream does happens at one moment — when the terminal operation is called. If you think `filter()` filters on the spot, the rest of the article will not make sense.

A stream pipeline has four parts, and each has one job:

| Part | Job |
|---|---|
| **Source** | Supplies elements: an array, an `ArrayList`, a range, a generator |
| **Pipeline** | Records the intermediate operations such as `filter()` and `map()`. It is lazy and single-use |
| **Spliterator** | Walks the source and, when it can, cuts it in two |
| **Terminal operation** | Starts the work and defines the result: a reduction, a collection, a search, or a side effect |

In the running example, before `sum()` runs no order has been read and no thread has been touched. `sum()` triggers all of it, and it is also `sum()` that decides how the partial results are merged.

Three claims sound right and are wrong:

- *"Each element gets its own thread."* No. Chunks get tasks; tasks share a small pool of threads ([§4](#4-which-threads-run-the-chunks)).
- *"`parallel()` makes it faster."* It adds splitting, scheduling and merging. Whether that pays back depends on the source, the work per element, and the machine ([§7](#7-when-parallel-is-actually-faster)).
- *"The calling thread just waits."* It runs the first task itself and then helps finish the rest ([§4](#4-which-threads-run-the-chunks)).

### Laziness has two consequences interviews like

**A pipeline is consumed once.** It is a one-shot recipe, not a reusable collection:

```java
Stream<Order> pipeline = orders.stream().filter(Order::isCompleted);
long a = pipeline.count();
long b = pipeline.count();
```

```text
java.lang.IllegalStateException: stream has already been operated upon or closed
```

**The mode belongs to the pipeline, not to the position where you set it.** Because nothing runs until the end, the library only looks at the mode once, when the terminal operation starts. So the last of `parallel()` / `sequential()` wins, and it applies to every stage — including the ones written before it. Both directions are worth seeing:

```java
Set<String> threads = ConcurrentHashMap.newKeySet();

// map() is written before sequential(), yet it runs only on the calling thread:
numbers.stream().parallel()
        .map(v -> { threads.add(Thread.currentThread().getName()); return v; })
        .sequential()
        .forEach(v -> { });
// threads = [main]

// map() is written before parallel(), yet it runs on many threads:
numbers.stream().sequential()
        .map(v -> { threads.add(Thread.currentThread().getName()); return v; })
        .parallel()
        .forEach(v -> { });
// threads = 10 distinct names on one run of 1000 elements
```

That is why `parallel()` is often called a *flag on the pipeline* rather than an operation in it. You cannot make "just the expensive `map()`" parallel; the whole pipeline is one or the other.

## 2. Splitting the source into chunks

**Why this matters:** splitting is the first cost a parallel stream pays, and the one you control most directly by choosing the source. If the source splits badly, the extra threads have nothing useful to do.

A `Spliterator` is a "splittable iterator": it walks a source **and** can hand away part of it. That second ability is the whole basis of parallel streams. In the receipts picture, it is the person who keeps halving the shoebox until the stacks are small enough to hand out.

It has four jobs:

- `trySplit()` — hand back a new spliterator covering part of the remaining elements, or `null` if it cannot or should not split;
- `estimateSize()` — say how many elements are left;
- `tryAdvance()` and `forEachRemaining()` — walk elements;
- **characteristics** — declare facts the implementation is allowed to exploit.

| Characteristic | Why parallel evaluation cares |
|---|---|
| `ORDERED` | Elements have an encounter order that some operations must preserve |
| `SIZED` | The size is exact before traversal, so the split plan can be computed up front |
| `SUBSIZED` | Every child of a split is also `SIZED` and `SUBSIZED` |
| `DISTINCT` / `SORTED` | The source already guarantees uniqueness or order, so a stage can be skipped |
| `IMMUTABLE` / `CONCURRENT` | Says how structural changes during traversal are handled |

### How many chunks does it make?

When the terminal operation starts, the implementation picks a **target chunk size**, then keeps splitting while a chunk is bigger than that target.

```text
leafTarget = 4 x parallelism           // deliberately more tasks than threads
targetSize = estimateSize / leafTarget // at least 1
while (chunkSize > targetSize && trySplit() != null) { split again }
```

![concurrency-parallel-stream-leaf-sizing.svg](images/concurrency-parallel-stream-leaf-sizing.svg)

Read the diagram left to right. Parallelism here means the size of the shared fork/join thread pool that will run the tasks — the *common pool*, covered in [§4](#4-which-threads-run-the-chunks). It defaults to `availableProcessors() - 1`, so 12 cores give 11 worker threads — plus the calling thread, which also runs work. The target is four leaves per worker: 44 leaves for 100 000 elements means about 2272 elements each. An `ArrayList` halves cleanly, so splitting continues to the next power of two at or above that target — **64 leaf tasks**.

You can count them. A non-concurrent collector creates one container per leaf, so counting containers counts leaves:

```java
AtomicInteger containers = new AtomicInteger();
Set<String> threads = ConcurrentHashMap.newKeySet();

data.parallelStream().collect(Collector.of(
        () -> { containers.incrementAndGet();
                threads.add(Thread.currentThread().getName());
                return new ArrayList<Integer>(); },
        ArrayList::add,
        (a, b) -> { a.addAll(b); return a; }));
```

```text
availableProcessors    = 12
commonPool parallelism = 11
containers created     = 64      // leaf tasks, every run
distinct threads       = 12      // 11 workers + main, on this run
```

The leaf count is deterministic; the thread count is not. Twelve is the **ceiling** — 11 workers plus the caller — and most runs use fewer, because a worker that never receives a task never creates a container. Over 300 runs on this machine the count ranged from 6 to 12. That is the point of the section: leaves are planned up front, but which threads run them is decided at run time.

**Over-partitioning is deliberate.** Why make 64 chunks for 12 threads? One chunk per worker would mean a worker that finishes early has nothing to do, while a worker with a slow chunk holds up the answer. The surplus tasks are what makes rebalancing possible.

### Watch a source split

Splitting quality is not a claim you have to take on trust — call `trySplit()` yourself:

```java
Spliterator<Integer> rest = collection.spliterator();
System.out.println("SIZED=" + rest.hasCharacteristics(Spliterator.SIZED)
                 + " SUBSIZED=" + rest.hasCharacteristics(Spliterator.SUBSIZED));
for (int i = 1; i <= 4; i++) {
    Spliterator<Integer> part = rest.trySplit();
    System.out.println("  first part=" + part.estimateSize()
                     + ", remainder=" + rest.estimateSize());
}
```

For 10 000 elements the two answers could not be more different:

```text
ArrayList  SIZED=true SUBSIZED=true   LinkedList  SIZED=true SUBSIZED=true
  first part=5000, remainder=5000       first part=1024, remainder=8976
  first part=2500, remainder=2500       first part=2048, remainder=6928
  first part=1250, remainder=1250       first part=3072, remainder=3856
  first part= 625, remainder= 625       first part=3856, remainder=   0
```

The `ArrayList` halves: its split is index arithmetic, so it costs nothing and both sides are equal. The `LinkedList` cannot jump to the middle of a chain, so its `trySplit()` **walks the list and copies elements into a fresh array**, in batches that grow 1024, 2048, 3072 … The same batching applies to any iterator-backed spliterator.

Notice that `LinkedList` reports `SIZED` and `SUBSIZED` and still splits badly. Those bits describe what the source *knows* about its size, not how cheaply it can be cut.

### Good splitting versus bad splitting

The diagram compares two sources of 16 elements. In the top panel each split halves the remaining work, so four workers end up with four elements each. In the bottom panel each split peels off one element and leaves a big remainder, so the tiny leaves finish at once while one thread is still stuck with the rest — a **long serial tail**.

![concurrency-parallel-stream-splitting-quality.svg](images/concurrency-parallel-stream-splitting-quality.svg)

A source is a good parallel input when `trySplit()` is **cheap** and its children are **similarly sized**. Arrays, `ArrayList` and numeric ranges qualify.

`Stream.iterate(seed, f)` fails differently. Its spliterator extends `AbstractSpliterator`, which *does* split — `trySplit()` hands out arithmetically growing batches and, by its own comment, produces `O(sqrt(n))` splits allowing `O(sqrt(cores))` potential speedup. So it is **unsized and batch-splittable**, not unsplittable. The problem is that it estimates its size as `Long.MAX_VALUE` and is not `SIZED`, so the target-size plan above has nothing to work with, and the batches are uneven by construction.

**`SIZED` does not promise balanced splitting, and `SUBSIZED` does not promise a cheap one.** Splitting quality is a property of the source's implementation, not of its characteristic bits.

## 3. What runs inside one chunk

**Why this matters:** once you know a chunk is processed by an ordinary loop, the cost model becomes simple. Parallelism only changes *how many* such loops run at once, not what each loop does.

A leaf task runs **every stage over its own chunk** — the same code path a sequential stream uses. At run time each stage is a `Sink`, and the sinks are chained.

![concurrency-parallel-stream-sink-chain.svg](images/concurrency-parallel-stream-sink-chain.svg)

Two directions matter, and they are opposite:

- **Construction runs backwards.** The terminal sink is built first, then each earlier stage wraps it. That is why every stage knows its `downstream`.
- **Data runs forwards.** The chunk's spliterator pushes one element into the first sink, and that element travels the whole chain before the next element is read.

Every sink follows one lifecycle: `begin(size)`, then `accept(element)` repeatedly, then `end()`. A short-circuiting pipeline also polls `cancellationRequested()` between elements, which is how a leaf stops early.

### Proof that it is one pass, element by element

Put a `peek()` before and after a stage and watch the order:

```java
List.of("ann", "bob", "cy").stream()
    .peek(n -> System.out.println("filter sees " + n))
    .filter(n -> n.length() == 3)
    .peek(n -> System.out.println("    map sees " + n))
    .map(String::toUpperCase)
    .forEach(n -> System.out.println("        forEach got " + n));
```

```text
filter sees ann
    map sees ann
        forEach got ANN
filter sees bob
    map sees bob
        forEach got BOB
filter sees cy
```

The output **interleaves**. Each element goes all the way through before the next one is read, and `cy` is dropped by `filter` so it is never mapped. This is **operation fusion**: no intermediate list exists between `filter` and `map`.

For the example pipeline, one chunk therefore behaves exactly like this loop:

```java
long localSum = 0;
for (Order order : chunk) {
    if (order.isCompleted()) {
        localSum += order.amountInCents();
    }
}
```

### The stateful operations that end a segment

The one-pass picture holds while every stage is **stateless** — able to judge an element on its own. Some operations cannot be: `sorted()` must see every element before it can emit the first one.

Such an operation ends a **segment**, and is therefore also called a **barrier**. A parallel pipeline is evaluated segment by segment, and each segment's result feeds the next one. Run the same `peek` trick to see the boundary appear:

```java
List.of(3, 1, 2).stream()
    .peek(v -> System.out.println("  A " + v))
    .sorted()
    .map(v -> v * 10)
    .forEach(v -> System.out.println("        B " + v));
```

```text
  A 3
  A 1
  A 2
        B 10
        B 20
        B 30
```

No interleaving any more. Every `A` finishes before the first `B` starts, because `sorted()` had to materialise the whole stream in between. So `filter().sorted().map().collect()` is **two segments**, not one fused pass.

Knowing *how* each barrier is implemented is what separates a vague answer from a good one:

| Operation | What parallel evaluation actually does |
|---|---|
| `sorted()` | Collects everything into an array, then calls `Arrays.parallelSort`. Two passes and full materialisation |
| `distinct()` on an **ordered** stream | Reduces into a `LinkedHashSet` and merges sets with `addAll` — preserving order forces the barrier |
| `distinct()` on an **unordered** stream | Feeds one shared `ConcurrentHashMap`, which parallelises far better |
| `limit()` / `skip()` while `SIZED` and `SUBSIZED` | Cheap: the slice comes straight from source indexes |
| `limit()` / `skip()` on an **ordered** stream that is no longer sized (say, after `filter()`) | Runs a slice task that **buffers leaf output** so the correct prefix can be chosen. This is where ordered `limit()` gets expensive |

That last row is the classic trap, measured in [§7](#7-when-parallel-is-actually-faster).

## 4. Which threads run the chunks

**Why this matters:** the threads come from a pool that the whole JVM shares. That single fact explains both the best trick (the caller helps) and the worst production incident (one slow pipeline stalls unrelated code).

The public Stream API specifies results and behavioural rules. It never exposes an `Executor`. Underneath, the implementation builds a tree of `CountedCompleter` tasks and, when the terminal operation is called from an ordinary thread, runs that tree on `ForkJoinPool.commonPool()`.

The diagram has three parts. On the left is one task tree: the calling thread keeps one half of each split and a worker steals the other. On the right, each thread owns a queue of tasks, and an idle worker steals from the far end of someone else's queue. The three boxes at the bottom are the facts to remember: the caller helps, there are far more tasks than threads, and the common pool is the default.

![concurrency-parallel-stream-work-stealing.svg](images/concurrency-parallel-stream-work-stealing.svg)

The splitting loop is the part worth remembering:

```text
while (size > targetSize && trySplit() succeeds) {
    make a left child and a right child
    setPendingCount(1)          // wait for exactly one of them
    fork one child into the queue
    keep computing the other one on this thread
}
run the leaf, then tryComplete()
```

A parent forks only **one** child and keeps the other, so the tree avoids child-by-child joins: the pending count records the dependency, and when the forked side finishes, the parent's `onCompletion()` merges the two results and completes upward. Which side gets forked alternates, which spreads stealable work across the tree.

That reduces blocking but does not abolish it. `join()` on a `CountedCompleter` first tries `helpComplete` — running available tasks to push the computation forward — and parks the thread only when helping cannot finish the work. Helping is the fast path, not a guarantee.

Scheduling is **work stealing**:

- each thread owns a deque and takes its own **newest** task first (LIFO), because that task's data is most likely still in cache;
- a thread with nothing to do picks a random victim and steals from the **far** end of that queue (FIFO), where the oldest — and therefore largest, least-split — task sits;
- one steal moves a lot of work and needs little coordination.

### Three facts that come up in interviews

**1. The caller participates.** `invoke()` runs the root task on the calling thread and then helps complete the tree. Record thread names inside the pipeline and `main` is right there among the workers:

```java
Set<String> threads = ConcurrentHashMap.newKeySet();
data.parallelStream().forEach(v -> threads.add(Thread.currentThread().getName()));
```

```text
[ForkJoinPool.commonPool-worker-1 ... worker-11, main]   // 12 names on this run
```

How many worker names appear varies from run to run, and 12 is the ceiling rather than a constant. What does not vary is that `main` is one of them: across 300 runs on this machine the caller appeared every single time. The caller running work is the reliable fact; the exact head count is not.

**2. The common pool is JVM-wide, and it is a default rather than the only option.** A terminal operation called from an ordinary thread goes to `ForkJoinPool.commonPool()`, and every such pipeline in the process shares it — so one that blocks delays unrelated work. The pool is shared beyond streams, too: `CompletableFuture.supplyAsync(...)` and the other async methods called **without** an explicit executor run on the same common pool. In a web service, a request handler that does blocking I/O inside `parallelStream()` can therefore slow down unrelated `CompletableFuture` work in other requests — a classic production incident that no single code path looks guilty of. Its parallelism defaults to `availableProcessors() - 1` and can be set with the `java.util.concurrent.ForkJoinPool.common.parallelism` system property.

**3. Submitting inside another pool keeps the work there.** `fork()` pushes into the current thread's own queue when that thread is a `ForkJoinWorkerThread`, and only otherwise reaches for the common pool:

```java
ForkJoinPool pool = new ForkJoinPool(4);
Set<String> names = pool.submit(() ->
        data.parallelStream()
            .map(v -> Thread.currentThread().getName())
            .collect(Collectors.toCollection(TreeSet::new))).get();
```

```text
[ForkJoinPool-1-worker-1, ForkJoinPool-1-worker-2,
 ForkJoinPool-1-worker-3, ForkJoinPool-1-worker-4]
```

Only that pool's four threads appear — and `main` does not, because it is blocked in `get()`.

That third point is a consequence of fork/join mechanics, **not a contract of `Stream`**. If you need strict executor ownership, isolation, quotas or a cancellation policy, use an API that takes an executor explicitly.

## 5. Merging partial results into one answer

**Why this matters:** this is the correctness section. Everything before it is about speed; get this wrong and the program is fast and wrong, often without any exception.

Back to the receipts: four subtotals added in pairs give the same total as one person adding every receipt, because addition does not care how you group the numbers. A parallel stream relies on exactly that property. Chunk boundaries are chosen at run time, so **the result must not depend on where they fall**.

The top half of the diagram shows the rule passing and failing: on the left, the running example's partial sums `10`, `15`, `20` and `5` grouped two different ways both give `50`; on the right, a wrong starting value gives `41` sequentially but `76` in parallel. The bottom row shows the three ways a terminal operation turns partial work into one result, which the rest of this section walks through: `reduce()`, an ordinary `collect()`, and a concurrent collector.

![concurrency-parallel-stream-reduction-contracts.svg](images/concurrency-parallel-stream-reduction-contracts.svg)

A reduction has to obey its algebraic contract:

- the operation must be **associative**: `(a op b) op c == a op (b op c)`;
- the identity must be **neutral**: `identity op x == x`;
- in three-argument `reduce()`, the combiner must be compatible with the accumulator.

Break one of those rules and the two modes disagree. For the numbers 1 to 8:

| Reduction | Sequential | Parallel | Why |
|---|---|---|---|
| `reduce(0, Integer::sum)` | `36` | `36` | Correct: `+` is associative and `0` is neutral |
| `reduce(5, Integer::sum)` | `41` | `76` | `5` is not the identity. It is injected into every partition: `36 + 8 × 5` |
| `reduce(0, (a, b) -> a - b)` | `-36` | `0` | Subtraction is not associative, and `0 - x` is `-x`, not `x`, so `0` is not its identity either |

Floating-point addition is a subtler case. It is associative in mathematics but not under IEEE 754 rounding, so the two modes can differ in the low bits. Summing `1/1 + 1/2 + ... + 1/100000` with a plain reduction shows it:

```java
IntStream.rangeClosed(1, 100_000).mapToDouble(i -> 1.0 / i).reduce(0.0, Double::sum);
```

```text
sequential 12.090146129863335
parallel   12.090146129863427
```

Neither is "wrong" — but if you compare such a result with `==`, the mode becomes visible.

The reduction matters, though. Swap that `reduce` for `sum()` and **both modes print `12.090146129863427`**, so the difference disappears:

```java
IntStream.rangeClosed(1, 100_000).mapToDouble(i -> 1.0 / i).sum();
```

`DoubleStream.sum()` is not a plain left-to-right addition. Its javadoc says the method may use compensated summation and is therefore *not necessarily equivalent* to `reduce(0, Double::sum)`; `Collectors.summingDouble` compensates as well. That is a stronger warning than it first looks: the agreement is a property of one library method on one input, not a guarantee. The javadoc also states that the output of `sum()` may vary on the same input elements. Never treat a `double` reduction as mode-independent because one formulation happened to agree.

### Why ordinary `collect()` can use mutable containers safely

A non-concurrent collector gives **each leaf its own container**, keeps it confined while accumulating, and merges containers only after local accumulation ends. That is why `Collectors.toList()` needs no synchronisation: several workers never touch one `ArrayList`.

A collector marked `CONCURRENT` does the opposite: one shared container, no merge at all. Count the supplier calls and the difference is stark:

```text
non-concurrent collector : container created 64 times   // one per leaf, then merged
concurrent collector     : container created  1 time    // shared, never merged
```

The implementation takes the concurrent path only when **all three** conditions hold:

1. the stream is parallel;
2. the collector is `CONCURRENT`;
3. the stream is unordered **or** the collector is `UNORDERED`.

You can read those bits off any collector:

```text
Collectors.toList()             -> [IDENTITY_FINISH]
Collectors.toSet()              -> [UNORDERED, IDENTITY_FINISH]
Collectors.groupingBy(...)      -> [IDENTITY_FINISH]
Collectors.groupingByConcurrent -> [CONCURRENT, UNORDERED, IDENTITY_FINISH]
```

So `groupingByConcurrent` always takes the shared-container path in a parallel stream, while `groupingBy` always builds per-leaf maps and merges them. And `UNORDERED` alone is not enough: `toSet()` is `UNORDERED` but not `CONCURRENT`, so it still builds one `HashSet` per leaf.

The merge is not free — `Collectors.toList()` combines with `left.addAll(right)`, so elements are copied at every level of the task tree. [§7](#7-when-parallel-is-actually-faster) measures what that costs.

`CONCURRENT` describes how the collector accumulates. It does **not** make arbitrary state touched by your lambdas safe.

### Correctness rules for the lambdas themselves

Behavioural parameters must be **non-interfering** and, in most cases, **stateless**:

- do not modify a non-concurrent source while its pipeline is running;
- do not let the result depend on mutable state that changes during the run;
- do not mutate an unsynchronised shared result from `forEach()`;
- prefer a reduction or a collector that owns its partial results.

Here is what breaking the third rule looks like. Five runs of the same code, adding 100 000 elements to a plain `ArrayList`:

```java
List<Integer> output = new ArrayList<>();
IntStream.range(0, 100_000).boxed().parallel().forEach(output::add); // data race
```

```text
run 1: size = 16406      (expected 100000)
run 2: size = 12748
run 3: size = 12115
run 4: size = 12728
run 5: threw ArrayIndexOutOfBoundsException
```

Both failure modes in one demo: **silently lost elements**, and occasionally an exception. Nothing warns you.

The fix is to let the collector own the partial results:

```java
List<Integer> output = IntStream.range(0, 100_000).boxed().parallel()
        .collect(Collectors.toList()); // correct, every run
```

Wrapping the list in `Collections.synchronizedList` would stop the corruption, but it leaves the order nondeterministic and adds contention. **Thread-safe is not the same as correct, deterministic, or fast.**

## 6. Encounter order and stopping early

**Why this matters:** ordering is the hidden contract in many pipelines. Keeping it costs coordination between chunks, and dropping it when you do not need it is one of the few free speedups available.

An ordered source such as a `List` has an **encounter order** — the order its elements are defined to appear in. Parallel scheduling may process later elements first, and an order-sensitive terminal must still meet its contract anyway.

The diagram shows one ordered list of 1 to 12 and four terminal operations run over it in parallel. The two panels labelled **ORDER PRESERVED** pay for coordination between chunks; the two labelled **ORDER NOT PRESERVED** do not. The table below gives the same run with its cost.

![concurrency-parallel-stream-ordering.svg](images/concurrency-parallel-stream-ordering.svg)

One run over `[1..12]`, all four terminals on the same parallel stream:

| Call | Result | What it costs |
|---|---|---|
| `forEach(print)` | `8 9 7 11 4 12 10 2 5 6 3 1` | Nothing. Action order is unspecified, so no coordination is needed |
| `forEachOrdered(print)` | `1 2 3 … 12` | Upstream stages still run in parallel; only the actions are replayed in encounter order |
| `filter(x % 3 == 0).findFirst()` | `3`, every run | Must respect encounter order, so it cancels tasks that come later |
| `filter(x % 3 == 0).findAny()` | `9` in the diagram's run; `3`, `6`, `9` and `12` all appeared across 200 runs | Nothing. Any match is a legal answer, so no task waits for an earlier chunk |

`forEachOrdered` is often assumed to disable parallelism. It does not. Leaves **may** buffer: a leaf whose left-hand predecessor has not completed yet collects its output into a `Node` first, while a leaf that is already free to complete runs straight into the action. The memory cost is real, but it is paid only where the ordering dependency is still outstanding.

### `unordered()` is a real optimisation

If you genuinely do not care about order, saying so lets `distinct()`, `limit()` and concurrent collectors take their cheaper path. One million values drawn from 50 000 distinct keys:

```text
distinct().count()
  sequential            11 967 us
  parallel, ordered     14 483 us   // slower than sequential
  parallel, unordered    3 818 us   // 3.1x faster than sequential
```

Ordered `distinct()` has to merge `LinkedHashSet`s to preserve order, which costs more than it gains. Adding `.unordered()` switches it to one shared `ConcurrentHashMap` — the same operation, a different contract, a 3.8x difference.

### One more trap: an intermediate side effect is not a per-element hook

```java
int[] seen = {0};                                            // 100 000 elements

big.stream().peek(v -> seen[0]++).count();                   // peek ran 0 times
big.stream().filter(v -> true).peek(v -> seen[0]++).count(); // peek ran 100 000 times
```

In the first line the size was already known, so `count()` returned it without traversing anything — and `peek` never ran. In the second, `filter()` destroyed the exact size, so the pipeline had to be traversed after all. The `count()` javadoc documents exactly this. Never rely on `peek()` for logic.

## 7. When parallel is actually faster

**Why this matters:** most real pipelines are small, and for them `parallel()` is pure overhead. This section gives you a way to guess before you measure, and shows where the guess goes wrong.

Parallelism has fixed costs: computing the split plan, allocating tasks, forking, stealing, buffering and merging. The question is whether the real work is big enough to amortise them.

The useful model is **total work ≈ N × Q** — element count times cost per element. Both factors count, and either one can carry the pipeline. Doug Lea's guidance for parallel streams puts the rule of thumb at **N × Q of at least 10 000**: with a trivial `Q` of about one operation, that means roughly 10 000 elements; with an expensive `Q`, far fewer.

### Where the break-even actually is

Summing an `ArrayList<Integer>` is about the cheapest `Q` there is. Even so:

| Elements | Sequential | Parallel | Result |
|---|---|---|---|
| 100 | 0.8 µs | 2.5 µs | 3.3× **slower** |
| 1 000 | 2.9 µs | 3.5 µs | 1.2× **slower** |
| 10 000 | 29 µs | 9.0 µs | 3.2× faster |
| 100 000 | 293 µs | 61 µs | 4.8× faster |
| 1 000 000 | 2 940 µs | 434 µs | 6.8× faster |

Two lessons. First, the overhead is small and fixed — a few microseconds — so it is repaid somewhere in the low thousands of elements even for trivial work. Second, 12 cores never buy 12×; 7× on a perfect source is a realistic ceiling.

This lines up with the `ForkJoinTask` rule of thumb that a task should do **more than 100 and fewer than 10 000 basic computational steps**. With roughly 64 leaves, a pipeline whose total work is only a few thousand steps gives each leaf less than that useful minimum.

### The source decides how much of that speedup you get

Same cheap sum, same one million elements, different source:

```text
ArrayList    sequential 2 842 us   parallel   407 us   -> 7.0x
LinkedList   sequential 3 249 us   parallel 2 358 us   -> 1.4x
```

`LinkedList` is not "unparallelisable" — it is a source that spends most of the win on copying its elements into batch arrays before any of them can be split. You keep about a fifth of the available speedup.

### The merge decides how much survives

Grouping one million values into 100 000 keys:

```text
groupingBy            sequential 57 428 us
groupingBy            parallel   49 211 us   -> 1.2x, almost nothing
groupingByConcurrent  parallel   18 169 us   -> 3.2x
```

`groupingBy` builds 64 maps and merges them key by key, and with many keys the merge eats the win. `groupingByConcurrent` accumulates into one `ConcurrentHashMap` and skips the merge entirely. This is the concrete reason the concurrent variant exists.

### Ordering pressure can make parallel much slower

The trap from [§3](#3-what-runs-inside-one-chunk), measured. Find the first 1000 primes in `[0, 2 000 000)`:

```text
filter(isPrime).limit(1000).count()
  sequential              288 us
  parallel, ordered     2 566 us   // 9x slower
  parallel, unordered   1 071 us
```

The sequential stream stops as soon as it has 1000 matches, near the start of the range. The parallel one splits the *whole* range, does far more speculative work, and buffers leaf output so it can pick the correct ordered prefix. Short-circuiting plus encounter order is where `parallel()` most often backfires.

Note the contrast with `sorted()`, which is a barrier but **not** automatically a loss: parallel `sorted()` on one million elements ran 151 ms sequentially against 27 ms in parallel, because it delegates to `Arrays.parallelSort`. The cost of a barrier is the full materialisation and the extra pass, not the sorted operation itself.

### Putting the factors together

| Better candidate | Poor candidate |
|---|---|
| Large, finite source (roughly 10 000+ cheap elements, far fewer expensive ones) | Small source |
| Array, `ArrayList`, or a balanced range | `LinkedList`, iterator-backed, or unsized `Stream.iterate` |
| CPU-heavy independent work per element | One cheap field read on a short list |
| Stateless stages | Shared mutable state or a contended lock |
| Cheap combination (`sum`, `groupingByConcurrent`) | Expensive merge (`toList`, `groupingBy` on many keys) |
| Little ordering pressure, or `unordered()` | Ordered `limit()` after a `filter()`, ordered `distinct()` |
| Spare CPU capacity | Common pool already busy |

The diagram turns that table into three gates, checked in order. **Correctness** comes first: if a lambda shares mutable state or a reduction breaks its contract, stop. **Semantics** comes second: decide whether you really need encounter order. **Performance** comes last, and the honest answer there is usually "benchmark both".

![concurrency-parallel-stream-decision-checklist.svg](images/concurrency-parallel-stream-decision-checklist.svg)

Three closing cautions:

- **Blocking calls are a poor fit.** Fork/join can compensate for *recognised* blocking through `ManagedBlocker`, but it does not guarantee enough workers for arbitrary blocked I/O or unmanaged synchronisation — and every blocked common-pool worker is one the rest of the JVM has lost. For blocking work use an explicit design with bounded resources, timeouts and cancellation, and consider virtual threads.
- **Nested parallel streams do not add processors.** They add tasks and coordination to the pool already in use, which usually increases contention rather than throughput.
- **Measure.** Compare `.stream()` and `.parallelStream()` on representative data and hardware, with warm-up and realistic surrounding load. Do not infer performance from core count.

## 8. Putting it together

**Why this matters:** the rules from §1 to §7 only help if they show up in the code you actually ship. This section turns the running example into a small, safe report class.

Imagine an end-of-day job in an online shop that holds a few million orders in memory and needs the completed total, plus the total per region. This Java 8-compatible example uses stateless functions and library reductions, and shows the two grouping paths side by side:

```java
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentMap;
import java.util.stream.Collectors;

public final class ParallelStreamExample {
    private ParallelStreamExample() {
    }

    /** Cheap combine: primitive partial sums are merged up the task tree. */
    static long completedTotal(List<Order> orders) {
        return orders.parallelStream()
                .filter(Order::isCompleted)
                .mapToLong(Order::amountInCents)
                .sum();
    }

    /** One map per leaf, then a merge. Fine for few keys. */
    static Map<String, Long> totalsByRegion(List<Order> orders) {
        return orders.parallelStream()
                .filter(Order::isCompleted)
                .collect(Collectors.groupingBy(
                        Order::region,
                        Collectors.summingLong(Order::amountInCents)));
    }

    /** One shared map, no merge. Worth it when there are many keys. */
    static ConcurrentMap<String, Long> totalsByRegionConcurrent(List<Order> orders) {
        return orders.parallelStream()
                .filter(Order::isCompleted)
                .collect(Collectors.groupingByConcurrent(
                        Order::region,
                        Collectors.summingLong(Order::amountInCents)));
    }

    static final class Order {
        private final String region;
        private final long amountInCents;
        private final boolean completed;

        Order(String region, long amountInCents, boolean completed) {
            this.region = region;
            this.amountInCents = amountInCents;
            this.completed = completed;
        }

        String region() {
            return region;
        }

        long amountInCents() {
            return amountInCents;
        }

        boolean isCompleted() {
            return completed;
        }
    }
}
```

Every lambda here is stateless, no shared mutable state is touched, and each combine is associative — which is exactly what makes swapping `stream()` for `parallelStream()` safe.

The two grouping methods are **not** drop-in replacements for each other, though. `groupingBy` fills one map per leaf and merges them, which happens to preserve encounter order inside every group; `groupingByConcurrent` shares one map, so it does not:

```java
IntStream.range(0, 40).boxed().parallel()
         .collect(Collectors.groupingBy(v -> v % 4)).get(0);
// [0, 4, 8, 12, 16, 20, 24, 28, 32, 36]  — same on every run

IntStream.range(0, 40).boxed().parallel()
         .collect(Collectors.groupingByConcurrent(v -> v % 4)).get(0);
// [12, 28, 20, 24, 0, 16, 8, 32, 36, 4]  — different on every run
```

Here the downstream is `summingLong`, which does not care about order, so the swap is safe. With an order-sensitive downstream such as `toList()` it is a behaviour change, not an optimisation.

### The whole article in one sentence

> A parallel stream is one lazy pipeline run over many `Spliterator` chunks, scheduled by fork/join, with the terminal operation deciding how the partial results become the single answer you see.

## Advanced: API guarantee versus implementation detail

Much of this article describes how OpenJDK happens to implement parallel streams today. Some of it is a promise in the API specification, and some of it could change in the next release. Code may depend on the left column; the right column is for understanding and for interviews, not for building on.

| Safe to rely on | Do not treat as a permanent promise |
|---|---|
| Parallel or sequential mode, and terminal-operation semantics | Exact task classes or the split threshold |
| Non-interference and statelessness requirements | Four leaves per worker, or 64 leaves on 12 cores |
| Associativity and identity requirements | A fixed worker count |
| Encounter-order contracts | The caller always doing a particular amount of work |
| Collector characteristics and the concurrent-reduction conditions | Selecting a custom pool by invoking the stream inside it |
| That a stateful operation ends a segment | How any specific barrier is implemented today |

## Check your understanding

1. In the receipts picture, what plays the role of a thread, and what plays the role of a chunk?

   <details>
   <summary>Answer</summary>

   A friend is a thread and a stack of receipts is a chunk. There are more stacks than friends, so each friend totals several stacks: chunks get tasks, and a small pool of threads runs those tasks.

   </details>

2. You write `list.stream().map(this::expensive).parallel().forEach(...)`. Does `map()` run in parallel even though it comes before `parallel()`?

   <details>
   <summary>Answer</summary>

   Yes. Nothing runs until the terminal operation, and the most recent `parallel()` or `sequential()` call sets the mode for the whole pipeline, including stages written before it.

   </details>

3. You store a filtered stream in a variable and call `count()` on it twice. What happens?

   <details>
   <summary>Answer</summary>

   The second call throws `IllegalStateException: stream has already been operated upon or closed`. A pipeline is a one-shot recipe.

   </details>

4. How many leaf tasks does a parallel stream create?

   <details>
   <summary>Answer</summary>

   Roughly four per worker: the tree keeps splitting while a chunk is larger than `estimateSize / (4 × parallelism)`. An `ArrayList` of 100 000 elements on 11 workers ends with 64 leaves.

   </details>

5. Why create 64 leaf tasks for only 12 threads?

   <details>
   <summary>Answer</summary>

   So a thread that finishes early can take more work. With one chunk per thread, one slow chunk would leave every other thread idle while the answer waits.

   </details>

6. Why is `LinkedList` a weak parallel source even though it reports `SIZED` and `SUBSIZED`?

   <details>
   <summary>Answer</summary>

   It cannot jump to its middle, so `trySplit()` walks the list and copies elements into growing batch arrays (1024, 2048, 3072 …) instead of halving. You keep only a fraction of the speedup.

   </details>

7. Where does `filter` run relative to `map`?

   <details>
   <summary>Answer</summary>

   In the same pass over the same element, inside one leaf. Stages in a segment are fused, so one chunk behaves like a plain `for` loop with an `if` inside.

   </details>

8. Is the whole pipeline always one fused pass?

   <details>
   <summary>Answer</summary>

   Only while every stage is stateless. Each stateful operation such as `sorted()` ends a segment, and a parallel pipeline with one is evaluated segment by segment.

   </details>

9. How do you *show* fusion in an interview?

   <details>
   <summary>Answer</summary>

   Put a `peek()` before and after a stage: stateless output interleaves per element, while `sorted()` makes every earlier line print before any later one.

   </details>

10. How many threads does a parallel stream use?

    <details>
    <summary>Answer</summary>

    Up to the common pool's parallelism, `availableProcessors() - 1` by default, plus the calling thread, which also runs work. The exact number per run varies; the caller taking part does not.

    </details>

11. A Spring service calls a slow REST endpoint inside `parallelStream().map(...)` on every request. Why can unrelated `CompletableFuture.supplyAsync(...)` calls in the same JVM become slow?

    <details>
    <summary>Answer</summary>

    Both use `ForkJoinPool.commonPool()` by default. Blocked stream tasks hold its few worker threads, so the async tasks queue behind them.

    </details>

12. Can you choose the pool?

    <details>
    <summary>Answer</summary>

    Calls from an ordinary thread use the common pool; inside a fork/join computation subtasks stay in the current pool, so `customPool.submit(...)` works in practice. But pool selection is not part of the `Stream` contract.

    </details>

13. `reduce(5, Integer::sum)` over 1 to 8 gives `41` sequentially and `76` in parallel. What went wrong?

    <details>
    <summary>Answer</summary>

    `5` is not the identity of `+`. Every partition starts from the seed, so it is added once per partition: `36 + 8 × 5`. The identity must satisfy `identity + x == x`, which only `0` does.

    </details>

14. Why is `Collectors.toList()` safe without synchronisation?

    <details>
    <summary>Answer</summary>

    Each leaf accumulates into its own container; containers merge only after local accumulation ends, so no two threads touch one `ArrayList`.

    </details>

15. When does a collector write into one shared container?

    <details>
    <summary>Answer</summary>

    Parallel stream **and** `CONCURRENT` collector **and** (unordered stream **or** `UNORDERED` collector).

    </details>

16. `findFirst()` versus `findAny()`?

    <details>
    <summary>Answer</summary>

    `findFirst()` must respect encounter order and cancels later tasks; `findAny()` may return any match and needs no ordering coordination.

    </details>

17. Does `forEachOrdered` disable parallelism?

    <details>
    <summary>Answer</summary>

    No. Upstream stages still run in parallel; only the actions are replayed in encounter order, and a leaf buffers only while an earlier leaf is outstanding.

    </details>

18. Why did my `peek()` not run?

    <details>
    <summary>Answer</summary>

    A terminal such as `count()` may compute the answer from the source size and skip traversal entirely.

    </details>

19. Does a big `N` alone justify `parallel()`?

    <details>
    <summary>Answer</summary>

    It is the starting point: Doug Lea's rule of thumb asks for `N × Q` of at least 10 000, and the measured break-even for a trivial sum was a few thousand elements. But the source and the merge decide how much of the speedup you keep.

    </details>

20. What is the worst realistic case?

    <details>
    <summary>Answer</summary>

    Stopping early under encounter order: `filter().limit(n)` on an ordered stream was 9× slower in parallel, because the parallel run splits the whole range and buffers leaf output.

    </details>

21. Is `groupingByConcurrent` a free swap for `groupingBy`?

    <details>
    <summary>Answer</summary>

    Only when the downstream ignores order. `groupingBy` merges per-leaf maps and keeps encounter order inside each group; the concurrent one shares a map and does not.

    </details>

22. A colleague's test asserts that a parallel stream on 12 cores creates exactly 64 leaf tasks. Is that a safe assertion?

    <details>
    <summary>Answer</summary>

    No. The leaf count comes from an implementation constant (four leaves per worker), not from the API. Safe to rely on are the contracts: associativity, non-interference, encounter order and the concurrent-reduction conditions.

    </details>

# Sources

- [Java SE 26 `java.util.stream` package specification](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/package-summary.html)

  Defines laziness, parallel mode, stateless and stateful operations, non-interference, reduction, side effects, and the ordering section quoted for `unordered()` and buffering.

- [Java SE 26 `Stream` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Stream.html)

  Specifies reduction contracts, `forEach` and `forEachOrdered`, short-circuiting, and the `count()` note that a pipeline may not be traversed at all.

- [Java SE 26 `Spliterator` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Spliterator.html)

  Defines `trySplit()`, size estimates, characteristics, thread confinement, and the effect of balanced splitting.

- [Java SE 26 `Collector` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collector.html)

  Defines isolated partial containers, the associativity and identity constraints, and the `CONCURRENT`, `UNORDERED` and `IDENTITY_FINISH` characteristics.

- [Java SE 26 `Collectors` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/stream/Collectors.html)

  Documents which factory methods produce concurrent collectors, including `groupingByConcurrent`.

- [Java SE 26 `ForkJoinPool` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ForkJoinPool.html)

  Documents work stealing, the common pool, its parallelism system property, and the limits around blocked I/O and unmanaged synchronisation.

- [Java SE 26 `ForkJoinTask` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ForkJoinTask.html)

  Gives the task-granularity rule of thumb of more than 100 and fewer than 10 000 basic computational steps.

- [Java SE 26 `CompletableFuture` API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/CompletableFuture.html)

  States that async methods without an explicit `Executor` run on `ForkJoinPool.commonPool()`, the pool parallel streams use.

- [Doug Lea: When to use parallel streams](https://gee.cs.oswego.edu/dl/html/StreamParallelGuidance.html)

  Guidance written with Brian Goetz, Paul Sandoz and others: the `N × Q` cost model and the rule of thumb that `N × Q` should be at least 10 000.

- [OpenJDK `AbstractTask` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/AbstractTask.java)

  Shows `LEAF_TARGET`, `suggestTargetSize`, the `compute()` splitting loop, the alternating fork, and `setPendingCount(1)`.

- [OpenJDK `Sink` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/Sink.java)

  Documents the `begin`, `accept`, `end` and `cancellationRequested` protocol and the chained downstream design.

- [OpenJDK `AbstractPipeline` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/AbstractPipeline.java)

  Shows `wrapSink()` building the chain backwards, `copyInto` versus `copyIntoWithCancel`, the sequential or parallel terminal dispatch, and the implementation note that a parallel pipeline with stateful operations is evaluated in segments rather than one jammed pass.

- [OpenJDK `ReduceOps` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/ReduceOps.java)

  Shows leaf accumulation and the `onCompletion()` combination for parallel reductions.

- [OpenJDK `ForEachOps` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/ForEachOps.java)

  Shows `ForEachOrderedTask` and its `if (task.getPendingCount() > 0)` guard: a leaf buffers into a `Node` only when an ordering dependency is still outstanding, and otherwise copies straight into the action.

- [OpenJDK `SortedOps` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/SortedOps.java)

  Shows that parallel `sorted()` flattens the stream into an array and then calls `Arrays.parallelSort`.

- [OpenJDK `DistinctOps` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/DistinctOps.java)

  Shows the ordered `LinkedHashSet` reduction and the unordered `ConcurrentHashMap` path.

- [OpenJDK `SliceOps` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/stream/SliceOps.java)

  Shows the cheap sized-and-subsized slice, the unordered slice, and the buffering `SliceTask` used for an ordered, no-longer-sized `limit()`.

- [OpenJDK `Spliterators` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/Spliterators.java)

  Shows `AbstractSpliterator.trySplit()` and `IteratorSpliterator.trySplit()`: arithmetically growing array batches, `O(sqrt(n))` splits, and the `BATCH_UNIT` of 1024.

- [OpenJDK `ForkJoinTask` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ForkJoinTask.java)

  Shows that `fork()` pushes to the current thread's own queue when it is a `ForkJoinWorkerThread` and only otherwise reaches for the common pool; that `invoke()` is `doExec()` followed by `join()`; and that `join()` on a `CountedCompleter` tries `helpComplete` first and falls through to a `LockSupport.park()` wait when helping does not finish the task.

- [OpenJDK `ForkJoinPool` source (jdk-26-ga)](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ForkJoinPool.java)

  Documents the LIFO own-queue and randomised FIFO steal preference, and the `availableProcessors() - 1` default for the common pool.

- [JSR 335 final specification page](https://www.jcp.org/en/jsr/detail?id=335)

  Records the Java 8-era language and library work that introduced lambdas and the Stream API.

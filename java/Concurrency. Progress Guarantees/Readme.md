# Concurrency. Progress Guarantees

<sub>[Back to Java](../Readme.md#content)</sub>

**A progress guarantee tells you whose call must finish and what other threads have to do for that to happen.** Suppose two threads keep calling `increment()` on the same counter. The counter can keep going up while one thread is still trying to finish its first call. That difference between *someone finishes* and *my call finishes* is the starting point.

Compare two implementations of that counter. In the first, every caller takes the same lock before updating the count. In the second, callers race to update it and the loser retries. What happens to the other caller if the winner pauses?

1. [What counts as progress?](#1-what-counts-as-progress)
2. [Who gets the lock?](#2-who-gets-the-lock)
3. [Who finishes without a lock holder?](#3-who-finishes-without-a-lock-holder)
4. [Why the Java counter retries](#4-why-the-java-counter-retries)
5. [Explaining the guarantee in an interview](#5-explaining-the-guarantee-in-an-interview)

## 1. What counts as progress?

An **operation** is one call, such as `increment()`. It starts when a thread calls the method and finishes when the method returns. Reading the count, trying an update, and retrying are all **steps** that a thread can take while its call is still unfinished.

Two questions matter when threads share a counter.

- **Liveness.** If two threads keep trying to increment the counter, must a call eventually return? Whose call?
- **Safety.** If the counter starts at `0` and both calls return, can the final count be `1`? With an unprotected `count++`, both threads can read `0` and both write `1`. Both calls finished, yet one increment was lost.

A progress guarantee is a claim about liveness across **every execution allowed by its assumptions**. One busy thread, one slow call, or a successful stress test tells you what happened in that run.

## 2. Who gets the lock?

A lock gives one thread at a time access to the **critical section**, the code that updates the shared count. For lock acquisition, assume that runnable threads keep getting turns to execute and that each owner eventually releases the lock.

- A **deadlock-free** lock guarantees that when requests are pending, *some* caller eventually gets in. Imagine callers racing for the lock each time it becomes free. T1 can get plenty of CPU time and still lose every race to T2 or T3. If this goes on forever, T1 **starves**.
- A **starvation-free** lock guarantees that *every* caller that keeps waiting eventually gets in. A first-in, first-out (FIFO) queue is one way to do this. Once T1 joins, later arrivals line up behind it. Each time an owner releases, T1 moves closer to its turn.

In the left panel, T1 holds lock A and needs B, while T2 holds B and needs A. Neither can reach its release code. This is **deadlock**. In the middle and right panels, follow T1's request for a single lock. Does anyone get in? Does T1?

![concurrency-deadlock-free-vs-starvation-free.svg](images/concurrency-deadlock-free-vs-starvation-free.svg)

Suppose the goal is to update two counters while holding both A and B. Each thread uses `tryLock()` for its second lock and releases its first lock if the attempt fails. T1 takes A, T2 takes B, and both try for the other's lock before either releases. They can both release and repeat that sequence forever. This is **livelock**. The circular wait is gone, but the retry scheme fails the **deadlock-free** progress guarantee because neither whole update ever finishes in this execution.

### Pause the owner of a fair Java lock

```java
import java.util.concurrent.locks.ReentrantLock;

final class FairLockedCounter {
    private final ReentrantLock lock = new ReentrantLock(true);
    private int value;

    int increment() {
        lock.lock();
        try {
            return ++value;
        } finally {
            lock.unlock();
        }
    }
}
```

Suppose T1 acquires the lock and pauses just before `++value`. T2 arrives and calls `lock()`. Even if T2 gets all the CPU time it wants, it needs T1 to run the `finally` block and unlock. That dependency makes this counter **blocking**.

With `new ReentrantLock(true)`, contended `lock()` calls favor the longest-waiting thread. This addresses starvation among waiters. The scheduler still controls when each thread runs. Also, an untimed `tryLock()` may take a free lock ahead of queued callers, even on a fair lock.

A **test-and-set spinlock** illustrates the same dependency without a `synchronized` block. Each caller repeatedly calls `getAndSet(true)` on a shared `AtomicBoolean` flag. The flag starts at `false`. The caller that sees the old value `false` owns the lock and clears the flag on release. Pause that owner and the other callers can keep executing the loop forever. Spinning changes how they wait. They still need the owner to unlock.

## 3. Who finishes without a lock holder?

Imagine T1 pauses halfway through an update. In a **non-blocking** algorithm, that pause alone cannot prevent all other callers from finishing. The three guarantees differ in what they promise when callers compete.

- **Obstruction-free.** T1 must finish if it runs alone long enough. While T1 and T2 compete, each can invalidate the other's attempt and make both retry forever.
- **Lock-free.** As long as callers keep taking steps, the system keeps completing calls. T2 can finish one call after another while T1 keeps retrying its first.
- **Wait-free.** T1's call must finish in finitely many of **its own steps**, even if T2 starts a new call between every two steps T1 takes. Each continuing caller gets that same guarantee.

Follow T1 across the three rows. Red boxes are retries and green boxes are completions. The bottom row shows what Herlihy calls **bounded wait-freedom**. For fixed parameters such as the number of threads, one upper limit on a caller's steps covers every allowed execution.

![concurrency-progress-guarantees-timeline.svg](images/concurrency-progress-guarantees-timeline.svg)

In the top row, **backoff** means waiting a while before retrying. A random delay can give T1 enough time alone to finish. That makes repeated collisions less likely. To claim lock-freedom, the algorithm must also guarantee a completion if callers keep taking steps and colliding. Adding a delay alone gives no such guarantee.

For a small wait-free example, consider reading the counter in a model where one atomic read takes one step. A caller reads the value once and returns it. A concurrent increment may change *which number* the caller sees, but it never sends the reader back to try again. Even a one-step read can take a long time on the clock if the scheduler pauses the reader. More complex wait-free algorithms can use **helping**, where a thread publishes a pending update so another thread can finish it on its behalf.

## 4. Why the Java counter retries

Java's `AtomicInteger.compareAndSet(expected, update)` compares the current value with `expected` and writes `update` if they match. The comparison and conditional write happen as one **atomic** action. This operation is often called **CAS** (compare-and-set).

```java
import java.util.concurrent.atomic.AtomicInteger;

final class CasCounter {
    private final AtomicInteger value = new AtomicInteger();

    int increment() {
        for (;;) {
            int current = value.get();
            int next = current + 1;
            if (value.compareAndSet(current, next)) {
                return next;
            }
        }
    }
}
```

Suppose the counter is at `7` and two threads each call `increment()` once.

| T1 | T2 | Shared count |
|---|---|---|
| Reads `7` and computes `8`. | Reads `7` and computes `8`. | `7` |
| Pauses before its CAS. | Changes `7` to `8` and returns `8`. | `8` |
| Tries to change `7` to `8`. The expected value no longer matches, so CAS returns `false`. | | `8` |
| Reads again, changes `8` to `9`, and returns `9`. | | `9` |

The successful CAS is the **linearization point** of each increment, the instant when that call takes effect. Both threads read `7`, yet their increments take effect in order, first `7 → 8` and then `8 → 9`. To reason about progress, look at the attempts that fail.

**Why is this increment lock-free?** Assume a fixed set of threads and that each atomic read and CAS finishes in finitely many of its caller's steps. Only this method writes the counter. A failed `compareAndSet` therefore means another call changed it after the read. That winner has only its return left. Repeated losses require repeated successful increments. If all competitors pause, the remaining caller can retry with the current value and finish.

**Could T1 lose forever?** Yes. In the last row, let T2 complete a fresh increment between T1's read and CAS, and repeat that schedule on every retry. T1 keeps running, yet its call never returns. That rules out wait-freedom for this loop. The argument depends on the whole method and on what a failed CAS means for *this counter*. An atomic variable by itself makes no such promise for the code around it.

## 5. Explaining the guarantee in an interview

### How the guarantees relate

| Guarantee | Whose call must finish? | Under what conditions? |
|---|---|---|
| **Deadlock-free** | Some pending lock request succeeds. | Runnable threads keep getting turns and owners eventually release. |
| **Starvation-free** | Every persistent lock request succeeds. | Runnable threads keep getting turns and owners eventually release. |
| **Obstruction-free** | The caller running alone finishes. | It gets enough consecutive steps in isolation. |
| **Lock-free** | Some pending call finishes. | Callers keep taking steps, even if others stop or compete. |
| **Wait-free** | Each continuing caller finishes in finitely many of its own steps. | That caller keeps taking steps, however the others behave. |

Under the lock assumptions, **starvation-free ⇒ deadlock-free** because serving every waiter serves someone. To connect the two groups, compare the **same operation** under fair scheduling, where every runnable caller keeps getting turns.

- **Lock-free ⇒ deadlock-free.** If some call must finish even when another thread stops, some call must also finish when all threads keep running.
- **Wait-free ⇒ starvation-free.** If each continuing caller finishes in its own steps, fair scheduling gives every pending caller the steps it needs.

A paused lock owner shows why neither arrow reverses. Even a starvation-free lock can stall behind its owner. A lock-free counter survives that pause yet can starve one caller. Neither of these last two guarantees implies the other.

Within the non-blocking group, read the nested boxes from the inside out. If **every** continuing call must finish, **some** call must finish. If just one caller is left running, the only call that can provide that progress is its own. This gives **wait-free ⇒ lock-free ⇒ obstruction-free** for the same operations and assumptions.

![concurrency-progress-guarantees-hierarchy.svg](images/concurrency-progress-guarantees-hierarchy.svg)

### A short answer to “Is this counter wait-free?”

> The CAS counter is lock-free under the assumption that its atomic operations finish. Every failed attempt means another caller updated the counter. One unlucky caller can lose on every retry, so its own call has no guarantee of finishing.

For a follow-up, name the exact method and what counts as a successful result. Capping this loop at three tries would let a method like `tryIncrement()` return failure. A caller promised an increment would still be owed one. Likewise, Java documents a non-blocking queue algorithm for `ConcurrentLinkedQueue`. A wrapper that waits for a lock before calling `offer()` can still get stuck behind the lock's owner.

### Why not always use lock-free code?

A progress guarantee tells you who eventually finishes. **Throughput** counts how many calls finish per second. A lock can be simpler to reason about when several fields must change together, and it can be faster on workloads where competing updates repeatedly redo work. Helping in a wait-free design also costs work. A caller may need to publish its request, check for pending requests, and finish another caller's update.

Even two policies for the same Java lock illustrate the trade-off. With many threads competing, a fair `ReentrantLock` can complete far fewer operations per second than the default nonfair lock, even as waiting times become more predictable. Choose the progress guarantee the application needs, then measure throughput on its workload.

## Check your understanding

1. Two threads each increment a plain counter once. Both calls return, but the count goes from 0 to 1. What went wrong?

   <details>
   <summary>Answer</summary>

   Both threads could read 0 and write 1. One update was lost. This is a safety failure even though both calls made progress.

   </details>

2. T2 and T3 repeatedly acquire and release a lock. T1 keeps trying and can lose forever. Which lock guarantee allows that? How would a FIFO lock change T1's fate?

   <details>
   <summary>Answer</summary>

   Deadlock-freedom allows T1 to starve while other requests succeed. With FIFO admission, later requests stay behind T1. If threads keep running and each owner releases, T1 eventually acquires the lock.

   </details>

3. T1 holds A and waits for B. T2 holds B and waits for A. Can fair locks break the cycle? If both callers release and retry on failure, is either update guaranteed to finish?

   <details>
   <summary>Answer</summary>

   Fairness helps choose a waiter only when a lock becomes available. With blocking acquisition, neither owner can reach its release. With release-and-retry, both callers can repeatedly pick up their first locks, miss their second locks, and start over. That execution is a livelock.

   </details>

4. Two callers can keep making each other restart forever. Either finishes if the other pauses. Which guarantee holds? Would adding a random delay before each retry establish lock-freedom?

   <details>
   <summary>Answer</summary>

   Obstruction-freedom. Each caller can finish in isolation. Random backoff can create that opportunity more often, but lock-freedom needs a reason that continued retries must produce a completed call.

   </details>

5. A method needs at most twelve of its own steps on every call, whatever other threads do. Can a caller still take a second to return?

   <details>
   <summary>Answer</summary>

   Yes. The step limit establishes bounded wait-freedom. The scheduler could pause the caller for a second between its first and second steps.

   </details>

6. In the CAS counter, T1 has just read 7. How can T2 keep making T1 retry? Would repeated failures to acquire a spinlock tell you the same thing about T2?

   <details>
   <summary>Answer</summary>

   T2 can change 7 to 8 before T1 compares, then complete another increment between every later read and CAS by T1. Each failed CAS shows the count changed. At a spinlock, T1 can see the same held flag on every retry while T2 stays paused. Those retries give no evidence that T2 completed any work.

   </details>

7. An interviewer asks which guarantees more, a starvation-free lock or a lock-free counter. What two executions would you use to answer?

   <details>
   <summary>Answer</summary>

   First pause the lock owner. Everyone waiting for that lock needs the owner to resume, while another counter caller can finish on its own. Then let two counter callers compete indefinitely. One can lose every update race, while a persistent lock request eventually succeeds if owners release and runnable threads keep getting turns. Each guarantee answers a different question.

   </details>

8. A wait-free update completes fewer operations per second than an update protected by a lock. Is either implementation breaking its promise?

   <details>
   <summary>Answer</summary>

   No. Each wait-free call can finish in finitely many steps while doing extra work to help other callers. The lock can have higher throughput on that workload and still depend on its owner releasing it.

   </details>

# Sources

- [Liang, Hoffmann, Feng and Shao — *Characterizing Progress Properties of Concurrent Objects via Contextual Refinements*, §2 and Figures 1–2](https://www.cs.cmu.edu/~janh/assets/pdf/LiangHFZ13.pdf)
- [Herlihy and Shavit — *On the Nature of Progress*, Figure 1 on who progresses and which scheduling conditions each guarantee needs](https://dspace.mit.edu/entities/publication/e3918692-90fd-41ab-8d7f-c225eceeabb1)
- [Herlihy, Luchangco and Moir — *Obstruction-Free Synchronization*, §1](https://cs.brown.edu/people/mph/HerlihyLM03/main.pdf)
- [Herlihy — *Wait-Free Synchronization*, §2 on finite steps and bounded wait-freedom, §4 on helping](https://cs.brown.edu/people/mph/Herlihy91/p124-herlihy.pdf)
- [Ben-David, Blelloch and Wei — *Lock-Free Locks Revisited*, comparison of blocking and lock-free implementations](https://www.cs.cmu.edu/~blelloch/papers/3503221.3508433.pdf)
- [Oracle Java Tutorials — Thread Interference](https://docs.oracle.com/javase/tutorial/essential/concurrency/interfere.html), [Deadlock](https://docs.oracle.com/javase/tutorial/essential/concurrency/deadlock.html), and [Starvation and Livelock](https://docs.oracle.com/javase/tutorial/essential/concurrency/starvelive.html)
- [Java SE 26 API — ReentrantLock, fairness and untimed tryLock()](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)
- [Java SE 26 API — AtomicBoolean.getAndSet(boolean)](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/atomic/AtomicBoolean.html#getAndSet(boolean))
- [Java SE 26 API — AtomicInteger.compareAndSet(int, int)](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html#compareAndSet(int,int))
- [Java SE 26 API — ConcurrentLinkedQueue](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ConcurrentLinkedQueue.html)

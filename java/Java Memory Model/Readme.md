# Java Memory Model

<sub>[Back to Java](../Readme.md#content)</sub>

The **Java Memory Model (JMM)** defines which writes a thread may see when it reads a shared variable. Suppose one thread writes a message and then raises a flag. If another thread sees the flag, can it safely read the message? With an ordinary flag it can still see old data. With a correctly placed `volatile` flag, Java guarantees it sees the message.

That example answers a question about **visibility**. A shared counter raises a different question. Even if two threads can see each other's writes, how do you make sure both increments count?

1. [Java Memory Model vs. Java Memory Structure](#1-java-memory-model-vs-java-memory-structure)
2. [All JMM concepts in a single example](#2-all-jmm-concepts-in-a-single-example)
3. [How to find a happens-before guarantee](#3-how-to-find-a-happens-before-guarantee)
4. [Why two increments can add up to one](#4-why-two-increments-can-add-up-to-one)
5. [How to share a newly built object](#5-how-to-share-a-newly-built-object)
6. [Library and runtime follow-ups](#6-library-and-runtime-follow-ups)

## 1. Java Memory Model vs. Java Memory Structure

The **Java Memory Model** describes allowed behavior; **Java Memory Structure** describes the runtime areas of the **Java Virtual Machine (JVM)**.

Suppose two threads call a method that takes a `message` parameter. Each call has its own parameter, but both can hold a reference to the **same object**. If one thread changes that object's `data` field, the other can read the field through its own reference. Threads can also share elements of the same array or access a class's static fields.

The diagram pairs two interview questions. *Where does data live?* The right panel shows the **memory structure** of the **Java Virtual Machine (JVM)**. Objects live on the shared heap, and each thread has a private stack for its method calls. Garbage collection reclaims heap storage. *Which value can a reader see?* In the left panel, both threads already have access to the same field. The **Java Memory Model** tells us which writes the reader may observe.

![jmm-model-vs-structure.svg](images/jmm-model-vs-structure.svg)

## 2. All JMM concepts in a single example

| Concept | What it means | In the message example |
| --- | --- | --- |
| **Visibility** | Which written value another thread can see. | Once the reader sees `ready == true`, it must read `42` from `data`. |
| **Ordering** | Which actions Java guarantees come before others. | The writer stores `42` before setting the volatile flag. The reader checks that flag before reading `data`. |
| **Atomicity** | Whether an operation takes effect in one indivisible step. | Each assignment is atomic on its own. The reader can still run between the two assignments in `publish()`. |

Both threads use one `Message` created before either thread starts. One writer calls `publish()` once. One reader calls `readIfReady()` once. They use only the code shown to coordinate. Initially, `data` is `0` and `ready` is `false`. What values can the reader return?

```java
final class Message {
    private int data;
    private volatile boolean ready;

    void publish() {
        data = 42;
        ready = true;
    }

    int readIfReady() {
        if (ready) {
            return data;
        }
        return -1;
    }
}
```

### Visibility

Visibility is about which value another thread can see. Look at `return data`. Could it read the initial `0`? To reach that line, the reader must already have seen `ready == true`. Java then guarantees it sees the writer's `42`. If the reader sees `false`, it skips `data` and returns `-1` immediately. **The only possible return values are `-1` and `42`.**

### Ordering

Ordering explains *why seeing the flag tells us something about a different field*. Follow the arrows from `data = 42` to `return data`. Within each thread, the arrows follow **program order**. The writer stores the data before setting the flag. The reader checks the flag before reading the data. The arrow between threads comes from the writer setting the **same volatile flag** that the reader sees as `true`.

![jmm-message-handoff.svg](images/jmm-message-handoff.svg)

Together, the three arrows form a **happens-before** chain. Each arrow gives an ordering guarantee, and the guarantees carry through the chain. This property is called **transitivity**. It makes the writer's earlier `data = 42` visible to the reader, even though `data` is plain. If the writer swapped its two lines, the reader could see `true` and read `0` before the writer had stored `42`.

**Keep the original order but remove `volatile`**, and the arrow between threads disappears. The reader can see the writer's `true` and still read the initial `0` from `data`. The two ordinary accesses to `ready` form a **data race**. They are in different threads, they access the same variable, at least one writes, and neither happens-before the other. Replacing the single check with a loop can leave the reader waiting forever. Adding `Thread.sleep()` to the loop creates no visibility guarantee.

### Atomicity

An operation is **atomic** if it takes effect as one indivisible step. A read of the `int` field `data` always gets a whole value, even when the field is plain. Does that make all of `publish()` atomic? Suppose the writer pauses after `data = 42` but before `ready = true`. The reader can run its entire method in that gap, see `false`, and return `-1`. Each assignment is atomic on its own, and the gap between them is enough for another thread to act.

## 3. How to find a happens-before guarantee

Start at the write whose value you need and trace a path to the read. When the path leaves one thread, name the Java operation that connects it to the other. The sending end of a synchronization pair is often called a **release** and the receiving end an **acquire**.

| Mechanism | Where the guarantee comes from |
| --- | --- |
| `volatile` | A write to a volatile variable happens-before each subsequent read of that same variable. Two objects' instance fields are distinct variables, even if both are named `ready`. |
| `synchronized` | Leaving a synchronized block releases its **monitor**, the lock associated with the object. The next thread to acquire that monitor can see the writes made before the release. |
| `start()` | Work done by the caller before it starts a thread is visible to the started thread. |
| `join()` | A thread's work is visible to a caller after the caller detects that thread's termination. A normal return from untimed `join()` on a started thread supplies that guarantee. |

“Subsequent” for locks and volatile accesses refers to Java's order for synchronization actions in that execution. A clock reading or a delay alone supplies no such connection.

For example, can a worker return a result through an ordinary field? This program prints `42` whenever `join()` returns normally. The worker is the only writer, and the main thread reads after detecting its termination.

```java
final class WorkerResult {
    private int answer;

    public static void main(String[] args) throws InterruptedException {
        WorkerResult result = new WorkerResult();
        Thread worker = new Thread(() -> result.answer = 42);
        worker.start();
        worker.join();
        System.out.println(result.answer);
    }
}
```

Reading immediately after `start()` would allow `0`. The start guarantee points **from the caller to the worker**. To get the result back, the caller needs the guarantee in the other direction. A timed `join(10)` can return while the worker is still running.

## 4. Why two increments can add up to one

Suppose `count` is a `volatile int` starting at `0`. Two threads each execute `count++` once. An individual `int` read or write is atomic. An increment reads the old value, adds one, and writes the result. Here is one legal order, read from top to bottom.

| Thread A | Thread B | Shared count |
| --- | --- | --- |
| Reads `0` | | `0` |
| | Reads `0` | `0` |
| Writes `1` | | `1` |
| | Writes `1` | `1` |

With the plain flag in section 2, a data race can let the reader miss a write. The volatile counter has no such data race. Both reads see the latest value in synchronization order, which is still `0` because neither thread has written `1` yet. Both then write `1`, so **one increment is lost**. If the first increment finishes before the second read, the result is `2`. This dependence on how the two increments interleave is a **race condition**.

Imagine protecting each read and each write separately with the same lock. Both threads could still finish reading `0` before either locks again to write `1`. To count both increments, the read, add, and write must take effect as one operation.

| What must be guaranteed? | A tool that fits |
| --- | --- |
| Readers can tell that a writer has finished preparing a message | Write a `volatile` flag after preparing the data. Read the flag before using the data. |
| Each increment of one counter counts exactly once | Use `AtomicInteger.incrementAndGet()`. Separate calls such as `counter.set(counter.get() + 1)` recreate the gap. |
| A check and an update, or changes to several fields, belong together | Put the whole operation under `synchronized` and use the same monitor for all accesses to the protected state. Only one thread can hold that monitor at a time. |

The counter trace also explains **sequential consistency**. Imagine listing all the individual reads and writes in one order that preserves each thread's program order. Every read sees the last write to its variable on that list. A program is **correctly synchronized** if every sequentially consistent execution is free of data races. Java then guarantees that every execution appears sequentially consistent. The table shows how even that guarantee leaves room for a lost increment.

## 5. How to share a newly built object

**Safe publication** means another thread can obtain an object and see the writes that prepared it. Suppose we want a box to keep the first non-null value offered to it. A reader should see an empty box or a fully prepared object. Two writers must also agree on a single winner.

```java
final class VolatileBox<T> {
    private volatile T value;

    synchronized void set(T next) {
        if (value == null) {
            value = next;
        }
    }

    T get() {
        return value;
    }
}
```

Assume the threads share one box before the calls begin and offer only non-null objects. The synchronized instance method locks **this box**. The first writer to find the box empty stores its value while holding the lock. A second writer can check only after the first releases the lock. Without the lock, both could see `null` and the second could overwrite the first.

The getter uses a different guarantee. Suppose the winning writer sets an ordinary `int` field, `payload.answer = 42`, before calling `set(payload)`. Storing the reference in the volatile `value` field publishes that earlier write. A reader whose `get()` returns the payload must see `42` when it reads `answer`, assuming nobody changes it afterward. A getter that runs early can still return `null`.

**Why not synchronize both methods?** That works even with a plain `value` field, but only one caller at a time can hold the box's monitor. Two readers calling a synchronized getter would have to take turns. A box filled once may be read many times. Reading the volatile reference lets getters run concurrently without acquiring the monitor. How much that helps depends on how often callers would otherwise wait for the lock.

If only the setter synchronizes and `value` is plain, a reader may keep getting `null`. It may also get the payload and still see the default `0` in `answer`. Seeing the reference alone gives the reader no guarantee about that earlier field write. Reading an unrelated volatile field in the getter would leave the same gap.

### What a final field guarantees

Suppose a server configuration has a `final int port` field and its constructor assigns `this.port = port`. You construct it with `8080` and let the constructor finish before another thread can get a reference to the object. Any thread that then obtains the configuration sees `8080` in that field. This special initialization rule applies even if an ordinary shared reference was used to pass the object. The rule alone cannot make a reader pick up that reference.

For example, a constructor that registers `this` as a listener before assigning `port` lets the object **escape**. Another thread could invoke the listener immediately and read the default `0`. Registering the listener after construction avoids that early access.

A `final int[] ports` fixes which array the field refers to. Its initialization guarantee also covers the array contents prepared during construction. If a thread **later** changes `ports[0]`, readers need a separate handoff for that change. The same limit applies to later mutations of the payload in the box.

## 6. Library and runtime follow-ups

Several library operations already provide the handoff you need. Look for the operation performed by **each** thread.

| How the work crosses threads | What becomes visible |
| --- | --- |
| A producer puts a message into a concurrent queue and a consumer takes that element | The consumer can see the producer's writes made before insertion. |
| A caller submits work to an executor and retrieves its result with `Future.get()` | Actions before submission are visible to the task. Task actions are visible to the caller after it retrieves the result. |
| One thread releases a `ReentrantLock` and another acquires the same lock | A successful handoff gives the same visibility guarantee as the corresponding monitor operations. |

**What if the interviewer asks about CPU caches?** Read the diagram from the Java program on the left to the values its threads can observe on the right. Seeing `42` in a thousand runs shows one possible outcome. To rule out `0` when the message flag is set, point to the happens-before chain.

![jmm-legal-behavior-model.svg](images/jmm-legal-behavior-model.svg)

The outer box represents the JMM rules that constrain those observed values. A JVM can satisfy happens-before without a runtime check on each access or a flush to main memory. The compiler and processor may keep values in registers or caches and execute instructions in a different order, provided the program can observe only results the rules allow.

**Do virtual threads change the answer?** Virtual threads and platform threads follow the same JMM. A lost increment remains possible with either kind of thread.

**Is every individual field access atomic?** Reads and writes of references and `int` fields are atomic. Java allows an implementation to split an ordinary `long` or `double` access into two halves. Declaring that field `volatile` guarantees an indivisible read or write. An increment still takes multiple operations.

**Who uses `VarHandle`?** Java 9 introduced variable handles. They are mainly useful to authors of concurrent libraries who need to choose the memory guarantees of each access. For example, `get()` performs a plain read even on a field declared `volatile`. A `setRelease()` write paired with a `getAcquire()` read that sees it can publish earlier writes. A library can implement a counter with the handle's atomic `getAndAdd`. In application code, prefer a higher-level operation that already gives the guarantee you need, such as `AtomicInteger.incrementAndGet()`.

## Check your understanding

1. In an interview, how would you explain the Java Memory Model in two sentences?

   <details>
   <summary>Answer</summary>

   The JMM tells us which writes a thread is allowed to see when it reads a shared variable. For a one-time message, the writer stores the data and then sets a volatile flag, so a reader that sees the flag set is guaranteed to see the prepared data.

   </details>

2. Two threads receive the same array as a parameter. Each has its own local parameter. Can the threads still race?

   <details>
   <summary>Answer</summary>

   Yes. Both parameters refer to the same array. If the threads access the same element, at least one writes, and no happens-before rule orders the accesses, there is a data race.

   </details>

3. How can the reader return `-1` after the writer has stored `42`? If the writer swaps its two assignments, what additional result becomes possible?

   <details>
   <summary>Answer</summary>

   In the original order, the reader can run between the two writes. It sees `false` and returns `-1` without reading `data`. With the lines reversed, the reader can see `true` and return `0` before the writer stores `42`. Only writes that precede the volatile flag write are published by it.

   </details>

4. A colleague replaces the worker's `join()` with a one-second sleep because the task usually finishes in a millisecond. Is `42` still guaranteed?

   <details>
   <summary>Answer</summary>

   No. Sleep neither detects worker termination nor establishes visibility of its write. Returning from `join()` after the started worker terminates gives both guarantees.

   </details>

5. Two threads increment a counter once each. How could both increments finish with a count of `1`, and how would you fix it?

   <details>
   <summary>Answer</summary>

   Both can read `0` before either writes, then each writes `1`. Making the counter volatile still permits that order. Use one atomic increment or hold the same lock across each complete increment.

   </details>

6. Could two volatile fields keep a balance and its transaction count consistent for a reader?

   <details>
   <summary>Answer</summary>

   Two independent writes leave a gap in which the reader can see the new balance with the old count. Guard both the paired update and the paired read with the same lock so the reader observes one complete state.

   </details>

7. In the first-value box, what breaks if you remove `synchronized` from the setter? What breaks if you keep the lock but make the reference plain?

   <details>
   <summary>Answer</summary>

   Removing the lock lets two setters both claim an empty box. With a plain reference and an unlocked getter, a reader can miss the object entirely or see it while `answer` still reads as `0`.

   </details>

8. A constructor fills an array held in a final field. A reader obtains the properly constructed object. Can the writer later change array elements and rely on `final` to publish those edits?

   <details>
   <summary>Answer</summary>

   No. The reader gets the construction-time guarantee. A later element write needs its own synchronization if another thread reads it.

   </details>

9. A virtual thread fills a message and puts it into a concurrent queue. Another thread removes that message. Which operation makes its contents visible?

   <details>
   <summary>Answer</summary>

   Preparing the message precedes insertion. Removing that same element gives the consumer the queue's memory-consistency guarantee. The type of thread used on either side makes no difference.

   </details>

# Sources

- [Java Language Specification §17.3–17.4 — Sleep, shared variables, program order, and happens-before](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.3)
- [Java Language Specification §17.4.5 — Data races and the definition of a correctly synchronized program](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5)
- [JSR-133 expert group discussion — Volatile synchronization order and the intended scope of data races](https://www.cs.umd.edu/~pugh/java/memoryModel/archive/2478.html)
- [Java Language Specification §17.5 — Final-field initialization and referenced objects](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.5)
- [Java Language Specification §17.7 — Atomic accesses and the special case of long and double](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.7)
- [Java Virtual Machine Specification §2.5 — Runtime data areas](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5)
- [Thread API — Waiting for termination with join](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html#join(long))
- [AtomicInteger API — Atomic increments and other operations](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html#incrementAndGet())
- [Java concurrency package — Memory-consistency properties of queues, executors, futures, and locks](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html#MemoryVisibility)
- [Lock API — Memory synchronization](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Lock.html)
- [VarHandle API — Access modes and their ordering guarantees](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/invoke/VarHandle.html)
- [What's New in Oracle JDK 9 — Variable Handles (JEP 193)](https://docs.oracle.com/javase/9/whatsnew/toc.htm)
- [OpenJDK Project Loom — Virtual threads and memory consistency](https://cr.openjdk.org/~rpressler/loom/loom/sol1_part1.html)
- [Aleksey Shipilëv, Java Memory Model Pragmatics — The first-value box exercise](https://shipilev.net/blog/2014/jmm-pragmatics/#_happens_before_test_your_understanding)

# Concurrency. ReentrantLock

<sub>[Back to Java](../Readme.md#content)</sub>

**`ReentrantLock` was introduced in Java 5 (JDK 1.5) as part of JSR 166.**

A `ReentrantLock` lets one thread at a time work on shared data. The thread that acquires the lock **owns** it. *Reentrant* means the owner can acquire the same lock again, for example when one method calls another. Each successful acquisition needs a matching `unlock()`. Choose it when a caller needs a time limit or an interruptible wait to acquire the lock, a fairness policy that favors long-waiting threads, or separate groups waiting for different conditions under one lock.

Think of two entrance gates counting visitors. Their shared counter shows why a lock matters. A queue with room for one item shows why a thread might need to give up a lock and wait.

1. [How two gates lose a visitor](#1-how-two-gates-lose-a-visitor)
2. [What happens when the owner locks twice](#2-what-happens-when-the-owner-locks-twice)
3. [What the next owner can see](#3-what-the-next-owner-can-see)
4. [How long to wait for a busy lock](#4-how-long-to-wait-for-a-busy-lock)
5. [How a consumer waits for an item](#5-how-a-consumer-waits-for-an-item)
6. [Choosing between `synchronized` and `ReentrantLock`](#6-choosing-between-synchronized-and-reentrantlock)

## 1. How two gates lose a visitor

Each gate runs on its own thread. Both share a counter at `41`. Each calls `value++` for one visitor. That expression reads the value, adds one, then writes the result. If both threads read `41` before either writes, both write `42`. Two visitors entered, but the count rose by one.

Give both gates the same `LockedCounter`. Its **critical section** is the part of the code that accesses `value` while holding the lock. The second gate must wait for the first to finish. Now it reads `42` and writes `43`.

```java
import java.util.concurrent.locks.ReentrantLock;

public final class LockedCounter {
    private final ReentrantLock lock = new ReentrantLock();
    private int value;

    public void increment() {
        lock.lock();
        try {
            value++;
        } finally {
            lock.unlock();
        }
    }

    public int get() {
        lock.lock();
        try {
            return value;
        } finally {
            lock.unlock();
        }
    }
}
```

The lock is a field so every call on this counter uses the **same lock**. Creating a lock inside `increment()` would give each caller a different lock. The display's `get()` method also acquires the lock. A getter that simply returned `value` could read it while a gate was updating it.

**Acquire immediately before `try`, then release in `finally`.** Once acquisition succeeds, returning from the protected code or throwing an exception runs the cleanup. Forgetting `unlock()` can leave other threads waiting indefinitely. Releasing the lock after an exception still leaves any changes the method already made.

Why put acquisition outside `try`? Suppose a thread that has no hold calls `lockInterruptibly()` *inside* `try`. If it gets interrupted before acquiring the lock, that call throws `InterruptedException`. The unconditional `unlock()` in `finally` then throws `IllegalMonitorStateException` because only the owner can unlock. That second exception hides the original interruption. Acquiring before `try` lets the original exception reach the caller.

## 2. What happens when the owner locks twice

Suppose a gate records a pair of visitors and the display should show either the old total or the total for both. Add this method to `LockedCounter` so it holds the lock across both increments.

```java
public void incrementTwice() {
    lock.lock();
    try {
        increment();
        increment();
    } finally {
        lock.unlock();
    }
}
```

The **hold count** is the number of times the owner still needs to call `unlock()`. In the diagram, thread B has called `lock()` and is waiting for A. Follow A across the bottom row. The outer call takes the count to one, the inner call takes it to two, and the inner `unlock()` leaves it at one. **The lock becomes free only when the hold count reaches zero.** Until A makes that final release, B stays inside `lock()`.

![reentrantlock-ownership.svg](images/reentrantlock-ownership.svg)

In `incrementTwice()`, the second call to `increment()` repeats the inner pair while A still holds the outer lock. The display's `get()` uses the same lock, so it can read the total only before or after the *whole pair*. This is **mutual exclusion**. Another thread cannot enter its critical section halfway through the update.

Reentrancy only helps a thread reacquire a lock it already owns. If A holds lock X and waits for Y while B holds Y and waits for X, neither can proceed. This is a **deadlock**. When both paths need both locks, making them acquire X before Y prevents that cycle.

## 3. What the next owner can see

Suppose gate A writes `42` and fully releases the lock. The display thread B then acquires that same lock and reads `value`. If nobody has changed the count in between, **B must see `42`**, even though `value` is an ordinary `int`.

Java calls this ordering **happens-before**. Follow the arrows from A's write, through the full release and later acquisition of lock `L`, to B's read. The lock makes A's earlier writes visible to B.

![reentrantlock-happens-before.svg](images/reentrantlock-happens-before.svg)

Every access to `value` already uses this lock, so the field needs no `volatile` modifier. If the gates used only `volatile`, each individual read and write would have visibility guarantees. Two increments could still overlap and both write `42`.

## 4. How long to wait for a busy lock

When threads compete for the same lock, there is **contention**. Choose the acquisition method by deciding what the caller should do while another thread owns it. An **interrupt** is a request for a thread to respond, often by cancelling its work.

| What the caller needs | Method | Outcome |
| --- | --- | --- |
| Wait until it can proceed | `lock()` | Returns with the lock. An interrupt does not cancel this wait. |
| Allow cancellation while waiting | `lockInterruptibly()` | Acquires the lock or throws `InterruptedException`. |
| Do something else immediately if busy | `tryLock()` | Returns `true` on acquisition or `false` if busy. |
| Give up after a time limit | `tryLock(timeout, unit)` | Returns `true` on acquisition, `false` on timeout, or throws `InterruptedException`. |

Suppose the display can keep its last reading if the counter is busy for 50 milliseconds. It passes that reading to this additional method of `LockedCounter`. The method uses `TimeUnit` from `java.util.concurrent`.

```java
public int readForDisplay(int lastReading) throws InterruptedException {
    if (!lock.tryLock(50, TimeUnit.MILLISECONDS)) {
        return lastReading;
    }
    try {
        return value;
    } finally {
        lock.unlock();
    }
}
```

Only a successful attempt reaches `finally`. After `false`, the caller has gained neither ownership nor a guarantee that it can see the latest `value`. Checking `isLocked()` first would only give a snapshot. Another thread could acquire the lock immediately after that check.

`tryLock()` also gives a thread a way out of the two-lock deadlock. Suppose A has acquired X for an operation that needs both X and Y. If `tryLock()` on Y returns `false`, A can abandon the attempt and release X in `finally`. That frees X for B to finish its work. If an attempt needs several locks, release each hold acquired for that attempt before returning or retrying.

The timeout covers the wait to acquire the lock. Work done after acquisition can take longer. An interrupt at entry or during interruptible acquisition can produce `InterruptedException` and clear the interrupt flag. This method lets the caller handle it. A task that must catch the exception can restore the flag with `Thread.currentThread().interrupt()` before returning.

### Which waiting thread gets a turn?

The default `new ReentrantLock()` promises no particular order. Under contention, `new ReentrantLock(true)` favors the longest-waiting thread. Fairness can reduce the number of operations completed per second, and thread scheduling still affects when each thread runs.

**Untimed `tryLock()` can jump the queue.** A newcomer can take an available fair lock even if another thread has been waiting. The timed form honors the fairness policy, including `tryLock(0, TimeUnit.SECONDS)` for an immediate, interruptible attempt.

## 5. How a consumer waits for an item

A consumer acquires a lock and finds a one-item slot empty. If it kept the lock while waiting, the producer could never put anything in. A `Condition`, created with `lock.newCondition()`, gives threads a place to wait. The **predicate** is the true-or-false test the program checks under the lock. For a consumer, it is `item != null`.

Read the diagram downward. Consumer A calls `await()` while holding the lock. This releases the lock and starts waiting as one operation, so producer B can enter. B stores an item and calls `signal()`. **B still owns the lock at that point.** A can return from `await()` only after reacquiring the lock, with its previous hold count restored.

![reentrantlock-condition.svg](images/reentrantlock-condition.svg)

`await()` releases only the lock associated with `notEmpty`. If A also holds a second lock, it keeps that lock while it waits. If B needs that second lock to put an item in the slot, the threads can deadlock. A is waiting for an item that B cannot supply.

The slot has two reasons to wait. Consumers wait on `notEmpty`, and producers wait on `notFull`. Both groups use the same lock to inspect and change `item`. Start with `take()` and follow what lets its `while` loop finish.

```java
import java.util.Objects;
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public final class SingleSlot<T> {
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notEmpty = lock.newCondition();
    private final Condition notFull = lock.newCondition();
    private T item; // null means the slot is empty

    public T take() throws InterruptedException {
        lock.lockInterruptibly();
        try {
            while (item == null) {
                notEmpty.await();
            }
            T result = item;
            item = null;
            notFull.signal();
            return result;
        } finally {
            lock.unlock();
        }
    }

    public void put(T next) throws InterruptedException {
        Objects.requireNonNull(next);
        lock.lockInterruptibly();
        try {
            while (item != null) {
                notFull.await();
            }
            item = next;
            notEmpty.signal();
        } finally {
            lock.unlock();
        }
    }
}
```

**What if the producer signals first?** `notEmpty.signal()` wakes a current waiter if there is one. No signal is saved for a future waiter. If `put()` finishes before `take()` starts, the item is already there and the consumer skips the wait. If the consumer finds the slot empty, it must keep the same lock from the predicate check through the call to `await()`. Otherwise the producer could fill the slot and signal in the gap, and the consumer could then wait with an item already available. `await()` closes that gap by releasing the lock and starting the wait as one operation.

**Why `while`?** A signal gives a consumer another chance to check. A different consumer might take the item before the signalled one reacquires the lock. A wait can also end without a signal, a **spurious wakeup**. The loop handles both cases.

One item enables one consumer, so `put()` signals one waiter on `notEmpty`. `signalAll()` wakes all waiters on that condition to recheck in turn. Both waiting and signalling require ownership of the associated `ReentrantLock`. For a standard bounded queue, `ArrayBlockingQueue` already implements blocking `put` and `take`.

## 6. Choosing between `synchronized` and `ReentrantLock`

**How would you explain the choice in an interview?**

> Both give me one owner at a time, let that owner enter again, and make writes visible to the next owner. For a simple counter I'd use `synchronized` because Java releases the lock when the block exits. If the display needs to stop waiting after 50 milliseconds, I'd use a `ReentrantLock`. Its timed `tryLock` lets me keep the previous reading on timeout. If I acquire it, I release it in `finally`.

Choose the lock for the behavior you need. Performance depends on the workload and the JDK. If speed is the reason for switching, measure both with the contention you expect on the JDK you deploy.

Every Java object has a built-in lock called a **monitor**. Its **wait set** contains the threads waiting because they called `wait()` on that object. A thread blocked trying to enter `synchronized` is still trying to acquire the monitor. It joins the wait set only if it later owns the monitor and calls `wait()`.

| Requirement | `synchronized` | `ReentrantLock` |
| --- | --- | --- |
| Release when a block returns or throws | Automatic | The owner calls `unlock()` in `finally` |
| Cancel or time out while acquiring | No acquisition timeout or interruptible entry | `lockInterruptibly()` or timed `tryLock` |
| Wait for a change in shared state | One wait set per object, using `wait()` and `notify()` or `notifyAll()` | Multiple `Condition` objects per lock |
| Favor the longest-waiting thread | No configurable policy | Optional fair lock |

**Which lock does `synchronized (lock)` use?** It acquires the `ReentrantLock` object's monitor. `lock.lock()` acquires the explicit lock. Two threads can therefore enter those sections at the same time. Pick one mechanism for all accesses to the shared data.

**What happens if `take()` calls `notEmpty.wait()`?** It compiles because a `Condition` is also a Java object. But `take()` holds only the slot's `ReentrantLock`. Calling `wait()` requires ownership of the `notEmpty` object's own monitor, so the call throws `IllegalMonitorStateException`. Use `notEmpty.await()` to wait on the condition. For code that *does* use a monitor, `Object.wait()` is interruptible even though entering `synchronized` cannot be cancelled by an interrupt.

### Virtual threads and the JDK version

A virtual thread runs on a platform thread called its **carrier**. **Pinning** means the virtual thread cannot detach from its carrier. If it blocks while pinned, that carrier cannot run another virtual thread. In JDK 21–23, blocking inside `synchronized` could tie up the carrier this way. The JDK 21 guide recommended switching frequently used `synchronized` regions to `ReentrantLock` when they enclosed long blocking operations, such as network reads.

**Since JDK 24 (JEP 491), keep `synchronized` when it meets your needs.** A virtual thread can now release its carrier when it blocks inside an ordinary `synchronized` region. Using `synchronized` alone is no longer a reason to switch. Native methods and foreign-function calls can still pin a carrier. With either kind of lock, other threads still have to wait for the owner to release it.

### Memory aid

- **Count the holds.** One owner can enter repeatedly. Another thread can enter when the count reaches zero.
- **Acquire, then enter `try`.** Release each successful hold in `finally`. A failed attempt adds no hold to release.
- **Use the same lock for reads and writes.** A full release makes earlier writes visible to the next thread that acquires it.
- **Wait in a loop.** Check the predicate under the lock. `await()` releases it, `signal()` leaves it with the signaller, and the waiter checks again after reacquiring it.

## Check your understanding

1. Both gates increment a counter that starts at `41`. How can it end at `42`? Would giving each gate its own lock fix it?

   <details>
   <summary>Answer</summary>

   Both can read `41` and write `42`. Separate locks allow that same overlap. With one shared lock around the whole increment, the second gate reads `42` and writes `43`.

   </details>

2. A gate starts at `10` and calls `incrementTwice()`. Could another thread's `get()` return `11` if these are the only operations?

   <details>
   <summary>Answer</summary>

   No. The first inner `unlock()` lowers the gate's hold count from two to one. The outer hold spans both increments, so the getter sees either `10` or `12`.

   </details>

3. A reviewer wants to mark `value` as `volatile` so the display sees the last completed update. What guarantees that already?

   <details>
   <summary>Answer</summary>

   The writer's full release happens-before the reader's later acquisition of the same lock. With every access following that rule, the reader sees the update or a subsequent one.

   </details>

4. A display calls `readForDisplay(41)` while a gate owns the lock. What happens if acquisition times out? What if the waiting thread is interrupted?

   <details>
   <summary>Answer</summary>

   On timeout the method returns the display's previous reading, `41`, without accessing the counter. On interruption it can throw `InterruptedException`. Neither path gained a hold, so neither calls `unlock()`.

   </details>

5. A thread has queued for a fair lock. Can a newcomer acquire it first with `tryLock()`?

   <details>
   <summary>Answer</summary>

   Yes. Untimed `tryLock()` can take the lock as soon as it becomes available. The timed overload respects the fair queue even with a zero timeout.

   </details>

6. A producer stores an item and signals a consumer. Why would replacing the consumer's `while` with `if` be a bug?

   <details>
   <summary>Answer</summary>

   The producer still owns the lock after signalling. Another consumer could take the item before the signalled consumer reacquires it. A spurious wakeup is also possible. Only the check under the reacquired lock establishes that an item is available.

   </details>

7. A teammate changes only `get()` to use `synchronized (lock)`. The gates still use `lock.lock()`. Can the display now read the count halfway through `incrementTwice()`?

   <details>
   <summary>Answer</summary>

   Yes. The display owns the object's monitor while the gate owns the explicit lock. Those are two independent locks. Use the same explicit lock in the getter to keep the two increments together from the display's point of view.

   </details>

8. A service on JDK 21 switched to `ReentrantLock` because its virtual threads frequently blocked on network reads inside `synchronized`. A new service runs on JDK 24 and needs only a simple critical section. Does it need the same change?

   <details>
   <summary>Answer</summary>

   No. On JDK 21 the switch let a blocked virtual thread free its carrier. JDK 24 lets it free the carrier inside an ordinary `synchronized` region as well. The new service can use `synchronized` and get automatic release.

   </details>

# Sources

- [Java Community Process — JSR 166](https://jcp.org/en/jsr/detail?id=166)

  The concurrency utilities introduced in Java 5.

- [Java SE 26 API — ReentrantLock](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)

  Ownership, hold counts, acquisition methods, fair ordering, and the behavior of conditions created by this lock.

- [Java SE 26 API — Lock](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/locks/Lock.html)

  The `try`/`finally` pattern, visibility after release and acquisition, and the distinction between an explicit lock and its object's monitor.

- [Java SE 26 API — Condition](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/locks/Condition.html)

  Waiting and releasing the associated lock in one operation, signalling current waiters, and rechecking the predicate in a loop.

- [Java Language Specification §14.20.2](https://docs.oracle.com/javase/specs/jls/se26/html/jls-14.html#jls-14.20.2)

  Why an exception thrown in `finally` replaces an exception leaving `try`.

- [Java Language Specification — Threads and Locks](https://docs.oracle.com/javase/specs/jls/se26/html/jls-17.html)

  Monitor ownership, wait sets, the ownership check for `Object.wait()` in §17.2.1, and happens-before ordering in §17.4.5.

- [The Java Tutorials — Thread Interference](https://docs.oracle.com/javase/tutorial/essential/concurrency/interfere.html)

  How the read, add, and write in an increment can overlap with another thread's update.

- [The Java Tutorials — Atomic Access](https://docs.oracle.com/javase/tutorial/essential/concurrency/atomic.html)

  Visibility of `volatile` reads and writes and why `++` is still a compound operation.

- [The Java Tutorials — Interrupts](https://docs.oracle.com/javase/tutorial/essential/concurrency/interrupt.html)

  Cooperative cancellation and the interrupt status flag.

- [The Java Tutorials — Lock Objects](https://docs.oracle.com/javase/tutorial/essential/concurrency/newlocks.html)

  Backing out of a two-lock operation by releasing the lock already acquired.

- [Java SE 26 API — java.util.concurrent package summary](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/package-summary.html)

  Standard blocking queues, including `ArrayBlockingQueue`.

- [Java SE 26 API — ArrayBlockingQueue](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ArrayBlockingQueue.html)

  Why `put()` waits for space and `take()` waits for an item in a bounded queue.

- [Oracle — Virtual Threads in JDK 21](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)

  The JDK 21 guidance on replacing frequently used monitors around long blocking operations.

- [Oracle — Significant Changes in JDK 24](https://docs.oracle.com/en/java/javase/24/migrate/significant-changes-jdk-24.html)

  How JEP 491 lets a blocked virtual thread release its carrier inside `synchronized`.

- [Oracle — Virtual Threads in JDK 26](https://docs.oracle.com/en/java/javase/26/core/virtual-threads.html)

  Carrier scheduling and pinning during native methods or foreign-function calls.

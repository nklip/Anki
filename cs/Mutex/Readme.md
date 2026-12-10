# Mutex

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**A mutex (mutual exclusion lock) lets only one thread at a time run the code that changes some shared data.** Any other thread that asks for it waits until the owner lets go.

Follow one bank balance of 100 that two threads each raise by 50.

1. [The lost update](#1-the-lost-update)
2. [Lock, work, unlock](#2-lock-work-unlock)
3. [A mutex in Java](#3-a-mutex-in-java)
4. [Rules and traps](#4-rules-and-traps)

## 1. The lost update

Adding 50 takes three steps: read 100, compute 150, write 150. A [preemptive OS](../Preemptive%20multitasking/Readme.md) can pause a thread between any two of them.

Thread A reads 100 and is paused. Thread B reads 100 too and writes 150. A resumes and also writes 150. The balance should be 200, so one deposit is lost. This is a **race condition**: the result depends on how the threads' steps interleave.

![lost-update-race.svg](images/lost-update-race.svg)

## 2. Lock, work, unlock

A **critical section** is code that must not run in two threads at once, here read, compute, write. Wrap it in a mutex:

1. **Lock:** if the mutex is free, the thread takes it and becomes its **owner**. If another thread owns it, the caller **blocks**: it sleeps without using the CPU.
2. **Work:** the owner runs the critical section. It can still be preempted, but no other thread can enter.
3. **Unlock:** the owner releases the mutex, and a waiting thread can take it.

![mutex-lock-handoff.svg](images/mutex-lock-handoff.svg)

B now reads 150, not 100, and the balance ends at 200.

## 3. A mutex in Java

Every Java object has a built-in lock that `synchronized` takes and releases. `ReentrantLock` is the explicit version:

```java
private final ReentrantLock lock = new ReentrantLock();
private int balance = 100;

void deposit(int amount) {
    lock.lock();
    try {
        balance = balance + amount;
    } finally {
        lock.unlock();
    }
}
```

The `finally` block unlocks even if the work throws. Without it, the mutex stays locked and every other thread waits forever. The Java cards [Lock vs Monitor](../../java/Concurrency.%20Lock%20vs%20Monitor/Readme.md) and [ReentrantLock](../../java/Concurrency.%20ReentrantLock/Readme.md) go further.

## 4. Rules and traps

- **Every access takes the same mutex.** One thread that writes the balance without locking breaks the protection for all.
- **Only the owner unlocks.** In Java, `unlock()` from any other thread throws `IllegalMonitorStateException`. A **semaphore** differs: it counts permits, has no owner, and can let several threads in at once.
- **Keep it short.** Waiting threads do nothing, so slow work such as network calls belongs outside.
- **Deadlock.** A holds mutex 1 and waits for mutex 2, while B holds 2 and waits for 1. Neither can ever continue. The fix is one fixed lock order for every thread. See [Deadlock vs Livelock vs Starvation](../../java/Concurrency.%20Deadlock%20vs%20Livelock%20vs%20Starvation/Readme.md).

![mutex-deadlock.svg](images/mutex-deadlock.svg)

## Check your understanding

1. Two threads each add 1 to a shared counter 1,000 times, with no mutex. Can the total end below 2,000?

   <details>
   <summary>Answer</summary>

   Yes. A thread paused between read and write later overwrites the other's updates.

   </details>

2. Thread A owns the mutex and is preempted inside the critical section. Can thread B enter?

   <details>
   <summary>Answer</summary>

   No. B blocks until A runs again and unlocks.

   </details>

3. Why does `unlock()` go in a `finally` block?

   <details>
   <summary>Answer</summary>

   So an exception cannot leave the mutex locked forever.

   </details>

4. A transfer locks account X then Y; another locks Y then X. What can happen, and how do you prevent it?

   <details>
   <summary>Answer</summary>

   Deadlock. Lock both accounts in one fixed order, for example by account ID.

   </details>

# Sources

- [POSIX — pthread_mutex_lock, pthread_mutex_unlock](https://man7.org/linux/man-pages/man3/pthread_mutex_lock.3p.html)
- [Java Language Specification — 17.1 Synchronization](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.1)
- [Javadoc — ReentrantLock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)
- [Javadoc — Semaphore (no notion of ownership)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Semaphore.html)

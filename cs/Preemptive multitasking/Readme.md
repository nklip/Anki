# Preemptive multitasking

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**Preemptive multitasking means the operating system (OS) decides when a running thread must stop.** It can pause any thread, even one that never offers to, and give the CPU to another. Switches happen many times a second, so programs seem to run at once.

Follow one core shared by a music player and an endless loop.

1. [Time slices and the timer](#1-time-slices-and-the-timer)
2. [The context switch](#2-the-context-switch)
3. [Cooperative multitasking](#3-cooperative-multitasking)
4. [Where you meet each model](#4-where-you-meet-each-model)

## 1. Time slices and the timer

A **thread** is one sequence of instructions in a program. The **scheduler** is the part of the OS that picks which ready thread runs next.

The scheduler gives a thread a **time slice**: a short CPU turn, about 20 milliseconds on Windows. A hardware timer interrupts the CPU regularly, handing control to the kernel whatever the thread was doing. If the slice is used up and another thread is ready, the kernel **preempts** the thread: pauses it without asking.

![time-slices-on-one-core.svg](images/time-slices-on-one-core.svg)

The loop never pauses on its own, yet the player gets every other slice. A thread that waits for a disk or the network gives up its slice early.

## 2. The context switch

A **context switch** pauses a thread without losing its work:

1. **Save:** the kernel copies the paused thread's registers, including the address of its next instruction, into memory.
2. **Load:** it copies the next thread's saved registers into the CPU, which continues that thread where it stopped.

![context-switch.svg](images/context-switch.svg)

The paused thread never notices, but each switch costs CPU time, so slices are not made tiny.

## 3. Cooperative multitasking

In **cooperative multitasking**, a thread keeps the CPU until it **yields**: it tells the system another thread may run.

16-bit Windows worked this way. A program yielded when it called `GetMessage` to wait for input. One busy with a long calculation never called it, so every window froze.

![cooperative-vs-preemptive.svg](images/cooperative-vs-preemptive.svg)

Compare the rows: with cooperation, the loop never yields and the player stops for good; with preemption, both keep running. The upside of cooperation: code between yields runs uninterrupted.

## 4. Where you meet each model

Windows, Linux, and macOS preempt threads. A Java platform thread is an OS thread, so it is preempted too.

Runtimes that schedule their own lightweight threads often cooperate. A Java [virtual thread](../../java/Concurrency.%20Virtual%20Threads/Readme.md) leaves its carrier, the platform thread running it, when it blocks, for example on I/O, but the JVM does not take the carrier from a virtual thread that keeps computing. The OS still preempts the carrier, but the same virtual thread continues on it. Go went the other way: since Go 1.14, the runtime preempts goroutines even inside tight loops.

## Check your understanding

1. On one core with a preemptive OS, a thread runs `while (true) {}`. Can other programs still run?

   <details>
   <summary>Answer</summary>

   Yes. The timer interrupt lets the kernel preempt the loop when its slice ends.

   </details>

2. Thread A is paused mid-calculation and resumed later. How does it continue at the right instruction?

   <details>
   <summary>Answer</summary>

   Its registers, including its next instruction's address, were saved and are loaded back.

   </details>

3. On 16-bit Windows, a program computes for 30 seconds without calling `GetMessage`. What does the user see?

   <details>
   <summary>Answer</summary>

   Every window freezes: switches happen only when a program yields.

   </details>

4. Every carrier runs a CPU-heavy virtual thread. A new request arrives on another virtual thread. What happens, and why?

   <details>
   <summary>Answer</summary>

   It waits until a busy one blocks or finishes. Virtual threads are not time-sliced.

   </details>

# Sources

- [Microsoft Learn — Multitasking (preemptive time slices)](https://learn.microsoft.com/en-us/windows/win32/ProcThread/multitasking)
- [Microsoft Learn — Context switches](https://learn.microsoft.com/en-us/windows/win32/ProcThread/context-switches)
- [Linux kernel — NO_HZ: the scheduling-clock interrupt](https://docs.kernel.org/timers/no_hz.html)
- [Microsoft KB Q78155 — Introduction to nonpreemptive multitasking in Windows](https://jeffpar.github.io/kbarchive/kb/078/Q78155)
- [JEP 444 — Virtual threads (no time sharing in the scheduler)](https://openjdk.org/jeps/444)
- [Oracle — Virtual threads, carriers, and unmounting](https://docs.oracle.com/en/java/javase/26/core/virtual-threads.html)
- [Go 1.14 release notes — asynchronous preemption of goroutines](https://go.dev/doc/go1.14)

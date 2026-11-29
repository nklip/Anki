# GC. ZGC

<sub>[Back to Java](../Readme.md#content)</sub>

**The Z Garbage Collector (ZGC) became a production feature in JDK 15 with JEP 377.**

A Java service keeps creating objects as it handles requests. Garbage collection (GC) lets the Java virtual machine (JVM) reuse the memory those objects occupied once they become unreachable. **ZGC keeps pauses short by finding and moving live objects while application threads keep running.** The application still pauses briefly to coordinate with the collector. Consider what happens to a request and a cached profile with generational ZGC, the only ZGC mode since JDK 24.

1. [Which objects survive a request?](#1-which-objects-survive-a-request)
2. [What actually pauses during collection?](#2-what-actually-pauses-during-collection)
3. [How can Java still find an object that moved?](#3-how-can-java-still-find-an-object-that-moved)
4. [When would you choose ZGC over G1 or Parallel GC?](#4-when-would-you-choose-zgc-over-g1-or-parallel-gc)
5. [How do you enable ZGC and diagnose a stall?](#5-how-do-you-enable-zgc-and-diagnose-a-stall)

## 1. Which objects survive a request?

Imagine a service that reads a request into a temporary buffer and saves a user profile in a cache. Both objects live on the **heap**, the memory the JVM uses for objects. A **reference** lets Java code reach an object. The collector starts from **GC roots**, such as references held by running threads, and follows references from one object to the next.

When the request finishes, suppose nothing refers to the buffer anymore. Its space can be reclaimed. The profile survives because the service can still reach it through the cache. **Reachability** determines what stays alive, even if nobody has read the profile recently.

Generational ZGC groups objects by age. New objects start in the **young generation**. Many become unreachable quickly, so collecting the young generation often can free space without tracing every old object. Objects that survive long enough can join the **old generation**. This is called **promotion**. ZGC collects the old generation less often.

A **ZPage** is a chunk of heap that ZGC manages as a unit. The familiar `Eden | Survivor 0 | Survivor 1 | Old` layout can suggest that each generation occupies a fixed address range. In ZGC, each generation is a changing set of pages spread across the heap. A young page can become an old page at the same address.

In the diagram, look at the green survivors on the sparse page. Moving them together frees the whole source page for reuse. On a dense young page, copying nearly everything would free little space, so ZGC can age or promote the page in place. This also makes it practical for a large request buffer to start young. If it dies with the request, a young collection can reclaim it. If it lives long enough, ZGC can promote its page without copying the buffer.

![gc-zgc-memory-organization.svg](images/gc-zgc-memory-organization.svg)

## 2. What actually pauses during collection?

**Marking** means tracing references and recording which objects are live. **Relocation** means moving live objects to new addresses. By packing surviving objects together, ZGC turns scattered gaps into reusable pages. This is **compaction**.

The green application row shows **mutator threads**, the threads that run application code and can change which objects refer to one another. Follow that row across the timeline. It keeps running during the blue marking and relocation spans. This overlap is what **concurrent** means. The red blocks are brief **stop-the-world pauses**. In the young collection shown, application threads pause as marking starts, as marking ends, and as relocation starts.

![gc-zgc-collection-cycle.svg](images/gc-zgc-collection-cycle.svg)

Here are two phase entries from the same JDK 25 collection, with the log headers omitted. The application could run during the 1.569 ms of marking. The 0.007 ms at the end was a pause.

```text
GC(0) Y: Concurrent Mark 1.569ms
GC(0) Y: Pause Mark End 0.007ms
```

`Y` labels work on the young generation. A larger heap can give ZGC more concurrent work to do while its pauses stay short. ZGC aims for pauses of about a millisecond or less. A request can still take much longer, for example while it waits for CPU time or a database response.

## 3. How can Java still find an object that moved?

Suppose ZGC moves the profile while the reference in `cache.profile` still encodes its old address. Java code must see the same profile the next time it reads the field. HotSpot, the JVM in OpenJDK, makes this work with **colored pointers** and **barriers**.

The top panel shows two forms of the same reference. A heap field holds a *colored pointer*, which encodes an object address plus GC information such as whether the address is known to be current. A reference held on a thread’s stack or in a CPU register is *colorless*. It contains the address the application can use directly. A *barrier* is code the JVM adds wherever the application reads or writes a reference field. Follow a read down the left side of the diagram and a write down the right.

![gc-zgc-colored-pointers-and-barriers.svg](images/gc-zgc-colored-pointers-and-barriers.svg)

**Reading the field.** The *load barrier* checks the GC bits and strips them. If the profile moved, the barrier resolves the old address to the current one and can repair the stored reference. Either way, the application thread gets a colorless reference it can use in a register or keep on its stack. Execution can continue before every field has been updated.

**Writing the field.** Suppose the cache is already old and the application assigns a newly created profile to it. The *store barrier* adds the GC bits to the new reference. It can also record the **location of the cache field** in a *remembered set*. A young collection uses that field as an additional root and checks its current value. Even if the cache holds the only reference, the collector can find the young profile without scanning the entire old generation.

There is a second reason to watch writes. Suppose the cache replaces a profile before marking reaches it. To find everything that was reachable when marking began, the store barrier can report the **overwritten reference** to the collector. This is *snapshot-at-the-beginning* (SATB) marking. If the profile then becomes unreachable, the collector may still keep it for this cycle. That temporarily retained object is called **floating garbage**.

<details>
<summary>How do young and old collections share this work?</summary>

The two bitmaps in the heap diagram track old fields. Application threads record writes in one bitmap while the collector reads the other. They swap roles when a young collection starts. For references going the other way, ZGC runs a young collection alongside old-generation marking. When it finds a young object pointing to an old one, it passes that reference to the old-generation collector.

</details>

## 4. When would you choose ZGC over G1 or Parallel GC?

Start with what the application needs. For a request-serving system, **latency** is the time one request takes. Its **p99 latency** is the time at or below which roughly 99% of requests finish. **Throughput** is how much work the system completes per unit of time, such as requests per second.

| Collector | When it fits | What happens during collection |
|---|---|---|
| ZGC | A service misses its response-time target when GC pauses interrupt requests. | Marking and most object movement overlap application work. Load and store barriers add instructions to application code, which can reduce throughput. |
| Garbage-First (G1) | A service needs a balance of throughput and pause time. G1 is the default on JDK 27 HotSpot. | G1 is also generational. It marks concurrently and normally copies surviving objects during pauses. It aims for a configurable pause-time goal. |
| Parallel GC | A batch job needs to finish as much work as possible and can tolerate longer pauses. | Multiple collector threads work together while application threads are stopped. |

**When is ZGC a poor fit?** On a fully busy host, concurrent GC threads compete with the application for CPU time. In a memory-constrained container, allocations can exhaust the free heap before ZGC reclaims enough space. A short batch job that tolerates pauses may finish sooner with Parallel GC. If a service already meets its latency target with G1, switching buys little unless shorter pauses would improve something users care about.

### A 30-second interview answer

> I’d try ZGC for a service whose slowest requests line up with GC pauses. It finds and moves live objects while the application runs. A load barrier finds a moved object’s new address. Those checks cost CPU time, and the application needs spare heap space to keep allocating. I’d compare p99 latency and requests per second with G1 under the same load.

## 5. How do you enable ZGC and diagnose a stall?

On **JDK 24 and later**, selecting ZGC gives you generational ZGC. For an executable application called `service.jar`, this example caps the heap at 512 MiB and writes GC and safepoint events to `gc.log`. A safepoint is a point where the JVM can safely pause application threads for coordination.

```bash
java -XX:+UseZGC -Xmx512m '-Xlog:gc*,safepoint:file=gc.log:uptime,level,tags' -jar service.jar
```

Older launch commands differ for a reason. JDK 21–22 required both `-XX:+UseZGC` and `-XX:+ZGenerational` for generational mode. In JDK 23 it became the default *when ZGC was selected*. JDK 24 removed the older mode.

**Short pauses but slow requests.** Suppose 480 MiB of that 512 MiB heap is still live after collection. There is at most 32 MiB of **headroom** for new allocations and collector work. If a burst uses the available space before ZGC can reclaim more, a thread that needs to allocate must wait. This is an **allocation stall**. It delays work even when the logged stop-the-world pauses are tiny.

Look for a stall event or a nonzero `Allocation Stalls` count near the slow requests. Compare the **live set** (the objects still reachable), allocation rate, CPU usage and heap limit during the burst. If the live set keeps growing, check what the cache retains. If it is stable, test more heap within the process memory budget, fewer temporary allocations, or more CPU for the collector. ZGC adjusts generation sizes and collector thread counts automatically.

Two other heap settings help explain memory graphs. `-XX:SoftMaxHeapSize` sets a target ZGC can exceed up to the hard `-Xmx` limit. ZGC can also return unused heap memory to the operating system, down to its `-Xms` minimum. Reserving a range of virtual addresses, as in the heap diagram, does not by itself consume that much physical memory.

For a service with a very tight latency target, committing heap memory or returning it to the operating system (*uncommitting*) can delay application threads. One option for the 512 MiB example is `-Xms512m -Xmx512m -XX:+AlwaysPreTouch`. Equal heap limits keep the full heap committed, so ZGC cannot uncommit unused pages. Pre-touching brings those pages into physical memory at startup. This trades startup time and a fixed heap footprint for fewer memory-management delays while serving requests.

## Check your understanding

1. The request has finished. Why can ZGC reclaim its buffer but keep a profile nobody has read for an hour?

   <details>
   <summary>Answer</summary>

   The buffer is unreachable. A path from a GC root through the cache still reaches the profile. Time since the last read does not determine whether an object is live.

   </details>

2. A GC log shows 12 ms of concurrent relocation. How much of that entry counts as a stop-the-world pause?

   <details>
   <summary>Answer</summary>

   None of that entry. Application threads could run while ZGC moved objects. Look at the separate pause entries to see when GC stopped them.

   </details>

3. The cache still contains a profile’s old address. What happens when a request reads the field?

   <details>
   <summary>Answer</summary>

   The load barrier checks the pointer metadata, resolves the profile’s current address, and returns a colorless reference the application can use in a register or on its stack.

   </details>

4. An old cache now holds the only reference to a young profile. What must the collector remember, and why?

   <details>
   <summary>Answer</summary>

   The location of the field in the old cache. The store barrier can record it so young GC can follow its current value and keep the profile alive.

   </details>

5. A team proposes switching a nightly batch job from Parallel GC to ZGC because ZGC has shorter pauses. What measurement would decide?

   <details>
   <summary>Answer</summary>

   Compare elapsed time for the same input with the same CPU and memory limits. With ZGC, the job pays for barrier checks when it reads or writes reference fields. It also shares CPU time with collector threads. Those costs can outweigh the time saved by shorter pauses.

   </details>

6. After a move from JDK 21 to JDK 24, which flag selects generational ZGC?

   <details>
   <summary>Answer</summary>

   Use `-XX:+UseZGC` alone. JDK 24 only offers the generational implementation of ZGC.

   </details>

7. A service reports allocation stalls despite sub-millisecond GC pauses. What would you check first?

   <details>
   <summary>Answer</summary>

   Compare the live set with `-Xmx`, then check how fast requests allocate during a burst and whether the collector gets enough CPU. A thread can run out of allocation space while GC is still working concurrently.

   </details>

# Sources

- [OpenJDK JEP 377 — ZGC becomes a production feature](https://openjdk.org/jeps/377)
- [OpenJDK JEP 439 — generations, relocation, colored pointers and barriers](https://openjdk.org/jeps/439)
- [OpenJDK JEP 474 — generational mode by default in JDK 23](https://openjdk.org/jeps/474)
- [OpenJDK JEP 490 — removal of non-generational ZGC in JDK 24](https://openjdk.org/jeps/490)
- [Oracle JDK 27 GC Tuning Guide — ZGC and heap sizing](https://docs.oracle.com/en/java/javase/27/gctuning/z-garbage-collector.html)
- [Oracle JDK 27 GC Tuning Guide — collector selection](https://docs.oracle.com/en/java/javase/27/gctuning/available-collectors.html)
- [Oracle JDK 27 GC Tuning Guide — G1 generations, marking and evacuation pauses](https://docs.oracle.com/en/java/javase/27/gctuning/garbage-first-g1-garbage-collector.html)
- [OpenJDK 25 HotSpot source — young and old ZGC phases](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/z/zGeneration.cpp)

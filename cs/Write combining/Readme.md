# Write combining

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**Write combining is a CPU trick: small writes to the same 64-byte cache line are collected in an on-chip buffer and sent onward as one burst, instead of as many separate memory transactions.** It saves memory traffic, but a core has only a few of these buffers, so code that writes to many places at once can lose the benefit.

## How it works

A *cache line* is the 64-byte block a CPU moves between memory and its caches. Sending one 8-byte write at a time wastes most of each transfer. A *write-combining (WC) buffer* holds one cache line. Each store fills in some of its bytes, and once the line is complete the CPU writes it out in a single burst. A buffer that must leave while only partly filled goes out as several smaller writes, which is slower.

![write-combining-buffer.svg](images/write-combining-buffer.svg)

Read the diagram top to bottom. Without combining, eight 8-byte stores to one line make eight trips to memory. With combining, the same stores fill the eight slots of one buffer, and the full line leaves as one transfer.

## Where you meet it

- **WC memory.** An operating system can mark a memory region as write-combining. Graphics frame buffers are the classic case: the CPU streams pixels out and rarely reads them back. Linux drivers request such a mapping with `ioremap_wc()`.
- **Ordinary memory.** Intel cores use the same buffers when a store misses the L1 cache: several stores to the missing line merge while the core waits for that line. Intel cores since Nehalem have 10 of them, and two hyper-threads on one core share them.

## Java example: too many write streams

Martin Thompson timed a loop that writes six large `byte[]` arrays in one pass against two loops that write three arrays each. A simplified version:

```java
// Case 1: one loop, six arrays written together
for (int i = 0; i < n; i++) {
    byte v = (byte) i;
    a[i] = v; b[i] = v; c[i] = v;
    d[i] = v; e[i] = v; f[i] = v;
}

// Case 2: two loops, three arrays each
for (int i = 0; i < n; i++) {
    byte v = (byte) i;
    a[i] = v; b[i] = v; c[i] = v;
}
for (int i = 0; i < n; i++) {
    byte v = (byte) i;
    d[i] = v; e[i] = v; f[i] = v;
}
```

On his Intel Core i7 860, case 2 ran in roughly 9 seconds against 14 for case 1, even though it loops twice. Each array is its own stream of cache lines being filled. With six streams, more lines compete for the few buffers at once, so the core stalls more often.

### Important limits

- Java has no API for these buffers. The JIT compiler, CPU model, and array sizes all change the result, so treat loop splitting as a hypothesis and measure it with JMH on your own hardware.
- Write combining is about speed, not about what other threads see. WC memory is weakly ordered, so drivers empty the buffers with fences such as `SFENCE`. Java threads still depend on the Java Memory Model, through `volatile` or locks, for [visibility](../../java/Concurrency.%20Visibility/Readme.md) and [ordering](../../java/Concurrency.%20Ordering/Readme.md).

# Sources

- [Intel 64 and IA-32 Architectures Software Developer's Manual, Vol. 3A: Methods of Caching Available; Buffering of Write Combining Memory Locations](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- [Intel 64 and IA-32 Architectures Optimization Reference Manual: Write Combining](https://www.intel.com/content/www/us/en/developer/articles/technical/intel64-and-ia32-architectures-optimization.html)
- [Martin Thompson, Write Combining (Mechanical Sympathy)](https://mechanical-sympathy.blogspot.com/2011/07/write-combining.html)
- [Linux kernel documentation: PAT (Page Attribute Table)](https://www.kernel.org/doc/html/latest/arch/x86/pat.html)

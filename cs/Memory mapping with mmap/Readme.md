# Memory mapping with mmap

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**`mmap` is a system call that makes part of a file look like ordinary memory inside a running program.** A system call is a request a program makes to the operating system. After the call, the program reads and changes the file’s bytes the way it uses an array, for example `view[1]` for the second byte, instead of asking for them with `read` and `write`. When two programs on the same machine map the same file in shared mode, they work on the same bytes in memory, so one sees the other’s change without anything being copied.

The stock exchange in [System Design Chapter 28](../../system%20design/28.%20Stock%20Exchange/Readme.md#performance) is built on this. It runs its main components on one server and passes orders and trades between them through a mapped file, so no message has to cross the network. Start with how two programs reach the same byte, then see who can see a change, follow one buy order through the exchange, and finish with what is left after a crash or a reboot.

1. [How two programs reach the same byte](#1-how-two-programs-reach-the-same-byte)
2. [Who can see a change](#2-who-can-see-a-change)
3. [How the exchange shares an order](#3-how-the-exchange-shares-an-order)
4. [What survives a crash or a reboot](#4-what-survives-a-crash-or-a-reboot)

## 1. How two programs reach the same byte

A **process** is a running instance of a program. Each process has its own set of memory addresses, called its **virtual address space**. The operating system keeps these spaces apart: address 5000 in one process and address 5000 in another usually lead to different memory, and neither process can reach into the other’s. So two processes can share data only through an arrangement the operating system sets up, and `mmap` is one such arrangement.

When a process calls `mmap` on an open file, it asks the operating system to connect a range of its addresses to a range of bytes in the file. That connection is the **mapping**. The program sees the mapped range as a row of bytes, which this article calls a **view**. A byte’s **offset** is its distance from the start of the file, counting from zero. In a view that starts at the beginning of the file, `view[1]` is the byte at offset 1.

The operating system handles memory and file data in fixed-size blocks called **pages**. It keeps pages of files that programs have used in memory, in an area called the **page cache**. A mapping does not point at the disk. It points at the file’s page in the page cache, and when two processes map the same part of a file, both views point at that one page.

Imagine a file that holds the three letters `BUY`, one byte per letter. In the picture, both processes map the file from its first byte. Follow either arrow from `view[1]`: both land on the same `U`, inside the same page in memory. Each view can start at a different address in its own process and still reach that byte. A change through either view changes that page, and the dashed arrow shows the operating system writing changed pages back to the file on disk later.

![two-views-one-byte.svg](images/two-views-one-byte.svg)

Compare this with an ordinary `read`, which copies bytes into a **buffer**, an area of memory that the program supplies. Two programs that each read the file end up with two separate copies, and a change made to the file afterwards does not appear in a copy that already exists. With a shared mapping there is no private copy to go out of date, because both programs use the operating system’s page.

A mapping also loads only what the program touches. A program can map a file of many gigabytes and use just one page of it. If that page is already in memory, the program uses it there. If it is not, the first access waits while the operating system loads the page from disk.

## 2. Who can see a change

Suppose a writer and a reader map the same region of a file. The kind of mapping the writer asks for decides where its changes go. The middle column gives the matching setting in Python’s `mmap` module.

| Writer’s mapping | Python `access` | What happens when the writer changes a byte? |
| --- | --- | --- |
| Shared (`MAP_SHARED`) | `ACCESS_WRITE` | The change lands in the shared page, so other shared mappings of those bytes see it, and it is carried through to the file. A reader can use a read-only view (`ACCESS_READ`). |
| Private (`MAP_PRIVATE`) | `ACCESS_COPY` | The first write to a page gives the writer its own copy of that page. Its edits stay private, and the file does not change. This is called **copy-on-write**. |

A writable shared mapping works only if the writer opened the file for both reading and writing. Otherwise the call fails with `EACCES`, which Python reports as `PermissionError`. A private mapping does not need this, because its edits never reach the file.

“Carried through to the file” does not yet mean “safe on disk.” [§4](#4-what-survives-a-crash-or-a-reboot) covers when the bytes reach the disk.

### Try it with three bytes

This Python script builds the file from the picture and makes three mappings of it: a writable shared view, a read-only shared view, and a private view. Two shared mappings in one script stand in for the two processes, so you can watch the effect from one terminal. `fileno()` returns the number the operating system uses to identify the open file. `ord` turns a letter into its byte value, and `chr` turns a byte value back into a letter.

```python
import mmap
from tempfile import TemporaryFile

with TemporaryFile() as orders:
    orders.write(b"BUY")
    orders.flush()  # Hand Python's buffered bytes to the operating system.
    fd = orders.fileno()

    writer = mmap.mmap(fd, 3, access=mmap.ACCESS_WRITE)  # shared
    reader = mmap.mmap(fd, 3, access=mmap.ACCESS_READ)   # shared, read-only
    print(chr(reader[1]))  # U: the byte at offset 1
    writer[0] = ord("G")   # Change offset 0 through one view...
    print(bytes(reader))   # b'GUY': ...and the other view sees it, with no read call.

    draft = mmap.mmap(fd, 3, access=mmap.ACCESS_COPY)    # private
    draft[2] = ord("M")
    print(bytes(draft))    # b'GUM': only this view changed.

    orders.seek(0)
    print(orders.read())   # b'GUY': the file has the shared change, not the private one.
```

### Sharing needs a rule about timing

Sharing bytes creates a timing problem. Suppose an order record holds a symbol, a quantity, and a price. A reader that looks while the writer is halfway through could see the new quantity next to the old price. `mmap` does nothing to prevent this, so the programs must agree on a **synchronization** rule: a rule that says when a reader may use a record. Two common rules are:

- **A lock.** The writer holds a lock shared between the processes while it fills in the record, and the reader takes the same lock before reading. Whoever arrives second has to wait.
- **A counter that moves last.** The writer fills in every field first, and only then moves a shared counter forward to mark the record as ready. A reader uses only records the counter has reached. On real processors, this needs special instructions called **memory barriers**, which make sure a reader that sees the new counter value also sees the finished fields.

## 3. How the exchange shares an order

Chapter 28 runs the exchange’s main components as separate processes on one server. They share a mapped file used as an **event log**: a list of records, kept in the order the exchange publishes them, each describing something that happened. The chapter calls this log the **event store**. One process, the **sequencer**, is the only writer. Other components submit events to it, and it gives each event the next sequence number and appends the record. With a single writer, there is no lock to fight over when appending, which is the reason the chapter gives for this design.

One writer does not settle the timing question from [§2](#2-who-can-see-a-change), though. It stops writers from clashing, but a reader could look at an entry the sequencer has not finished writing. Readers still need a rule, such as a counter that moves last, to tell them when an entry is complete.

Suppose a buyer offers $20 per share for five shares of ACME. A seller is already offering five shares at that price. Read the diagram from left to right, first for entry 41, then for entry 42. The middle column is the same mapped log in both rows.

![stock-exchange-event-log.svg](images/stock-exchange-event-log.svg)

**Entry 41 records the order.** The gateway, the process that receives requests from traders, submits a `NewOrderEvent`. The sequencer publishes it as entry 41. The matching engine, which pairs buy orders with sell orders, reads entry 41 through its own mapping, checks the order, and pairs it with the waiting sell order.

**Entry 42 records the fill.** A **fill** means that a trade took place. The matching engine submits an `OrderFilledEvent`, and the sequencer publishes it as entry 42. The market data process reads it and updates the last traded price, while the reporter reads the same entry and records the trade. Reading an entry leaves it in the log, so both readers can use it.

Every handoff here is the sequencer writing to memory and the other processes reading that memory. No event crosses the network. When the log file lives in `/dev/shm`, a filesystem kept in memory, the handoffs need no disk access either. The chapter says that sending a message this way takes less than a microsecond.

`mmap` supplies only the shared bytes. The exchange software defines the records, assigns their order, and decides when readers may use them.

## 4. What survives a crash or a reboot

The bytes in a mapping live in memory first. Whether entry 42 survives a failure depends on two things: the kind of failure, and the kind of file behind the mapping.

There are two kinds of failure to compare:

- **A process crash.** One program dies, but the operating system keeps running, and its page cache stays in memory.
- **A power loss or reboot.** Everything in memory is gone.

The mapped file can be one of two kinds:

- **An ordinary file on persistent storage**, such as an SSD.
- **A file under `/dev/shm`.** On Linux, `/dev/shm` is a **tmpfs** filesystem. It keeps its files in memory, with no persistent copy behind them. Chapter 28 puts its log there so that no handoff waits for a disk.

| The log file is… | The sequencer crashes just after appending entry 42 | The server loses power just after entry 42 |
| --- | --- | --- |
| On persistent storage | **Survives.** The changed page belongs to the operating system’s page cache, not to the sequencer, so other processes can still read it, and it reaches the disk later. | **Survives only if the page reached the disk first.** The sequencer can force this: it calls `msync` with `MS_SYNC` on the mapped range, which returns once the changes are written back, and checks that the call succeeded. |
| Under `/dev/shm` | **Survives.** The file stays until something deletes it or the server shuts down, so a restarted sequencer can map it again and find entry 42. | **Lost.** A tmpfs file exists only in memory. |

So the fast `/dev/shm` log alone cannot bring back a trade after a reboot. A history that must survive one needs a copy outside that server’s memory: a log on persistent storage, or another server. Chapter 28 also sends every event to other servers, which keep their own logs, so a surviving server still has entry 42.

## Check your understanding

1. Two processes map `BUY` from the start of the file, and their views begin at different addresses. What does each read at offset 2? How many copies of that byte are in memory?

   <details>
   <summary>Answer</summary>

   Both read `Y`. Offset 2 means two bytes past the start of each view, and both views start at the file’s first byte. There is one copy in memory, because both views point at the same page in the page cache.

   </details>

2. Program A uses `read` to copy the file into its buffer. Program B then changes a byte through a shared mapping. Does A’s buffer show the change? Would A see it through a shared mapping instead?

   <details>
   <summary>Answer</summary>

   No. A’s buffer is a separate copy made before the change. Yes, through a shared mapping A would see it, because both views would point at the same page.

   </details>

3. A writer edits the price through a private mapping. Will a reader using a shared mapping see that edit? What else do the two programs need so the reader never sees half an order?

   <details>
   <summary>Answer</summary>

   No. The private mapping gave the writer its own copy of the page, so the edit never reaches the shared page or the file. The writer needs a writable shared mapping, and both programs need a synchronization rule, such as a lock or a counter the writer moves only after every field is filled in.

   </details>

4. When the matching engine finds a trade, who appends the fill to the log? Can both the market data process and the reporter read it?

   <details>
   <summary>Answer</summary>

   The engine submits the fill, and the sequencer appends it as entry 42. Both readers can use it, because reading an entry leaves it in the log.

   </details>

5. The exchange has only one writer. Is a reader then safe to use whatever bytes it finds in the next entry?

   <details>
   <summary>Answer</summary>

   No. One writer stops writers from clashing, but the reader could catch the sequencer halfway through an entry. It still needs a rule, such as a counter that moves last, that tells it when the entry is complete.

   </details>

6. The sequencer appends entry 42 to a log on an SSD, then crashes before calling `msync`. Is entry 42 lost?

   <details>
   <summary>Answer</summary>

   No. The changed page belongs to the operating system’s page cache, so other processes can still read it, and the operating system writes it to the SSD later. Only a power loss or reboot before that write-back would lose it.

   </details>

7. The log lives in `/dev/shm`, and the server reboots. Where could the exchange recover entry 42?

   <details>
   <summary>Answer</summary>

   From a copy kept somewhere else: a log on persistent storage that had recorded it, or another server that had received the event. The reboot clears the memory-backed file.

   </details>

# Sources

- [Linux man-pages — mmap and munmap](https://man7.org/linux/man-pages/man2/mmap.2.html)
- [Linux kernel documentation — virtual memory, pages, and the page cache](https://docs.kernel.org/admin-guide/mm/concepts.html)
- [Linux man-pages — reading file bytes into a buffer](https://man7.org/linux/man-pages/man2/read.2.html)
- [Python documentation — memory-mapped files](https://docs.python.org/3/library/mmap.html)
- [CPython 3.14.10 source — how `access` selects `MAP_SHARED` or `MAP_PRIVATE`](https://github.com/python/cpython/blob/v3.14.10/Modules/mmapmodule.c#L1826-L1838)
- [Linux man-pages — shared memory and synchronization](https://man7.org/linux/man-pages/man7/shm_overview.7.html)
- [LMAX Disruptor technical paper — committing an entry by moving a cursor, and memory barriers](https://lmax-exchange.github.io/disruptor/disruptor.html)
- [Chapter 28 — Stock Exchange, performance and the mmap event store](../../system%20design/28.%20Stock%20Exchange/Readme.md#performance)
- [Chapter 28 — Stock Exchange, event sourcing and the sequencer](../../system%20design/28.%20Stock%20Exchange/Readme.md#event-sourcing)
- [Chapter 28 — Stock Exchange, replicating events to other servers](../../system%20design/28.%20Stock%20Exchange/Readme.md#fault-tolerance)
- [Linux man-pages — msync and synchronous writeback](https://man7.org/linux/man-pages/man2/msync.2.html)
- [Linux kernel documentation — tmpfs and /dev/shm](https://docs.kernel.org/filesystems/tmpfs.html)

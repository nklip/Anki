# Data structures. Log-structured merge-tree

<sub>[Back to Computer Science](../Readme.md#content)</sub>

A **log-structured merge-tree (LSM-tree)** stores changes in batches. It collects recent writes in memory, writes each batch to a new file sorted by key, and later merges files in the background. Many small updates can share one large sequential write. The tradeoff shows up on a read, when the newest value may be in memory or in one of several files.

Imagine an app that assigns a color to each label. In `cat = blue`, the **key** is `cat` and the **value** is `blue`. Follow that label through a write, a change to `green`, and a delete. The examples use **LevelDB 1.23**, a storage engine an application can use to save and retrieve key-value pairs.

1. [Why batch writes?](#1-why-batch-writes)
2. [Where a new write goes](#2-where-a-new-write-goes)
3. [How a write survives a crash](#3-how-a-write-survives-a-crash)
4. [What an update or delete leaves behind](#4-what-an-update-or-delete-leaves-behind)
5. [How a read finds the right value](#5-how-a-read-finds-the-right-value)
6. [How compaction merges files](#6-how-compaction-merges-files)
7. [When the tradeoff pays off](#7-when-the-tradeoff-pays-off)

## 1. Why batch writes?

Suppose three labels change. A conventional **B-tree** index groups keys into fixed-size chunks called **pages**. The three labels might live on pages 8, 10, and 13. Even if the database holds the edits in memory for a while, saving them can mean writing to three separate places. On a spinning disk, moving the head between those places takes time.

Compare the highlighted pages at the top with the single sorted file below. An LSM-tree can collect the same three changes and write them together to a fresh part of the disk. This pattern of writing to new locations gives the design its name, *log-structured*. Writing a batch from memory to a sorted file is a **flush**. Combining sorted files later is **compaction**.

![random-writes.svg](images/random-writes.svg)

## 2. Where a new write goes

Say the app saves `dog = brown` and then `cat = blue`. LevelDB records each write in two places. Look for which key comes first on each side of the diagram.

![wal-vs-memtable.svg](images/wal-vs-memtable.svg)

- The **write-ahead log (WAL)** records changes in arrival order. LevelDB can append `cat` just after `dog` at the end of the file. After a crash it can replay the log in that same order.
- The **memtable** keeps recent changes in the computer’s working memory (RAM), sorted by key. Here `cat` comes before `dog`. Reads can find either value immediately, and a flush can walk the entries in order.

For a single write, follow the top row from left to right. LevelDB appends to the log, updates the active memtable, then reports success to the app. The app can now ask for the value of `cat` with `Get(cat)`. It gets `blue` from memory even if no sorted file contains it yet.

![write-path.svg](images/write-path.svg)

## 3. How a write survives a crash

A power failure erases the memtable. Whether an acknowledged write survives depends on how far its **log record** got. With `sync = true`, LevelDB waits for the log record to reach persistent storage before it reports success. With the default `sync = false`, success means the operating system has accepted the record. A crash of the app alone leaves it available, but a power failure can lose recent writes.

Suppose the app saved `cat = blue` with `sync = true` and power failed before a flush. Follow the log across the top row. On restart, LevelDB **replays** its record, applying the write again to rebuild the missing entry in memory.

![wal-recovery.svg](images/wal-recovery.svg)

### What changes after a flush?

When the memtable fills, LevelDB freezes it so its entries can still be read, and directs new writes to a fresh memtable and log. The flush reads the **frozen memtable** and writes its sorted entries to an **SSTable** (sorted string table). This file is **immutable**. Once complete, its contents stay fixed.

The bottom row shows why LevelDB keeps the old log during the flush. It must finish and sync the SSTable, then record it in the **MANIFEST**, the list of files the database should use on restart. Once that record is durable too, LevelDB can retire the old log.

![flush-handoff.svg](images/flush-handoff.svg)

## 4. What an update or delete leaves behind

Suppose `cat = blue` has been flushed. When the app writes `cat = green`, the old file still says `blue`. The memtable now has a newer entry for `cat`, so a read gets `green`. Deleting `cat` adds one more entry, a **tombstone**. A reader that reaches this marker knows the key has been deleted and can stop looking.

LevelDB gives each write an increasing **sequence number**. In the timeline, `blue` is write 10, `green` is write 20, and the deletion is write 30. Between writes 20 and 30, the app takes a **snapshot**, a view of the database that remembers 20 as its cutoff.

![versions-and-tombstones.svg](images/versions-and-tombstones.svg)

Now run `Get(cat)` twice after the delete. A current read sees write 30 and returns “not found.” A read using the saved snapshot skips anything newer than 20 and returns `green`. Both reads use **the newest entry at or before their cutoff**. To revisit that view later, the app must have taken the snapshot at the time and kept it open. See also [multiversion concurrency control](../Multiversion%20concurrency%20control/Readme.md#vocabulary).

## 5. How a read finds the right value

A **point lookup** asks for one key, such as `Get(cat)`. LevelDB checks the active memtable first, then the frozen memtable if a flush is in progress. If neither has a visible entry for `cat`, it searches the sorted files. A miss in one place means “keep looking.” A visible tombstone means “stop and return not found.”

Follow the downward branch in the diagram for a miss in memory. Each file has a **key range**, from its first key to its last. A file covering `dog` through `owl` can be skipped when looking for `cat`. Inside a candidate file, an **index** points to the data block (a group of entries) that could contain the key.

![read-path.svg](images/read-path.svg)

An optional **Bloom filter** can spare a block read. If it says `cat` is definitely absent, LevelDB skips the block. If it says “maybe,” LevelDB checks the entries. See [how a Bloom filter works](../Data%20structures.%20Bloom%20filter/Readme.md#how-it-works).

A **range scan** asks for several keys in order. Suppose `cat` and `dog` are the only keys in the range from `cat` through `dog`. LevelDB merges the sorted entries from memory and disk as it reads. After the delete, a current scan returns just `dog = brown`. With the snapshot at 20, it returns `cat = green` followed by `dog = brown`.

## 6. How compaction merges files

Each flush can add another file for a lookup to check. Compaction combines selected files in the background. Because the inputs are already sorted, the engine needs only the next key from each to decide which comes first. Try the first two comparisons below. Between A and B, copy A. That exposes D in the first file, so B comes next. The engine can read and write a block at a time even when the files are larger than RAM.

![rolling-merge.svg](images/rolling-merge.svg)

When both inputs contain `cat`, key order brings its versions together. Suppose the merge sees `blue` at 10 and `green` at 20, and the only open snapshot is at 20. The merge can leave `blue` out of the new file. It must keep `green` for the snapshot. Even after the snapshot is released, the deletion marker must keep hiding any older value that might survive in a deeper file. Otherwise `cat` could reappear after a merge.

### Which files get merged?

LevelDB groups its disk files into **levels**. At the first level, **L0**, each file is sorted internally, but separate flushes can cover the same keys. A lookup checks overlapping L0 files newest first. In each deeper level the files are ordered by range, so a point lookup needs at most one candidate file per level. Reads go from L0 to L1, then to deeper levels as needed.

In the diagram, both L0 files could contain E. Compaction merges them with the L1 files that overlap their combined range. Afterward, only one L1 file covers E. The file covering K through Z sits outside the merge, which saves the work of rewriting it.

![multi-components.svg](images/multi-components.svg)

## 7. When the tradeoff pays off

An LSM-tree suits a stream of small updates when the application also needs to look up keys or scan them in order. Read each row across. An app can embed LevelDB or RocksDB to store profiles. Kafka Streams can use a local RocksDB store to keep a running count per customer. Bigtable uses memtables and SSTables for data such as sensor readings. With rows ordered by sensor and then time, a reader can scan one sensor’s readings together. Bigtable handles distribution and replication separately.

![storage-use-cases.svg](images/storage-use-cases.svg)

The price of batching shows up in three ways. **Amplification** describes how much work or storage the engine needs for the app’s data.

| Cost | What it looks like |
| --- | --- |
| **Write amplification** | The same update reaches the log, a flushed file, and later a merged file. If the app writes 1 MB and storage receives 4 MB in total, write amplification is 4×. These extra writes also contribute to wear on solid-state drives (SSDs). |
| **Read amplification** | One lookup can require several block reads when more than one file could hold the key. |
| **Space amplification** | Old versions occupy space, and a merge needs room for its output while its input files still exist. |

If writes arrive faster than compaction can merge files, L0 files pile up. Lookups then have more places to check. LevelDB can slow or pause incoming writes to let compaction catch up. This is a **write stall**. It explains why a short burst of fast writes can give a different picture from a sustained workload.

<details>
<summary>LevelDB 1.23 thresholds</summary>

LevelDB uses file count to decide when L0 needs compaction. Four files trigger a merge. At eight or more, LevelDB can delay a write by one millisecond. At twelve or more, a writer that needs a fresh memtable must wait for room in L0. From L1 onward, size matters instead. L1 has a target of 10 mebibytes (MiB), and each deeper level has ten times the target of the preceding level. A flush can go directly to L1 or L2 when its range meets LevelDB’s overlap checks.

</details>

## Check your understanding

1. Three updates would touch three distant pages in a B-tree. How does an LSM-tree change the way those updates reach the sorted data files?

   <details>
   <summary>Answer</summary>

   It collects the changes in memory and flushes them together into a new sorted file. Compaction can merge that file with older data later.

   </details>

2. The app writes `dog` and then `cat`. Which one comes first in the log? Which one comes first in a flush?

   <details>
   <summary>Answer</summary>

   The log records `dog` first because it arrived first. A flush writes `cat` first because the memtable is sorted by key.

   </details>

3. A synchronous write succeeds, then power fails before the first flush. Where does the value come from on restart?

   <details>
   <summary>Answer</summary>

   The log record reached persistent storage before success was reported. LevelDB replays it to rebuild the entry lost from RAM.

   </details>

4. A snapshot was taken after `cat` turned green but before it was deleted. What do a current read and a read using that snapshot return?

   <details>
   <summary>Answer</summary>

   The current read finds the tombstone and returns “not found.” The snapshot returns `green`, the newest value at its cutoff.

   </details>

5. A file’s Bloom filter says “maybe” for `cat`. What should the reader do if the block has no entry for `cat`? What if it has a visible tombstone?

   <details>
   <summary>Answer</summary>

   It checks the block. A miss sends the reader on to the next candidate. A visible tombstone ends the lookup because it hides every older value.

   </details>

6. A merge includes the tombstone for `cat`, but a deeper file outside the merge still holds `cat = blue`. Why keep the tombstone?

   <details>
   <summary>Answer</summary>

   Without the marker, a current lookup could reach `blue` and return a value the app already deleted.

   </details>

7. A store handles a burst of writes quickly, then starts pausing new writes as L0 fills. What work has accumulated?

   <details>
   <summary>Answer</summary>

   Flushes have produced files faster than compaction can merge them. Pausing buys time for those merges and limits how many files a read may need to check.

   </details>

# Sources

- [The original LSM-tree paper (O'Neil et al., authors' copy)](https://www.cs.umb.edu/~poneil/lsmtree.pdf)
- [LevelDB 1.23: README](https://github.com/google/leveldb/blob/1.23/README.md)
- [LevelDB 1.23: files, levels, and compaction](https://github.com/google/leveldb/blob/1.23/doc/impl.md)
- [LevelDB 1.23: durability, snapshots, and filters](https://github.com/google/leveldb/blob/1.23/doc/index.md)
- [LevelDB 1.23: compaction and write-stall limits](https://github.com/google/leveldb/blob/1.23/db/dbformat.h)
- [LevelDB 1.23: writes, flushes, stalls, and dropped versions](https://github.com/google/leveldb/blob/1.23/db/db_impl.cc)
- [LevelDB 1.23: level sizes, lookups, and MANIFEST](https://github.com/google/leveldb/blob/1.23/db/version_set.cc)
- [LevelDB 1.23: SSTable synchronization](https://github.com/google/leveldb/blob/1.23/db/builder.cc)
- [LevelDB 1.23: table layout and block filters](https://github.com/google/leveldb/blob/1.23/doc/table_format.md)
- [LevelDB 1.23: SSTable lookup through the filter](https://github.com/google/leveldb/blob/1.23/table/table.cc)
- [RocksDB: architecture](https://github.com/facebook/rocksdb/wiki/RocksDB-Overview)
- [RocksDB: amplification and compaction costs](https://github.com/facebook/rocksdb/wiki/RocksDB-Tuning-Guide)
- [Kafka Streams 4.4: persistent state stores](https://kafka.apache.org/44/streams/developer-guide/processor-api/)
- [Bigtable: storage model, use cases, and replication](https://docs.cloud.google.com/bigtable/docs/overview)
- [Bigtable paper: memtables and SSTables](https://www.usenix.org/legacy/event/osdi06/tech/chang/chang.pdf)
- [WiscKey: LSM-trees on SSDs (§2.4, §3.1)](https://www.usenix.org/system/files/conference/fast16/fast16-papers-lu.pdf)

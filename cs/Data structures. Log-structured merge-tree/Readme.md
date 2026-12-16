# Data structures. Log-structured merge-tree

<sub>[Back to Computer Science](../Readme.md#content)</sub>

A **log-structured merge-tree (LSM-tree)** groups small writes into batches. It collects changes in memory, writes each batch to a new file sorted by key, then merges files in the background. This reduces scattered writes, but a read may have to check several places.

A drawing app saves a color for each label. In `cat = blue`, the **key** is `cat` and its **value** is `blue`. If you change the color to `green`, the old file can still say `blue`. How does the app show the right color?

Follow `cat` through **LevelDB 1.23**, a library that stores key-value pairs using an LSM-tree.

1. [Why batch writes?](#1-why-batch-writes)
2. [Where a new write goes](#2-where-a-new-write-goes)
3. [How a write survives a crash](#3-how-a-write-survives-a-crash)
4. [What an update or delete leaves behind](#4-what-an-update-or-delete-leaves-behind)
5. [How a read finds the right value](#5-how-a-read-finds-the-right-value)
6. [How compaction merges files](#6-how-compaction-merges-files)
7. [When the tradeoff pays off](#7-when-the-tradeoff-pays-off)

## 1. Why batch writes?

You color `dog`, then `cat`, then `owl`. A **B-tree** index groups keys into chunks called **pages**. Saving the colors might mean rewriting three distant pages. On a spinning disk, moving between them takes time.

An LSM-tree can write all three changes together to a new file. Writing to fresh locations is the *log-structured* part of the name. Saving a sorted batch from memory to disk is a **flush**. Compare the three pages with the file below.

![random-writes.svg](images/random-writes.svg)

## 2. Where a new write goes

LevelDB records each change in two places. Why is `cat` second on the left but first on the right?

![wal-vs-memtable.svg](images/wal-vs-memtable.svg)

- The **write-ahead log (WAL)** is a file. LevelDB adds each change at the end, in arrival order. After a crash it can replay the log.
- The **memtable** holds recent changes in working memory, sorted by key. That makes it easy to find a color or flush the entries in order.

LevelDB appends to the log, updates the memtable and reports success. The app can now ask for the color with `Get(cat)`. It gets `blue` from memory before the first flush.

![write-path.svg](images/write-path.svg)

## 3. How a write survives a crash

You can read `blue` before a flush. Will it survive a power failure? Only if the log record reached **persistent storage**, which keeps data without power.

- A **synchronous write** (`sync = true`) waits for the record to reach persistent storage before reporting success.
- By default (`sync = false`), LevelDB can report success while the record is still in the operating system’s memory. The record survives an app crash but may be lost if power fails.

Follow `blue` across the log row. Power loss erases the memtable. On restart, LevelDB **replays** the log, applying each recorded change again.

![wal-recovery.svg](images/wal-recovery.svg)

### When can LevelDB remove the old log?

When the memtable fills, LevelDB freezes it. Reads can still use it while new writes go to a fresh log and memtable. A background flush saves the frozen entries in a **sorted string table (SSTable)**. This file is **immutable**. LevelDB never edits it in place.

LevelDB also needs to find the file on restart. It keeps the old log until both the file and its entry in the **MANIFEST** (the list of current files) are safe on disk.

![flush-handoff.svg](images/flush-handoff.svg)

## 4. What an update or delete leaves behind

After the flush, the file says `cat = blue`. Changing the color adds `cat = green` to the memtable. A read finds `green` first. Deleting `cat` adds a **tombstone**, a marker that hides older values. Simply removing `green` would let `blue` show up again.

LevelDB gives writes increasing **sequence numbers**. The timeline shows only writes for `cat`. Just after write 20, the app takes a **snapshot**, a view of the database with 20 as its cutoff.

![versions-and-tombstones.svg](images/versions-and-tombstones.svg)

**The newest entry at or before the cutoff wins.** A current read at 30 sees the tombstone and returns “not found.” As long as the app keeps the snapshot open, it can still read `green` because 30 is past the cutoff. See [multiversion concurrency control](../Multiversion%20concurrency%20control/Readme.md#vocabulary).

## 5. How a read finds the right value

A **point lookup** asks for one key. LevelDB checks the active memtable, then any frozen memtable, then sorted files. In each place, look for the newest entry for that key at or before the cutoff.

- No such entry? **Keep looking.**
- A value? Return it.
- A tombstone? **Stop** and return “not found.”

Suppose LevelDB flushed `green` before the delete. The tombstone is still in memory. Follow each lookup down its column.

![read-path.svg](images/read-path.svg)

### Which files can a lookup skip?

A file’s **key range** runs from its first key to its last. A file starting at `dog` cannot contain `cat`. In each candidate file, an **index** points to the block of entries to check. An optional [Bloom filter](../Data%20structures.%20Bloom%20filter/Readme.md#how-it-works) can rule out that block. A “maybe” means LevelDB still has to check.

### What about several keys?

A **range scan** combines sorted entries from memory and disk as it reads. Suppose only `cat` and `dog` fall in the requested range. A current scan returns just `dog = brown`. The snapshot at 20 returns `cat = green` followed by `dog = brown`.

## 6. How compaction merges files

Each flush adds another file to search. **Compaction** merges selected files into new sorted files and can discard obsolete versions.

Compare the first remaining key in each file. The newer file starts with `ant`, which comes before `cat`, so copy `ant` first. Now both files offer `cat`. The only open snapshot needs `green` at 20. The merge keeps `green` and drops `blue`.

![rolling-merge.svg](images/rolling-merge.svg)

Since the files are sorted, LevelDB can merge them a block at a time, even if they’re too large to fit in memory.

What happens when a later merge reaches the tombstone? It must stay if removing it could reveal an older value in another file, even after the snapshot closes.

### Which files get merged?

LevelDB groups files into **levels**. In level zero (**L0**), file ranges can overlap. A lookup checks matching L0 files newest first. Within each deeper level, ranges don’t overlap, so it checks at most one file per level.

Follow `cat` down the diagram. The two L0 files merge with the overlapping level 1 (L1) file from `bee` to `dog`. That leaves one file to check for `cat`. The file starting at `pig` stays untouched.

![multi-components.svg](images/multi-components.svg)

## 7. When the tradeoff pays off

LSM-trees suit frequent small writes when the app also needs lookups or ordered scans. Read each example across.

![storage-use-cases.svg](images/storage-use-cases.svg)

**Amplification** measures the extra work or storage behind an app’s requests.

| Cost | Example |
| --- | --- |
| Write amplification | If the log, flush and merges write 4 megabytes for each megabyte the app saves, that’s 4×. |
| Read amplification | One lookup needs several block reads. |
| Space amplification | Old versions and merge inputs take up space alongside new data. |

If flushes outpace compaction, L0 files pile up. Reads can slow down. LevelDB may delay or pause writes so merges can catch up. This **write stall** explains why a fast burst can be hard to sustain.

<details>
<summary>When does LevelDB 1.23 slow down writes?</summary>

A flush can skip L0 when its key range meets LevelDB’s overlap rules. At 4 files, L0 qualifies for compaction. At 8, LevelDB can delay a write by one millisecond. At 12, a writer needing a new memtable must wait for space in L0. Deeper levels use size targets, starting at 10 mebibytes for L1 and growing tenfold per level.

</details>

## Check your understanding

1. How can the app save three changes without rewriting three separate pages?

   <details>
   <summary>Answer</summary>

   A flush writes the changes together in key order to a new file.

   </details>

2. Why does `dog` come before `cat` in the log but after it in the memtable?

   <details>
   <summary>Answer</summary>

   `dog` arrived first. The memtable sorts by key, so `cat` comes first there.

   </details>

3. Power fails after a successful synchronous write but before a flush. How does `blue` survive?

   <details>
   <summary>Answer</summary>

   LevelDB saved the log record before reporting success. It replays the record on restart.

   </details>

4. After the delete, why can one reader still see `green`?

   <details>
   <summary>Answer</summary>

   Its snapshot stops at write 20. A current read sees the deletion at 30 and returns “not found.”

   </details>

5. A Bloom filter says “maybe.” What if the block has no matching entry? What if you find a tombstone within the cutoff?

   <details>
   <summary>Answer</summary>

   If the block has no match, try the next file. The tombstone ends the search with “not found.”

   </details>

6. Merge `cat, dog` with `ant, fox`. Which two keys come first, and why?

   <details>
   <summary>Answer</summary>

   `ant`, then `cat`. After copying `ant`, the merge compares `cat` with `fox`.

   </details>

7. A deeper file still holds `blue`. Why keep the tombstone even after the snapshot closes?

   <details>
   <summary>Answer</summary>

   Without it, a lookup could reach that file and bring back the deleted color.

   </details>

8. Writes start fast, then pause as L0 fills. What fell behind?

   <details>
   <summary>Answer</summary>

   Compaction. Flushes produced files faster than LevelDB could merge them.

   </details>

# Sources

- [O’Neil et al., The Log-Structured Merge-Tree](https://www.cs.umb.edu/~poneil/lsmtree.pdf)
- [Lu et al., WiscKey, §2 on LSM-trees and LevelDB](https://www.usenix.org/system/files/conference/fast16/fast16-papers-lu.pdf)
- [LevelDB 1.23 user guide on writes, snapshots, iteration and filters](https://github.com/google/leveldb/blob/1.23/doc/index.md)
- [LevelDB files and compaction](https://github.com/google/leveldb/blob/1.23/doc/impl.md)
- [LevelDB writes, recovery, lookups and version cleanup](https://github.com/google/leveldb/blob/1.23/db/db_impl.cc)
- [LevelDB file selection, levels and MANIFEST](https://github.com/google/leveldb/blob/1.23/db/version_set.cc)
- [LevelDB write thresholds and sequence numbers](https://github.com/google/leveldb/blob/1.23/db/dbformat.h)
- [LevelDB table synchronization](https://github.com/google/leveldb/blob/1.23/db/builder.cc)
- [LevelDB table layout](https://github.com/google/leveldb/blob/1.23/doc/table_format.md) and [block lookup](https://github.com/google/leveldb/blob/1.23/table/table.cc)
- [LevelDB merging iterator](https://github.com/google/leveldb/blob/1.23/table/merger.cc) and [scan visibility rules](https://github.com/google/leveldb/blob/1.23/db/db_iter.cc)
- [RocksDB tuning guide on amplification](https://github.com/meta/rocksdb/wiki/RocksDB-Tuning-Guide#amplification-factors)
- [Kafka Streams 4.4 persistent state stores](https://kafka.apache.org/44/streams/developer-guide/processor-api/)
- [Chang et al., Bigtable, §§4–5 on SSTables and memtables](https://www.usenix.org/legacy/event/osdi06/tech/chang/chang.pdf)
- [Bigtable schema design for time series](https://docs.cloud.google.com/bigtable/docs/schema-design-time-series)

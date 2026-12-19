# Erasure coding

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Erasure coding splits a file into pieces and calculates extra pieces that let you rebuild missing ones.** Suppose you upload a one-gigabyte (1 GB) video. In this example, six servers each store 0.25 GB. **Any four can rebuild the whole video.**

How can 0.5 GB of extra storage protect a 1 GB file? Follow the video through a power outage, then try recovering two missing values by hand.

1. [One video, two ways to store it](#1-one-video-two-ways-to-store-it)
2. [How the video survives a rack outage](#2-how-the-video-survives-a-rack-outage)
3. [How parity recovers two missing values](#3-how-parity-recovers-two-missing-values)
4. [When the space savings are worth it](#4-when-the-space-savings-are-worth-it)
5. [What can still go wrong](#5-what-can-still-go-wrong)

## 1. One video, two ways to store it

With **replication**, you put a complete copy on each of three servers. That takes 3 GB. Even if two servers fail, the third still holds the whole video.

Splitting the video into four equal pieces, called **data fragments**, takes just 1 GB. But if you lose a fragment, where will the missing quarter come from?

The storage service can calculate two extra pieces called **parity fragments**. Each combines information from all four quarters in a different way. The six fragments together take `6 × 0.25 GB = 1.5 GB`.

Each box shows what one server (node) stores. Pink marks the extra space for protection. Compare the two extra copies at the top with the two much smaller parity fragments below.

![erasure-coding-vs-replication.svg](images/erasure-coding-vs-replication.svg)

The bottom row uses a **Reed–Solomon** code. Read `4 + 2` as four data fragments plus two parity fragments. You can lose any two, even two that hold original data.

### Why 50% overhead also means 50% saved here

- **Overhead** measures extra space relative to the original. Adding 0.5 GB to 1 GB costs 50% extra.
- **Savings** depend on what you replace. Switching from 3 GB to 1.5 GB cuts storage in half.

The figures omit space for fragment labels and any padding needed to make the pieces equal.

## 2. How the video survives a rack outage

### Step 1 — Encode the video

![erasure-coding-encode.svg](images/erasure-coding-encode.svg)

Follow the video from left to right. The **encoder** keeps the four original quarters (`d1` through `d4`) and adds two parity fragments (`p1` and `p2`). A code that keeps the original data unchanged is **systematic**. To play the start of the video, the service can read directly from `d1`.

The six fragments form a **stripe**, a group protected together. We treat the video as one stripe. A file can span many stripes, each with its own parity. To recover the whole file, you need four distinct, valid fragments from **each stripe** of the same file version.

### Step 2 — Spread the fragments across racks

![erasure-coding-across-failure-domains.svg](images/erasure-coding-across-failure-domains.svg)

Each fragment goes to a different server. Servers in the same cabinet, or **rack**, can lose power together. That makes the rack a **failure domain**, a group of components that can fail together.

Suppose rack B loses power. Count the fragments outside the dashed box in each row.

- In the **top row**, `d3` and `d4` go offline. Four fragments remain, just enough to recover the video.
- In the **bottom row**, `p1` also sits in rack B. The same outage leaves only three fragments, one short.

To survive the loss of any one rack, put **at most two fragments of this stripe in each rack**.

### Step 3 — Rebuild the missing fragments

![erasure-coding-recovery.svg](images/erasure-coding-recovery.svg)

Return to the first rack layout. When playback reaches `d3`, the service knows that `d3` and `d4` are missing. Each is an **erasure**, a gap at a known position.

Follow the four arrows. The **decoder** already has half the video in `d1` and `d2`. It combines those bytes with `p1` and `p2` to rebuild just the missing half. Using reconstructed bytes to keep the video playing is a **degraded read**.

Playback can continue, but one more loss would prevent full recovery. **Repair** writes replacements for `d3` and `d4` to other servers. With all six available again, the stripe can survive two more losses.

## 3. How parity recovers two missing values

How can `p1` and `p2` recover `d3` and `d4`? Take one number from the same position in each data fragment. This puzzle uses ordinary arithmetic.

| Fragment | `d1` | `d2` | `d3` | `d4` |
|---|---:|---:|---:|---:|
| Value before the outage | 2 | 4 | 3 | 5 |

For `p1`, add the numbers. For `p2`, multiply them by 4, 3, 2 and 1 respectively before adding.

```text
p1 =     2 +     4 +     3 + 5 = 14
p2 = 4 × 2 + 3 × 4 + 2 × 3 + 5 = 31
```

Now hide `d3` and `d4`. Subtract the contributions of the two known numbers, `d1` and `d2`, from each total.

```text
     d3 + d4 = 14 − (2 + 4)         =  8
d3 + d3 + d4 = 31 − (4 × 2 + 3 × 4) = 11
```

The second line has **one extra `d3`**. The difference gives you `d3 = 11 − 8 = 3`. Substitute that into the first line and you get `d4 = 8 − 3 = 5`.

Saving the first total twice would leave you guessing. Both `3 + 5` and `2 + 6` give eight. The second total tells those possibilities apart.

A Reed–Solomon encoder can work one byte at a time. It combines the first byte of each data fragment to make the first byte of each parity fragment, then does the same at every position. It uses a **finite field** of 256 values, with arithmetic that keeps each result within one byte. The formulas ensure any four valid fragments in this layout give a unique answer.

## 4. When the space savings are worth it

### How to read other layouts

In a Reed–Solomon `k + m` layout, `k` counts data fragments and `m` counts parity fragments per stripe. You need any `k` valid fragments, so you can lose up to `m`. Each parity fragment is the size of one data fragment, so the extra storage fraction is `m / k`.

| Layout | Fragments stored | Needed to rebuild | Extra space |
|---|---:|---:|---:|
| `4 + 2` | 6 | 4 | 50% |
| `4 + 3` | 7 | 4 | 75% |
| `6 + 3` | 9 | 6 | 50% |
| `8 + 4` | 12 | 8 | 50% |

Both `4 + 3` and `6 + 3` tolerate three losses. With one fragment per server, `6 + 3` uses less space but needs nine servers instead of seven.

### The cost of a repair

Suppose only `d3` is lost. A typical `4 + 2` repair reads four fragments of 0.25 GB each. That’s **1 GB read to replace 0.25 GB**. Moving those bytes uses network bandwidth, and decoding takes processor time. With replication, a server can copy data directly from a surviving replica.

For an archive of finished videos, the storage savings can outweigh occasional repair work. The Hadoop Distributed File System (HDFS) offers `6 + 3` coding for files and can rebuild missing fragments in the background.

For small records that change often, replication can be simpler. Each change to coded data requires a matching parity update. The Ceph file system can use erasure coding for file contents and replication for metadata such as file names.

## 5. What can still go wrong

**A server returns damaged bytes.** A **checksum** is a small value calculated from data. If it differs from the saved checksum, the service can treat that fragment as an erasure. In `4 + 2`, if two were already missing, rejecting a third leaves too few.

**A download stalls.** Availability means you can read the video now. An outage can make three fragments unreachable without destroying any data. A service may also require a safety margin. With `min_size=5`, Ceph requires five available fragments for client requests, even though four suffice for recovery.

**A repair takes too long.** If three fragments of one `4 + 2` stripe are destroyed before repair, the remaining three cannot rebuild it. **Durability** is the chance of keeping data over time. It depends on how often failures occur, which ones happen together and how fast repairs finish.

**Someone overwrites the video.** All six new fragments describe the new upload. To recover the old video, you need a retained version or a backup.

## Check your understanding

1. How much storage does a 12 GB video need with three copies? With `4 + 2`?

   <details>
   <summary>Answer</summary>

   Three copies take 36 GB. With `4 + 2`, each quarter is 3 GB, so six fragments take 18 GB.

   </details>

2. A file spans two `4 + 2` stripes. Can it survive four missing fragments?

   <details>
   <summary>Answer</summary>

   Yes, if each stripe loses two. If either stripe loses three or more, you cannot recover the whole file from the remaining fragments.

   </details>

3. In the top rack layout, what happens if rack C loses power instead of rack B?

   <details>
   <summary>Answer</summary>

   Both parity fragments go offline. All four data fragments remain, so the video can be read directly and the service can calculate fresh parity.

   </details>

4. The video plays while rack B is offline. Does that prove repair finished?

   <details>
   <summary>Answer</summary>

   No. A degraded read can rebuild the requested bytes without saving replacements. Repair restores the missing fragments in storage.

   </details>

5. In the puzzle, suppose `d3 + d4 = 8` and `d3 + d3 + d4 = 13`. What are the missing values?

   <details>
   <summary>Answer</summary>

   The extra `d3` accounts for the difference, so `d3 = 13 − 8 = 5` and `d4 = 8 − 5 = 3`.

   </details>

6. A `6 + 3` stripe loses two data fragments and one parity fragment. Can you recover it?

   <details>
   <summary>Answer</summary>

   Yes. Four data and two parity fragments remain. Any six valid fragments from that stripe and version suffice.

   </details>

7. Only four fragments are reachable in `4 + 2`. One fails its checksum. Is the video permanently lost?

   <details>
   <summary>Answer</summary>

   Only three are usable now. The video can still be recovered if a fourth valid fragment comes back online.

   </details>

# Sources

- [RFC 5510 — Reed–Solomon encoding and decoding](https://www.rfc-editor.org/rfc/rfc5510.html#section-8)
- [Backblaze — How Reed–Solomon erasure coding works](https://www.backblaze.com/blog/reed-solomon/)
- [Apache Hadoop 3.4.3 — HDFS erasure coding, rack placement and recovery](https://hadoop.apache.org/docs/r3.4.3/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html)
- [Microsoft Learn — Shared power and rack failure domains](https://learn.microsoft.com/en-us/windows-server/failover-clustering/topologies)
- [Ceph Squid — Erasure-coded storage, overhead and recovery](https://docs.ceph.com/en/squid/rados/operations/erasure-code/)
- [Ceph Squid — How many fragments a repair reads](https://docs.ceph.com/en/squid/rados/operations/erasure-code-lrc/)
- [Ceph Squid — BlueStore checksums](https://docs.ceph.com/en/squid/rados/configuration/bluestore-config-ref/#checksums)
- [Ceph Squid — Placement group states and minimum size](https://docs.ceph.com/en/squid/rados/operations/pg-states/)
- [Backblaze — Durability, failure rates and repair times](https://github.com/Backblaze/erasure-coding-durability)
- [Amazon S3 — Recovering previous object versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [System Design — Durability in S3-like object storage](../../system%20design/24.%20S3-like%20Object%20Storage/Readme.md#durability)

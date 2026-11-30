# Concurrency. ConcurrentHashMap

<sub>[Back to Java](../Readme.md#content)</sub>

**`ConcurrentHashMap` was introduced in Java 5 (JDK 1.5) as a thread-safe hash table.**

Two threads can safely share a `ConcurrentHashMap`. Suppose both are counting the word `"apple"`. Each can look up its count with `get`. To **add one**, use `merge`, which reads and updates the count in one atomic operation. If each thread reads the count and writes back its own answer in separate calls, one increment can disappear.

1. [What the map stores](#1-what-the-map-stores)
2. [How to update one key atomically](#2-how-to-update-one-key-atomically)
3. [How a key reaches its bin](#3-how-a-key-reaches-its-bin)
4. [Time complexity of the main methods](#4-time-complexity-of-the-main-methods)
5. [What another thread can see](#5-what-another-thread-can-see)
6. [Counting frequent events with LongAdder](#6-counting-frequent-events-with-longadder)
7. [Choosing a map in an interview](#7-choosing-a-map-in-an-interview)

## 1. What the map stores

In `ConcurrentHashMap<String, Integer>`, the **key** is a string and the **value** is an integer. One key and its current value form a **mapping**, such as `"apple" → 1`. Each key has at most one value. Several keys may have the same value.

```java
import java.util.concurrent.ConcurrentHashMap;

public final class ConcurrentHashMapBasics {
    public static void main(String[] args) {
        ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();
        counts.put("apple", 1);
        counts.merge("apple", 1, Integer::sum);

        System.out.println(counts.get("apple")); // 2
        System.out.println(counts.get("pear"));  // null
    }
}
```

`put` sets the value. `merge("apple", 1, Integer::sum)` inserts `1` if the key is absent. If it is present, `Integer::sum` adds the old value and the supplied `1`.

Passing a `null` key or value to `put` throws `NullPointerException`. That makes a `null` result from `get("pear")` unambiguous. This lookup found no mapping, though another thread can insert one immediately afterward. If a cache needs to remember that a search found no result, a `ConcurrentHashMap<String, Optional<Result>>` can store `Optional.empty()` for that key.

## 2. How to update one key atomically

**Atomic** means a change takes effect as one indivisible operation. Suppose the count is already `0`. The expression `counts.put("apple", counts.get("apple") + 1)` fits on one line, but it makes two map calls. Follow the two threads across the top of the diagram. On the left, both read `0` before either writes. Both then store `1`. On the right, the second `merge` adds to the first one's result, so the count reaches `2`.

The lower-left panel matches each update rule to an atomic method, and the lower-right **happens-before** arrows show why a reader that retrieves the stored object sees the state written before `put`.

![concurrenthashmap-atomic-operations.svg](images/concurrenthashmap-atomic-operations.svg)

Suppose two threads each call `recordWord(counts, "apple")` once on the same initially empty map.

```java
static void recordWord(ConcurrentHashMap<String, Integer> counts, String word) {
    counts.merge(word, 1, (oldCount, added) -> oldCount + added);
}
```

Whichever call goes first inserts `1`. The other finds `1` already stored and atomically adds its own `1`, leaving the count at `2`.

Choose a method that expresses the whole decision in one call.

| What must happen together? | Method | What the caller gets |
|---|---|---|
| Install an already-built value only if the key is absent | `putIfAbsent(k, v)` | The existing value, or `null` if this call inserted `v` |
| Build a value only when the key is absent | `computeIfAbsent(k, f)` | The existing or computed value |
| Change or delete a mapping only if its value still matches | `replace(k, old, next)`, `remove(k, old)` | `true` if the change succeeded |
| Calculate from the current value, including absence | `compute(k, f)` | The new value. The function receives `null` for an absent key |
| Recalculate only an existing mapping | `computeIfPresent(k, f)` | The new value, or `null` if absent or removed |
| Insert a starting value or combine it with the current one | `merge(k, v, f)` | The resulting value |

A **callback** is a function the map invokes for you, written as `f` in the table. With `computeIfAbsent`, the map calls it once for an invocation that finds the key absent. A `null` result leaves the key absent. An exception propagates and leaves it absent too. A later call can therefore try again, including after a successful mapping is removed. With `compute`, `computeIfPresent`, or the combining function in `merge`, returning `null` removes an existing mapping.

Keep these callbacks short and let the map install the value they return. Modifying the same map inside the callback violates the contract. A database call inside a callback can make other writers wait. If the map detects a recursive update that would never finish, it throws `IllegalStateException`. An external side effect, such as sending a message, can happen again on a later invocation.

**Where does atomicity end?** A transfer that debits one account and credits another needs two keys. Even with two atomic `compute` calls, a reader can see the debit before the credit. To keep the total balance consistent, use a lock that every relevant reader and writer takes, or represent both balances in one immutable value and replace it atomically.

Wrapping the transfer in `synchronized (map)` coordinates only callers that also take that lock, so ordinary `get` and `put` calls on the `ConcurrentHashMap` can still run between the debit and the credit.

## 3. How a key reaches its bin

The Java API guarantees that an update such as `merge` is atomic for its key. The bin layout, locking choices, and time estimates in sections 3 and 4 describe the **OpenJDK 26 implementation**. These details can change across releases.

OpenJDK stores entries in an array. Each slot is a **bin** (or **bucket**), and each stored entry is a **node**. The number of slots is the table's **capacity**. A **resize** grows the table and redistributes its entries. The map mixes bits from the key's `hashCode()` and uses the result to pick a bin. Different keys landing in the same bin cause a **collision**. In the diagram, bin 1 holds a linked list of three nodes. A lookup for C checks that bin and follows the links until it finds C.

![concurrenthashmap-internal-structure.svg](images/concurrenthashmap-internal-structure.svg)

### Why hashes 1 and 17 split when the table doubles

The table length is a power of two. To choose a bucket, the map calculates `hash & (capacity - 1)` using the stored, mixed hash. The `&` operator keeps the bits selected by the mask `capacity - 1`. In the diagram, follow the same two hashes from left to right.

![concurrenthashmap-bucket-index-16-32.svg](images/concurrenthashmap-bucket-index-16-32.svg)

With **16 buckets**, the mask is `15` (`01111` in binary). Hashes `1` (`00001`) and `17` (`10001`) both end in `0001`, so both select **bucket 1**. With **32 buckets**, the mask becomes `31` (`11111`) and includes the fifth bit, worth 16. That bit is zero in hash `1`, so it stays in **bucket 1**. It is one in hash `17`, so that entry moves to **bucket 17** (`1 + 16`). The stored hashes stay the same. If every key has hash `1`, every entry still selects bucket 1 after the resize.

### Reading and writing within a bin

- **Finding a key.** Within the selected bucket, the map checks the stored hash and key equality. Keep the fields used by `hashCode()` and `equals()` stable while a key is stored. A changed hash can send a lookup to the wrong bin. A change to equality can make a previously matching key miss the entry even in the right bin.
- **Reading.** A `get` generally proceeds without taking the writer's lock. Its *acquire read* of the slot imposes a memory-ordering rule without taking a lock. The reader sees the node reference before reading the node's fields. The node's value and next-node link are `volatile`, so readers can observe updates while writers work.
- **Writing.** **Compare-and-set (CAS)** atomically replaces a slot's value only if the slot still holds the expected value. To insert the first node, `put` uses `null` as the expected value. An update in an occupied bin normally synchronizes on the bin's head. Writers in different bins can proceed independently. Even different keys can delay each other if they share a bin.
- **Handling collisions.** A crowded list can become a balanced red-black tree, as in bin 3. OpenJDK 26 uses a tree-conversion threshold of 8 and requires a table capacity of at least 64. A smaller table grows first. When a resize splits a tree, a resulting group of at most 6 nodes becomes a list.

The fixed array of lockable segments belongs to the JDK 7 design. OpenJDK has used a single table of bins since Java 8. The constructor's `concurrencyLevel` argument serves as an initial sizing hint.

## 4. Time complexity of the main methods

Start by asking **what the map has to visit**. A key identifies one bin. A value could be in any bin. Let `n` be the number of mappings. **O(1)** means the work stays bounded as `n` grows. **O(n)** means a full pass takes roughly twice the work when there are twice as many entries at the same table density.

**Expected** assumes hashes spread keys evenly on average. **Amortized** spreads the total work over a sequence of operations, including the occasional expensive one. Count hashing and comparison as constant-cost operations, and consider waiting for other threads separately. A slow `hashCode()` or time spent waiting for a writer can dominate the elapsed time of a call.

### Operations on one key

| Methods | Usual time | Why |
|---|---|---|
| `get`, `getOrDefault`, `containsKey` | Expected **O(1)** | Hashing selects one bin, whose expected length stays small as the map grows. |
| `put`, `putIfAbsent` | Expected **O(1)**, amortized for insertions | Search one bin, then update or link one node. Occasional growth adds work to an insertion. |
| `remove(k)`, `remove(k, v)`, both forms of `replace` | Expected **O(1)** | Find the key in its bin, check the expected value if supplied, then unlink or update one node. |
| `compute`, `computeIfAbsent`, `computeIfPresent`, `merge` | Expected **O(1)** map work **plus the callback** if invoked | The decision concerns one mapping. Insertions have the same amortized growth cost as `put`. |

**Can one key lookup take O(n)?** Let `b` be the number of entries in the chosen bin. A list examines up to `b` keys one by one, taking **O(b)**. A balanced tree takes **O(log b)** when the hashes or key comparisons let it choose one branch at each fork.

Suppose every key returns the same hash and the keys have no usable comparison order. To establish that a key is missing, a tree search can explore both branches and examine all `b` keys. If all `n` keys share that bin, this lookup is **O(n)**. A tree-bin reader can also follow the linked nodes while a writer is restructuring the tree.

**How much can a callback add?** If a `compute` callback loops through a list of 100 items, it performs 100 iterations in addition to the lookup. For a list of `k` items that work is **O(k)**, even when the map has only one entry.

### Operations on the table or its counters

Let `C` be **capacity**, the number of allocated table slots. In a normally filled table, capacity is proportional to `n`, so a full scan is usually called **O(n)**. More precisely it is **O(C + n)** because it checks empty slots too. For these estimates, assume no competing updates and constant-time bulk callbacks.

| Methods | Time | What gets visited? |
|---|---|---|
| `containsValue(v)`, `search` | Up to **O(C + n)**, usually **O(n)** for a miss | A value has no index of its own. A value check or search can stop at a match. A miss must rule out every entry. |
| `keySet()`, `values()`, `entrySet()` | **O(1)** to obtain the view | The view refers back to the map. Creating it copies no entries. |
| Full iteration, `forEach`, `reduce` | **O(C + n)** total work, usually **O(n)** | Find every occupied bin and visit every entry to emit it, run the action, or contribute to the reduction. |
| `replaceAll` | Expected **O(C + n)**, usually **O(n)** | Walk all entries, compute each new value, then look up and replace that mapping. A competing writer can cause a retry. |
| `clear()` | **O(C + n)**, usually **O(n)** | Walk the slots, count the nodes removed from each occupied bin, and clear its head. The allocated table is retained. |
| `putAll(source)` | Expected **O(m)** for `m` incoming mappings if the source takes O(m) to traverse and the destination has enough capacity | Read each source entry and insert or replace its key. If the destination grows, transferring its existing entries adds work too. |
| `size()`, `isEmpty()`, `mappingCount()` | **O(1)** with respect to `n` on a fixed machine | Read a base count and sum the extra counter slots allocated when writers compete. For `s` such slots this takes **O(1 + s)**. Their number is bounded by the processor configuration. |

For example, suppose a map once held thousands of entries and now holds **three** in a table with **16,384 slots**. `containsKey("pear")` can jump directly to the relevant bin. A failed `containsValue(7)` must inspect all 16,384 slots and check the three stored values. Creating `values()` is cheap. Asking for every value pays for that same walk. This is where the capacity term matters.

### Why one insertion can pay for a resize

The table normally doubles as it approaches about three mappings per four slots. Follow **old bin 3** in the diagram. When capacity grows from 8 to 16, one more hash bit distinguishes entries that stay at 3 from entries that move to 11 (`3 + 8`). The old slot receives a **forwarding node** that directs readers to the new table. Writers can claim separate ranges of old bins and help transfer them.

![concurrenthashmap-cooperative-resize.svg](images/concurrenthashmap-cooperative-resize.svg)

With well-distributed keys at the usual growth threshold, allocating the larger table, checking the old slots, and redistributing their entries takes **O(n) total work**. A single inserting thread can do it all. Other writers can share that work, and supplying a reasonable expected mapping count as `initialCapacity` can avoid intermediate transfers.

**Why is insertion still amortized O(1)?** Consider growing from 16 to 32 to 64 to 128 slots. The three old tables contain `16 + 32 + 64 = 112` slots between them, fewer than the 128 slots in the final table. Doubling keeps that sum proportional to the final capacity. Spread over all the insertions that filled those tables, the extra work per insertion is constant on average.

## 5. What another thread can see

**Safe publication** means a reader can rely on seeing an object's initialized state when it receives the reference. Follow the lower-right panel of the diagram in section 2 from initialization through `put("job", payload)` to a `get("job")` that returns that same object. The initialization **happens-before** the reader uses the retrieved object, so the reader sees those earlier writes. If the retrieval overlaps an update, it can see the old or the new mapping. For example, it can see absence while another thread is still computing the first value. Subsequent mutations inside a stored object need their own protection. Publishing an `ArrayList` through the map does not make concurrent calls to the list's `add` safe.

**Across keys**, iteration is **weakly consistent**. Use each iterator from one thread at a time. Other threads can update the map during the traversal. The iterator can see some changes and miss others, and concurrent updates do not cause `ConcurrentModificationException`. The order is unspecified.

A **snapshot** represents all mappings as they stood at one instant. If one thread calls `putAll` or `clear`, an iterator can see its effects on some keys before others. Copying with `new HashMap<>(map)` can likewise capture a mixture of states. To take a snapshot, coordinate with writers during the copy and account for any mutable value objects it shares.

**Counts and decisions.** During concurrent changes, `size()` and `mappingCount()` are useful for monitoring. `size()` returns an `int` capped at `Integer.MAX_VALUE`. `mappingCount()` returns a `long`. Neither reserves space. With 99 entries and a limit of 100, two threads can both see room and then insert different keys, ending at 101.

**Parallel bulk operations.** `forEach` applies an action, `search` can finish when a function returns a non-null result, and `reduce` combines contributions into one result. For example, `counts.reduceValues(10_000, Integer::sum)` adds the counts. The `10_000` is the estimated number of mappings at which the work may be split among workers. With no values this overload returns `null`.

A threshold of `Long.MAX_VALUE` requests sequential execution and `1` requests maximum parallelism using the common fork/join pool. Workers can divide the scan, but a complete sum still needs every contribution. Use a combining function such as addition that gives the same result when inputs are reordered or regrouped. A concurrent reduction has the same snapshot limitation as iteration.

## 6. Counting frequent events with LongAdder

If many threads record the same word, every `merge` competes to replace the same integer. A `LongAdder` can spread its increments across several internal counters. The map's job is to install one shared adder for the word. The adder's job is to handle concurrent increments.

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.LongAdder;

public final class FrequencyCounter {
    public static void main(String[] args) throws InterruptedException {
        ConcurrentHashMap<String, LongAdder> frequencies = new ConcurrentHashMap<>();
        Runnable recordBatch = () -> {
            for (int i = 0; i < 10_000; i++) {
                LongAdder count = frequencies.computeIfAbsent("apple", word -> new LongAdder());
                count.increment();
            }
        };

        Thread first = new Thread(recordBatch);
        Thread second = new Thread(recordBatch);
        first.start();
        second.start();
        first.join();
        second.join();
        System.out.println(frequencies.get("apple").sum()); // 20000
    }
}
```

The two `join()` calls wait for both workers to finish, so the final sum is exact. While increments are in progress, `sum()` can miss an overlapping update. This pattern also assumes the mapping stays in place. If another thread removes the adder between `computeIfAbsent` and `increment`, the increment can go to a counter that the map no longer holds.

## 7. Choosing a map in an interview

| Requirement | Choice and reason |
|---|---|
| One thread owns the data | `HashMap` supports ordinary lookups and permits a null key and null values. |
| Many threads read and update independent keys | `ConcurrentHashMap` supports atomic changes to individual mappings and allows reads to overlap writes. |
| Several actions must share one lock | `Collections.synchronizedMap` can use one lock for all access through the wrapper. Hold that same wrapper lock around the whole sequence or traversal. |
| Callers need sorted keys or range queries during updates | `ConcurrentSkipListMap` keeps keys ordered and supports range views. |
| Only membership matters | `ConcurrentHashMap.newKeySet()` supplies a concurrent set. For an existing map, `keySet()` supports removal, and `keySet(v)` also supports adding a key with the supplied value. |

For a shared cache, a concurrent map can handle lookup and atomic installation. If the cache must expire or evict entries, those policies need separate support.

**A short interview answer.** “I'd use `ConcurrentHashMap` when threads share a lookup table and each change concerns one key. Reads generally proceed without locking. For a counter I'd use `merge` so two increments can't overwrite one another. With good hashes a key lookup is expected O(1). Looking for a value can scan the entire table, and an insertion that grows the table can also take linear work. If a rule spans two keys, I'd coordinate the whole change.”

## Check your understanding

1. A lookup for `"pear"` returns `null`. What did you learn, and can another thread insert that key before your next call?

   <details>
   <summary>Answer</summary>

   The lookup observed no mapping. Stored values cannot be null. Another thread can insert the key immediately afterward.

   </details>

2. Two threads both want to add one to a count of zero. How can the result be one? Which call gives two?

   <details>
   <summary>Answer</summary>

   Both can read zero before either writes one. Two calls to `merge(key, 1, Integer::sum)` apply their increments atomically to the same mapping, taking it from zero to one to two.

   </details>

3. A cache uses `computeIfAbsent`. After the callback has run for a key, when can a later call run it again?

   <details>
   <summary>Answer</summary>

   A later call runs the callback if it finds the key absent. Returning `null` or throwing an exception leaves the key absent. If the map stored a value, removing that mapping allows another attempt.

   </details>

4. Can two atomic `compute` calls hide the intermediate state of a transfer between two accounts?

   <details>
   <summary>Answer</summary>

   A reader can see the debit before the credit. Each call protects one change. To make the transfer appear indivisible, coordinate every relevant reader and writer or store both balances in one atomically replaced value.

   </details>

5. Why might writers updating two different keys delay each other?

   <details>
   <summary>Answer</summary>

   Both keys can select the same occupied bin, so updates to them may need the same bin lock.

   </details>

6. A large table holds three mappings. Which costs more, checking for an absent key, checking for an absent value, or asking for the size? Why?

   <details>
   <summary>Answer</summary>

   The missing value requires a full scan of slots and entries. A key normally leads to one short bin. The size calculation reads maintained counters, so it skips the table.

   </details>

7. Suppose every key has the same hash and the keys have no comparison order. What can a failed lookup cost, even if the bin is a balanced tree?

   <details>
   <summary>Answer</summary>

   O(n). At a fork the map may have to search both subtrees to rule out a matching key. With every mapping in that bin, it can end up checking every key.

   </details>

8. How can a single `put` take linear work while insertions average constant work?

   <details>
   <summary>Answer</summary>

   A `put` can transfer a whole table. Doubling capacity makes each transfer leave room for many more insertions, so the summed transfer work grows linearly with the number inserted.

   </details>

9. A writer fills a list and publishes it with `put`. What can a reader rely on when `get` returns that list?

   <details>
   <summary>Answer</summary>

   The reader sees the initialization that preceded insertion. If threads later append concurrently, the list needs its own thread safety.

   </details>

10. Can a copy made with `new HashMap<>(map)` while writers are active serve as a point-in-time snapshot?

    <details>
    <summary>Answer</summary>

    The copy can mix entries observed at different times. Coordinate with the writers if every entry must come from the same instant.

    </details>

11. In the frequency example, why wait for the workers before taking the sum? What would removing a counter during recording change?

    <details>
    <summary>Answer</summary>

    Once the workers finish, the sum includes all their increments. Removal can detach the counter after a worker has obtained it, so the worker might increment an object no longer reachable through the map.

    </details>

12. A live registry needs to return all keys between two bounds in sorted order. Which map fits that requirement?

    <details>
    <summary>Answer</summary>

    `ConcurrentSkipListMap` maintains key order and provides range views. `ConcurrentHashMap` provides no ordering guarantee.

    </details>

# Sources

- [Java SE 26 — ConcurrentHashMap API, atomic methods, traversal and bulk operations](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)
- [OpenJDK 26 — complete ConcurrentHashMap implementation](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java), [tree thresholds](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L550-L565), [acquire reads and CAS](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L773-L780), [putVal and bin locking](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L1025-L1092)
- OpenJDK 26 implementation behind the complexity estimates — [key and value lookups](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L949-L1005), [clearing bins](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L1203-L1234), [resizing and counters](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L2351-L2684), [tree-bin search](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java#L2760-L2787)
- [Java SE 26 — VarHandle.getAcquire and memory ordering](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/invoke/VarHandle.html#getAcquire(java.lang.Object...))
- [Java SE 26 — ConcurrentMap memory consistency](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ConcurrentMap.html)
- [Java SE 26 — Optional.empty](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Optional.html#empty())
- [Java SE 26 — LongAdder and concurrent sums](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html)
- [Java SE 26 — Thread.join](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Thread.html#join())
- [Java SE 26 — Map and mutable keys](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html)
- [OpenJDK 7 — segmented ConcurrentHashMap implementation](https://github.com/openjdk/jdk7u/blob/master/jdk/src/share/classes/java/util/concurrent/ConcurrentHashMap.java)
- [OpenJDK 8 — ConcurrentHashMap table of bins](https://github.com/openjdk/jdk8u/blob/master/jdk/src/share/classes/java/util/concurrent/ConcurrentHashMap.java)
- [Java SE 26 — HashMap](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashMap.html)
- [Java SE 26 — Collections.synchronizedMap and traversal](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#synchronizedMap(java.util.Map))
- [Java SE 26 — ConcurrentSkipListMap ordering and range operations](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ConcurrentSkipListMap.html)

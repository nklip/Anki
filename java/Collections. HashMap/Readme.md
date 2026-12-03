# Collections. HashMap

<sub>[Back to Java](../Readme.md#content)</sub>

**`HashMap` was introduced in Java 1.2 as a hash-table implementation of `Map` that lets you store and retrieve values by key.**

A bus route number can be a **key** and its destination the **value**. To find route 10, a hash map uses the key to select one part of its table, called a **bucket**. It checks the keys in that bucket for a match. When keys spread evenly, the average lookup work stays roughly constant as the map grows. In an interview, that is **expected O(1)** time.

1. [Store and retrieve a destination](#1-store-and-retrieve-a-destination)
2. [How a lookup finds the right key](#2-how-a-lookup-finds-the-right-key)
3. [Time complexity](#3-time-complexity)
4. [What happens when the table grows](#4-what-happens-when-the-table-grows)
5. [Choose a key that stays findable](#5-choose-a-key-that-stays-findable)
6. [Count trips by route](#6-count-trips-by-route)
7. [Iteration, order, and thread safety](#7-iteration-order-and-thread-safety)

## 1. Store and retrieve a destination

In the Java Collections Framework, `Map` and `Collection` are separate interface hierarchies. A `Map<Integer, String>` associates each integer key with at most one string value. Its `values()` method gives you a `Collection<String>` of destinations. Predict what happens when route 10 gets a new destination.

```java
import java.util.HashMap;
import java.util.Map;

class BusRoutes {
    public static void main(String[] args) {
        Map<Integer, String> routes = new HashMap<>(8);
        routes.put(2, "Park");
        routes.put(10, "Lake");
        String previous = routes.put(10, "Pier");

        System.out.println(previous);       // Lake
        System.out.println(routes.get(10)); // Pier
        System.out.println(routes.size());  // 2
    }
}
```

The third `put` updates route 10 and returns its previous destination. The **size** counts distinct keys, so it stays at two. The constructor's `8` requests eight **buckets**. OpenJDK allocates the table on the first insertion, and several keys can share one bucket.

**What does a null result mean?** A `HashMap` allows one `null` key and any number of keys with `null` values. If you add `routes.put(7, null)`, both `get(7)` and `get(99)` return `null`. Only `containsKey(7)` is true. Likewise, `getOrDefault(7, "Unknown")` returns the stored `null`, while the absent route 99 gets the fallback. A `null` return from `put` can also mean either an absent key or a previous null value.

## 2. How a lookup finds the right key

**What can your code rely on?** The `HashMap` API specifies that putting an equal key replaces its value and describes constant-time lookup when hashes spread keys well. It leaves the hash-mixing formula, power-of-two bucket count, tree-conversion thresholds, and one-bit split during growth to the implementation. The diagrams show how **OpenJDK 26** makes those choices. Code that relies on their exact values or on a particular tree shape can break if the implementation changes.

A **hash code** is an integer supplied by the key's `hashCode()` method. OpenJDK mixes its high bits into its low bits to produce the **spread hash**. Each entry stores that number, and part of it selects a bucket. Two unequal keys can land in the same bucket. This is a **collision**, and both entries can coexist.

“**Bucket**” and “**bin**” mean the same thing in Java’s `HashMap` and `ConcurrentHashMap`: a position in the internal table that groups entries mapped to the same index. Both implementations use both terms—in fact, their source code describes them as a “binned (bucketed) hash table.” Entries in a bucket or bin can be organized as a linked list or a tree. The wording is simply a terminology preference; “bin” does not imply thread safety. `ConcurrentHashMap` gets its thread safety from atomic operations and synchronization, not from a different concept of a bucket.

Follow `routes.get(10)` in the eight-bucket table. The integer keys 2 and 10 have hash codes 2 and 10. Their last three binary digits are both `010`, so both entries are in bucket 2. Lookup skips route 2 because its stored hash differs, matches route 10, and returns `"Pier"`.

![hashmap-bucket-lookup.svg](images/hashmap-bucket-lookup.svg)

In an ordinary bucket, entries form a linked list. Each entry stores its key, value, spread hash, and a link to the next entry. On `get`, the stored hash must match first. Then either the keys are the same object or the incoming key's `equals()` must accept the stored key. If the search ends without a match, `get` returns `null`. A `put` uses the same matching rule to decide whether to replace a value or add a new entry.

## 3. Time complexity

Let **n** be the number of entries, **c** the number of buckets, and **b** the number of entries in the bucket being searched. Assume a key's hashing, equality, and ordering checks each take constant time. For a value search, assume constant-time value equality too.

| Operation | Time | What determines the cost? |
|---|---|---|
| `get(key)`, `containsKey(key)`, `remove(key)` | Expected **O(1)** | Well-spread hashes keep the selected bucket short. A search can take **O(n)** if all keys collide. |
| `put(key, value)` | Expected **amortized O(1)** | Most insertions touch one short bucket. Collisions can force an O(n) search. An insertion that triggers growth also pays for the resize. |
| `containsValue(value)` | **O(c + n)** worst case | Values have no index. An absent value can require scanning the whole table. |
| Visit every entry with `entrySet()`, `keySet()`, or `values()` | **O(c + n)** | Traversal passes empty buckets as well as stored entries. |
| Resize a table of ordinary list buckets | **O(c + n)** per resize | Scan the old buckets and redistribute the entries. At the usual growth threshold this is **O(n)**. Rebuilding a tree bucket can add work. |
| `size()`, `isEmpty()` | **O(1)** | The map maintains an entry count. |

**Expected** describes how much work a lookup takes when hashes spread keys well. **Amortized** describes a sequence of operations. One `put` can move thousands of entries, but after a doubling, many new keys usually fit before the next resize. Spreading those occasional costs across the insertions gives constant expected cost per insertion.

### Can a balanced tree still take linear time?

In a list of **b** entries, a miss checks up to **b** candidates. OpenJDK can turn a crowded bucket into a **red-black tree**, a search tree that keeps its height small. Each `TreeNode` is one entry with links to its children.

Read the diagram from the map on the left to the entries on the right.

- **Capacity and size.** The array has 64 buckets, large enough for `put` to convert a crowded list into a tree. Just three buckets hold all 13 entries. Bucket 0 holds the null key, bucket 3 holds three linked entries, and bucket 42 holds nine tree entries.
- **`loadFactor` and `threshold`.** The load factor sets the usual growth limit in entries per bucket on average. Here `64 × 0.75 = 48`, so the threshold is 48 total entries. Entries sharing a bucket each count.
- **`modCount`.** This counter tracks structural changes such as adding or removing a mapping. An iterator checks it to detect changes made while it walks the entries.

![hashmap-internal-organization.svg](images/hashmap-internal-organization.svg)

Tree lookup is **O(log b)** when each comparison selects one branch. Distinct hashes can do this. For equal hashes, OpenJDK can use the keys’ natural ordering (`Comparable.compareTo`) if it distinguishes them. Following one branch at each level keeps the number of checks proportional to the tree’s height. If many keys have identical hashes and their ordering cannot distinguish them, a miss may explore both branches repeatedly. That costs **O(b)** and reaches **O(n)** when all entries share that bucket. Inserting an unequal key can require the same search to rule out an existing mapping.

**In an interview**, you could say, “I expect constant-time lookup because hashing selects one bucket. Insertion is amortized constant time because of occasional resizes. Bad collisions can make a lookup linear, and visiting every entry costs capacity plus size.”

## 4. What happens when the table grows

An ordinary `new HashMap<>()` first allocates 16 buckets on insertion in OpenJDK 26. With the default load factor of `0.75`, its threshold is `16 × 0.75 = 12` entries. With well-spread keys, inserting the 13th distinct key with `put` doubles capacity to 32. Replacing an existing value leaves the size and capacity alone.

In the smaller bus example, suppose more routes arrive and the table grows from 8 to 16 buckets. Follow the two original routes. The larger table uses one more bit of each stored hash to select a bucket.

![hashmap-resize-split.svg](images/hashmap-resize-split.svg)

Route 2 stays in bucket 2. Route 10 moves from bucket 2 to bucket `2 + 8 = 10`. Both keep their original hashes. The bucket mask grows from `0111` to `1111`, so it now includes the bit where 2 and 10 differ. In general, doubling sends an entry from bucket `j` to either `j` or `j + oldCapacity`. OpenJDK reuses the stored hashes during this redistribution, also called **rehashing**. It does not call every stored key's `hashCode()` again.

### How the bucket index is calculated

For a non-null key with raw hash `h`, OpenJDK computes `hash = h ^ (h >>> 16)`. The unsigned right shift `>>>` moves the upper half of the 32-bit hash into the lower half and fills from the left with zeros. The shift distance is **always 16 bits**, independent of the default capacity of **16 buckets**. Resizing changes the bucket count and leaves the shift distance alone. Exclusive OR (`^`) sets a bit where its inputs differ.

Take a raw hash of 65,538. Each group below contains 16 bits. Follow the rightmost bit through the XOR.

```text
h              0000000000000001 0000000000000010   (65,538)
h >>> 16       0000000000000000 0000000000000001   (1)
h ^ (h >>> 16) 0000000000000001 0000000000000011   (65,539)
```

The index is `hash & (capacity - 1)`. Bitwise AND (`&`) keeps a bit only where both inputs have a 1. At capacity 8 the mask is `0111`, which keeps the lowest three bits. Using the raw hash would pick bucket **2** (`010`). Using the spread hash picks bucket **3** (`011`). A high bit has now influenced the choice in an eight-bucket table.

Spreading can use differences already present in the raw hashes. If `hashCode()` returns the same number for every key, every spread hash will also be identical, and all entries still collide. A null key uses hash 0 and goes to bucket 0.

### Follow-up questions about sizing

- **When does a bucket become a tree?** On the OpenJDK 26 `put` path, adding a ninth distinct key to an eight-entry list requests conversion. At capacity 64 or greater, the bucket becomes a tree. Below 64, the table grows instead, which may separate colliding keys before the load threshold is reached. Other insertion methods can check at a different count. A small part of a split tree can become a list again.
- **How would you size a map for 100 routes?** Since Java 19, `HashMap.newHashMap(100)` asks for room for 100 **mappings**. `new HashMap<>(100)` requests initial **bucket capacity**. On the first insertion, OpenJDK allocates 128 buckets and sets the growth threshold to 96 entries. Oversizing also has a cost when you iterate over empty buckets.

## 5. Choose a key that stays findable

**Equal keys must have equal hash codes.** Unequal keys may share a hash because the map can still tell them apart with `equals()`. A class that inherits `Object.equals()` uses object identity for equality. When you define value equality, override `equals()` and `hashCode()` together.

Suppose you override only `equals()` so that two separate route keys compare equal by number. Their inherited hash codes can still differ. When you store one key and look up the other, OpenJDK can search a different bucket and miss the entry. Even if both hashes select the same bucket, a different stored spread hash rules out the entry before `equals()` is called.

### What happens if a stored key changes?

This key uses its route number for both equality and hashing. Predict what happens when that number changes from 1 to 17 after insertion. The `Map` contract leaves behavior unspecified once a key changes in a way that affects equality. The comments show the result for this example in OpenJDK.

```java
import java.util.HashMap;

class MutableKeyExample {
    static final class RouteKey {
        int number;

        RouteKey(int number) { this.number = number; }

        @Override
        public int hashCode() { return number; }

        @Override
        public boolean equals(Object other) {
            return other instanceof RouteKey route && number == route.number;
        }
    }

    public static void main(String[] args) {
        var routes = new HashMap<RouteKey, String>(16);
        var key = new RouteKey(1);
        routes.put(key, "stored");
        key.number = 17;

        System.out.println(routes.get(key));                  // null
        System.out.println(routes.containsKey(key));          // false
        System.out.println(routes.size());                    // 1
        System.out.println(routes.values().iterator().next()); // stored
    }
}
```

Both 1 and 17 select bucket 1 at capacity 16. Lookup still misses the **same object** because it asks for spread hash 17 and the entry holds 1. Changing the key's field never removed the entry. It still counts toward `size()`, and iteration reads its value directly.

Use a stable key such as `Integer`, `String`, or `record RouteId(int number) {}`. Two such records with the same number compare equal and produce the same hash. Check the components of a record too. For instance, a `byte[]` uses identity equality, so two separately allocated arrays containing the same bytes are distinct keys even when wrapped in an otherwise unmodified record.

## 6. Count trips by route

Given the sequence of route numbers `[10, 2, 10, 10]`, how many trips used each route? Use each **route number as the key** and its **count so far as the value**. A new route starts at zero and each trip adds one.

```java
import java.util.HashMap;
import java.util.Map;

class TripCounts {
    static Map<Integer, Integer> countTrips(int[] routeNumbers) {
        Map<Integer, Integer> counts = new HashMap<>();
        for (int route : routeNumbers) {
            counts.put(route, counts.getOrDefault(route, 0) + 1);
        }
        return counts;
    }
}
```

After the first two trips, routes 10 and 2 each have count 1. The next two trips update only route 10, giving it count 3. For **t trips** and **d distinct routes**, the loop takes **expected O(t) time** with well-spread keys and **O(d) space** for the counts. Each trip needs one lookup and one update regardless of how many times its route has appeared.

The loop body can also be written as `counts.merge(route, 1, Integer::sum)`. The first occurrence stores 1. Later occurrences add 1 to the existing count. Choose the update method according to what you need to calculate.

| When you want to… | Method and behavior |
|---|---|
| Supply a starting value | `putIfAbsent(k, v)` stores `v` when the key is absent or maps to null. |
| Build a starting value only when needed | `computeIfAbsent(k, f)` calls `f` for an absent or null-valued key and stores a non-null result. |
| Calculate from the previous value | `compute(k, f)` passes the key and old value (possibly null). A null result leaves the key absent. |
| Combine a new value with the old one | `merge(k, v, f)` uses the supplied non-null `v` for an absent or null-valued key. Otherwise it combines both values. A null result removes the mapping. |

In `computeIfAbsent`, `compute`, and `merge`, let the function return the desired value and let the method update the map. The function should leave that map untouched, even when updating a different key. Suppose a `computeIfAbsent` function replaces the count for a route already in the map. OpenJDK can finish without throwing `ConcurrentModificationException` because replacing a value leaves `modCount` unchanged. The callback still violates the rule. Exception detection is best effort.

## 7. Iteration, order, and thread safety

- **Need both key and value?** Loop over `entrySet()` to read them together. It is a live view, as are `keySet()` and `values()`. For example, `routes.keySet().remove(10)` also removes route 10 from the map. For a separate set of mappings, `new HashMap<>(routes)` makes a shallow copy that shares the key and value objects.
- **Need a predictable order?** `HashMap` gives no iteration-order guarantee. Even if today's traversal looks sorted, later updates or a resize can change the order. Use a default `LinkedHashMap` to keep insertion order, or a `TreeMap` to visit keys in sorted order.
- **Removing entries during traversal?** After an iterator returns an entry, use that iterator's `remove()`. Removing one key directly from the map and adding another makes two structural changes, even when the final size is the same. Replacing an existing value leaves the structure intact. An iterator checks `modCount` and may throw `ConcurrentModificationException` after an unexpected structural change. This fail-fast check catches some bugs, even in one thread. A traversal that finishes without an exception can still be invalid.
- **Several threads updating counts?** `HashMap` is unsynchronized. Two threads can read the same count and lose an increment. A `ConcurrentHashMap` with `merge` makes each per-key update atomic and requires non-null keys and values. Another option is `Collections.synchronizedMap`; when traversing one of its views, hold the returned map's lock for the whole traversal.

## Check your understanding

1. Route 10 already maps to `"Lake"`. What does `put(10, "Pier")` return, what does `get(10)` return afterward, and how does the size change?

   <details>
   <summary>Answer</summary>

   `put` returns `"Lake"`. The next `get` returns `"Pier"`. Updating the same key leaves the size unchanged.

   </details>

2. Routes 2 and 10 share bucket 2. Why can a lookup still return the right destination, even if two keys happen to have the same full hash?

   <details>
   <summary>Answer</summary>

   The bucket narrows the candidates. Hashes 2 and 10 differ, so lookup can skip the wrong route immediately. When full hashes match, the map still checks object identity or key equality.

   </details>

3. A nonempty map has 100 entries and a million buckets. With well-spread hashes, which is cheaper to rule out, a key or a value?

   <details>
   <summary>Answer</summary>

   `containsKey` examines one bucket in expected O(1) time. `containsValue` must rule out the value across the table, taking O(capacity + size).

   </details>

4. Can a miss take linear time even if the crowded bucket is a balanced tree?

   <details>
   <summary>Answer</summary>

   Yes. With identical hashes and no comparison that distinguishes the keys, lookup can explore both subtrees and visit every entry in the bucket.

   </details>

5. A default map has 12 well-distributed entries in 16 buckets. Would updating an existing key with `put` trigger growth? What about adding a new key? Why can insertion still be amortized O(1)?

   <details>
   <summary>Answer</summary>

   Adding the 13th distinct key exceeds the threshold and doubles capacity. The update keeps size at 12. Many new keys fit after each doubling, so the cost of redistributing entries is spread over many insertions.

   </details>

6. A key's route number changes after insertion. Why might lookup miss it in the original bucket while iteration still finds it?

   <details>
   <summary>Answer</summary>

   OpenJDK checks the stored hash before testing key equality. A changed hash can make both `get` and `containsKey` miss. The entry still counts toward the size, and iteration walks straight to it without looking up the key.

   </details>

7. If one million trips use just three different routes, how many counts does the algorithm store, and how does its running time grow?

   <details>
   <summary>Answer</summary>

   It stores three counts, one per route, and processes every trip once. With well-spread keys its time is O(t) for t trips and its space is O(d) for d distinct routes.

   </details>

8. Two threads call `merge` on the same plain `HashMap`. What would make each increment atomic?

   <details>
   <summary>Answer</summary>

   Use `ConcurrentHashMap.merge` or protect the entire update with a shared lock. Calling `merge` on a plain `HashMap` supplies no synchronization.

   </details>

# Sources

- [Java SE 26 · HashMap](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashMap.html)
- [OpenJDK 26 · HashMap implementation at the release tag](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/HashMap.java)
- [OpenJDK 26 · ConcurrentHashMap implementation and bucket terminology](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java)
- [Java SE 26 · Map contract, views, and compound operations](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Map.html)
- [Java SE 26 · Object equality and hashing](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Object.html#hashCode())
- [Java SE 26 · Comparable and the natural ordering defined by compareTo](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Comparable.html)
- [Java SE 26 · Integer hash codes](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Integer.html#hashCode())
- [Java SE 26 · Record equality and hashing](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Record.html)
- [Java Language Specification 26 · Array members](https://docs.oracle.com/javase/specs/jls/se26/html/jls-10.html#jls-10.7)
- [Java Language Specification 26 · Shift operators](https://docs.oracle.com/javase/specs/jls/se26/html/jls-15.html#jls-15.19)
- [Java Language Specification 26 · Integer bitwise operators](https://docs.oracle.com/javase/specs/jls/se26/html/jls-15.html#jls-15.22.1)
- [Java SE 26 · LinkedHashMap encounter order](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/LinkedHashMap.html)
- [Java SE 26 · TreeMap key order](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/TreeMap.html)
- [Java SE 26 · Collections.synchronizedMap](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#synchronizedMap(java.util.Map))
- [Java SE 26 · ConcurrentHashMap](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)

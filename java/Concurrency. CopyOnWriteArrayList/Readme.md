# Concurrency. CopyOnWriteArrayList

<sub>[Back to Java](../Readme.md#content)</sub>

**`CopyOnWriteArrayList` was introduced in Java 5 as part of the JSR 166 concurrency utilities.**

`CopyOnWriteArrayList` is a thread-safe list for **read-mostly** workloads: reads and traversals are cheap because they use a stable backing array, while a mutation normally allocates, copies, changes, and publishes a replacement array.

The trade-off is deliberate:

- Readers avoid the mutation lock and never observe a partially changed backing array.
- Writers pay for serialization, allocation, and copying.
- Iterators keep the array version that existed when they were created, so they can be stale.

## Content

1. [What gets copied](#1-what-gets-copied)
2. [What an iterator sees](#2-what-an-iterator-sees)
3. [Time complexity of the main methods](#3-time-complexity-of-the-main-methods)
4. [What thread safety covers](#4-what-thread-safety-covers)
5. [When to choose this list](#5-when-to-choose-this-list)

## 1. What gets copied

The list keeps its elements in order and accepts duplicates and `null`. Internally, it holds a reference to an array. Each slot holds a reference to an element. In the diagram, a writer appends `D` to a list containing `A, B, C`. Follow the writer across the top and the readers below.

![concurrency-copy-on-write-array-replacement.svg](images/concurrency-copy-on-write-array-replacement.svg)

In OpenJDK 26, a writer takes an internal lock, copies the three references into a longer array, and puts `D` in the last slot. While still holding the lock, it **publishes** the finished array by writing its reference to the list’s `volatile` field. The HotSpot virtual machine may use compare-and-swap (CAS) to acquire that lock. A call to `get(0)` can read the current array without taking the writer’s lock. Even during the copy, it sees a complete version.

The lock and the `volatile` field solve different problems. The lock makes the second writer wait so it can copy the first writer’s result. The `volatile` field makes the finished array visible to readers. Both arrays still point to the same objects for `A`, `B`, and `C`.

## 2. What an iterator sees

An **iterator** visits the elements in order. Calling `iterator()` captures the current array reference. This is the **snapshot**. Its membership and order are fixed from that call, even if the first `next()` happens much later. In both panels below, a writer adds `D` after the iterator is created. Compare what each iterator can see.

![iteration-snapshot-vs-weakly-consistent.svg](images/iteration-snapshot-vs-weakly-consistent.svg)

The informal label “fail-safe” hides the difference between a **snapshot iterator**, which sees exactly `A, B, C`, and a **weakly consistent iterator** such as the one from `ConcurrentLinkedQueue`, which may also see `D`.

Here the listener names stand in for callbacks. Predict the two names printed by the iterator before reading the output.

```java
import java.util.Iterator;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

public class ListenerDemo {
    public static void main(String[] args) {
        var listeners = new CopyOnWriteArrayList<>(List.of("email", "audit"));
        Iterator<String> delivery = listeners.iterator();

        listeners.remove("email");
        listeners.add("metrics");

        while (delivery.hasNext()) {
            System.out.println(delivery.next());
        }
        System.out.println(listeners);
    }
}
```

```text
email
audit
[audit, metrics]
```

The iterator still holds the array that contains `email`. Printing the list reads its newer contents. An enhanced `for` loop captures an iterator in the same way when the loop begins. Calling `listeners.stream()` also captures the current array through `spliterator()`, so a later `toList()` on that stream uses the original snapshot.

Changes to the list during traversal do not cause its snapshot iterator to throw `ConcurrentModificationException`. The iterator is read-only. Calling `Iterator.remove()`, or calling `add`, `set`, or `remove` on a `ListIterator`, throws `UnsupportedOperationException`. To change future deliveries, call a method on the list itself.

## 3. Time complexity of the main methods

Let **n** be the current list size and **m** the number of incoming elements. **O(1)** means the work stays constant as the list grows. **O(n)** means it grows at most in proportion to the list size. These are worst-case costs for a single call in OpenJDK 26. Assume each comparison or callback takes constant time and reading a batch takes at most O(m). Waiting for another writer can add to the elapsed time.

| Read or traverse | Time | Where the work goes |
|---|---|---|
| `get(i)`, `size()`, `isEmpty()` | O(1) | Read one array slot or the array length. |
| `contains(x)`, `indexOf(x)`, `lastIndexOf(x)` | O(n) | A missing value requires checking every slot. |
| `iterator()`, `listIterator()` | O(1) | Save one array reference and a position. |
| `hasNext()`, `next()` | O(1) per call | Check the position or read one slot and advance. |
| Full traversal, `forEach(action)` | O(n) | Visit each element in the snapshot once. |
| `toArray()` | O(n) | Copy the references into an array the caller can change. |

| Change the list | Time | Where the work goes |
|---|---|---|
| `add(x)`, `add(i, x)` | O(n) | Copy the existing entries into a longer array, even for an append. |
| `set(i, x)` | O(n) | A different reference requires a full copy. Passing the identical reference takes O(1). |
| `remove(int index)` | O(n) | Copy the surviving entries, even when removing the last one. |
| `remove(Object value)` | O(n) | Search for the first match. Copy the survivors only if found. |
| `addIfAbsent(x)` | O(n) | Search by equality. Copy only if the value is added. |
| `addAll(batch)`, `addAll(i, batch)` | O(n + m) | Combine the old entries and the batch in one published array. |
| `addAllAbsent(batch)` | O(mn + m²) | Each candidate can scan the list and all earlier accepted candidates. |
| `removeIf(test)` | O(n) | Test each entry and publish one array if anything was removed. |
| `clear()` | O(1) | Switch to an empty array. An existing iterator can still hold the old one. |

**Why batching matters.** Starting from empty, four separate appends copy 0, 1, 2, then 3 existing references. For **n** appends, that sum grows as **O(n²)**. If all the elements are ready, constructing the list from that collection or calling `addAll` once on an empty list takes O(n) time in the worst case. An ordinary `ArrayList` can reuse spare capacity and append in O(1) amortized time. A copy-on-write append needs a fresh array each time.

**Memory cost.** An append allocates O(n) extra space for the new array. A long-lived iterator can keep an older array and its elements reachable, even after the current list has been cleared.

## 4. What thread safety covers

- **Registering once.** If two threads each call `contains("audit")` and then `add("audit")` when absent, both can finish the check before either appends. Use `addIfAbsent("audit")` to make the check and insertion one atomic operation. If two threads race to register an absent listener this way, only one call returns `true`, provided nobody removes it in between.
- **Enforcing a limit.** A registry with nine listeners has one slot left. Two threads can both see `size() < 10` and each add a different listener, bringing the total to eleven. When a rule spans several calls, hold a shared lock across the whole check and update, or redesign the update as one atomic operation. To enforce the ten-listener limit with a lock, every registration path must check the limit and add the listener under that same lock.
- **Reading across calls.** A thread can see `size() == 1` just before another thread calls `clear()`. Its next `get(0)` can then throw `IndexOutOfBoundsException`. Use an iterator or an enhanced `for` loop when a whole traversal must use one version.
- **Sharing elements.** If a thread sets up a listener and adds it to the list, another thread that retrieves that listener sees the setup writes. Java calls this a *happens-before* guarantee. Later changes to the listener’s own fields need their own thread-safety policy. For example, two callbacks incrementing the same plain `int` counter can still lose an update.

### Taking a stable slice

`list.subList(from, to)` returns a view backed by the parent list. If the parent changes outside that view, the API leaves the view’s behavior undefined. For example, take a view and then append to the parent. In OpenJDK 26, calling `view.size()` now throws `ConcurrentModificationException` because the view detects that the parent uses a different array. A snapshot iterator created on the parent before the append can still read its original array.

For a slice independent of future parent changes, **copy first, then select the range** with `new ArrayList<>(list).subList(from, to)`. Choose bounds valid for the copy. Reversing the order leaves a race. The constructor in `new ArrayList<>(list.subList(from, to))` calls the view’s `toArray()`, which can throw the same exception if the parent changes between creating the view and copying it.

## 5. When to choose this list

A listener registry is a good fit when events are frequent, registrations are rare, and a listener removed during a delivery may still receive that event. If the requirement is “no callback after unregister returns,” the registry needs to coordinate removal with deliveries already in progress.

When the publishing thread calls each listener in a loop, a slow callback delays that thread and every listener still waiting for the event.

| If the application needs… | Consider… |
|---|---|
| Frequent traversal of a small registry with occasional changes | `CopyOnWriteArrayList`. Delivery can use one stable version while registrations proceed. |
| Data that never changes after construction | An immutable list, such as `List.of("email", "audit")` for fixed listener names. |
| A whole configuration replaced occasionally | Build the new configuration privately, then assign `List.copyOf(newRules)` to a `volatile` list field. A reader loads the field once and uses that version throughout the request. |
| Frequent edits to an indexed list, with exclusive access during traversal | `Collections.synchronizedList(new ArrayList<>())`. All callers use the wrapper and synchronize on it for the entire iteration. |
| Workers that take jobs in arrival order | `ConcurrentLinkedQueue`. Workers remove jobs from the head, and producers add at the tail. |
| Frequent lookups and updates by a unique key | `ConcurrentHashMap`. Look up the key directly and use its atomic per-key methods. |

Publishing a list of immutable rules in one assignment makes a change to several rules visible as one unit. If competing writers derive a new version from the current one, they still need to coordinate the read, edit, and publish sequence so that one writer cannot overwrite another’s changes.

**Interview takeaway.** When traversals are frequent and writes are rare, the O(n) cost of each append can be worthwhile because readers can create an iterator in O(1) and finish on the same version as the list changes.

## Check your understanding

1. Two writers start with `[A, B]`. One appends `C` and the other appends `D`. What prevents one append from overwriting the other?

   <details>
   <summary>Answer</summary>

   The writer lock lets one writer finish and publish its array before the second copies it. Both elements survive. Their order depends on which writer gets the lock first.

   </details>

2. An iterator is created for `[A, B]`. The list is cleared before the first `next()`. What does the iterator return, and what does a new iterator see?

   <details>
   <summary>Answer</summary>

   The original iterator returns A and then B from the array it captured. A new iterator sees an empty list if there have been no further writes.

   </details>

3. For a list with 10,000 entries, which does more work up front, creating an iterator or appending one item? What changes if you visit every entry?

   <details>
   <summary>Answer</summary>

   Appending copies 10,000 references, so it takes O(n) time. Creating the iterator takes O(1). Visiting all 10,000 entries takes O(n) time without another array copy.

   </details>

4. Two threads both want to register the same listener exactly once. Which method should they call, and why can separate `contains` and `add` calls fail?

   <details>
   <summary>Answer</summary>

   Use `addIfAbsent`. Separate calls leave time for both threads to observe an absent listener and then both add it.

   </details>

5. An iterator holds a listener whose counter starts at zero. Does the snapshot guarantee the counter will still be zero when the iterator reaches it?

   <details>
   <summary>Answer</summary>

   No. The snapshot keeps a reference to the same listener object. Another thread can change its counter. Concurrent reads and writes to that counter need their own coordination.

   </details>

6. A service delivers thousands of events per second and changes its twelve listeners once an hour. What requirement would you clarify before choosing the list?

   <details>
   <summary>Answer</summary>

   Ask whether a listener removed during an event may still receive it. If so, a snapshot fits and copying twelve references on a rare change is cheap. If removal must stop an in-progress delivery, the snapshot alone cannot provide that guarantee.

   </details>

# Sources

- [Java SE 26 API — CopyOnWriteArrayList](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html)
- [OpenJDK 26 source — CopyOnWriteArrayList implementation](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/concurrent/CopyOnWriteArrayList.java)
- [OpenJDK 26 source — How HotSpot acquires a monitor](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/hotspot/share/runtime/objectMonitor.cpp)
- [OpenJDK 26 source — ArrayList collection constructor](https://github.com/openjdk/jdk/blob/jdk-26-ga/src/java.base/share/classes/java/util/ArrayList.java)
- [Java SE 26 API — How Collection.stream obtains its source](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collection.html#stream())
- [Java SE 26 API — Unmodifiable lists from List.of and List.copyOf](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/List.html#unmodifiable)
- [Java Language Specification §17.4.5 — Locks, volatile fields, and visibility](https://docs.oracle.com/javase/specs/jls/se26/html/jls-17.html#jls-17.4.5)
- [Java Community Process — JSR 166, Concurrency Utilities](https://jcp.org/en/jsr/detail?id=166)
- [Java SE 26 API — Memory consistency of concurrent collections](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/package-summary.html#MemoryVisibility)
- [Java Language Specification §14.14.2 — How the enhanced for loop uses an iterator](https://docs.oracle.com/javase/specs/jls/se26/html/jls-14.html#jls-14.14.2)
- [Java SE 26 API — ArrayList operation costs](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ArrayList.html)
- [Java SE 26 API — Traversing a synchronized list](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/Collections.html#synchronizedList(java.util.List))
- [Java SE 26 API — ConcurrentLinkedQueue traversal and ordering](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ConcurrentLinkedQueue.html)
- [Java SE 26 API — ConcurrentHashMap](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)

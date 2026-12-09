# Java

<sub>[Back to Anki Flashcards](../README.md)</sub>

Java study materials covering language features, collections, concurrency, the JVM, garbage collection, persistence, and application development.

The 70 topics stored here include **35 simple Anki cards** and **35 articles** for longer explanations. The Format column identifies each one.

Every topic lives in its own folder as `Readme.md`, with its teaching diagrams in a sibling `images/` directory. Diagrams used by several topics are copied into each topic's own `images/` directory.

## Content

### Core Java

| Topic | Format |
| --- | --- |
| [Autoboxing and Unboxing](./Autoboxing%20and%20Unboxing/Readme.md) | Simple card |
| [Compare vs compareTo](./Compare%20vs%20compareTo/Readme.md) | Simple card |
| [Monads in Java](./Monads%20in%20Java/Readme.md) | Simple card |
| [StringBuffer vs StringJoiner vs StringBuilder](./StringBuffer%20vs%20StringJoiner%20vs%20StringBuilder/Readme.md) | Article |
| [Thread-safe time classes](./Thread-safe%20time%20classes/Readme.md) | Simple card |

### Syntax

| Topic | Format |
| --- | --- |
| [Syntax. Compact source files and instance main methods](./Syntax.%20Compact%20source%20files%20and%20instance%20main%20methods/Readme.md) | Simple card |
| [Syntax. Double brace initialization](./Syntax.%20Double%20brace%20initialization/Readme.md) | Simple card |
| [Syntax. Flexible constructor bodies](./Syntax.%20Flexible%20constructor%20bodies/Readme.md) | Simple card |
| [Syntax. Markdown documentation comments](./Syntax.%20Markdown%20documentation%20comments/Readme.md) | Simple card |
| [Syntax. Module import declarations](./Syntax.%20Module%20import%20declarations/Readme.md) | Simple card |
| [Syntax. Pattern matching](./Syntax.%20Pattern%20matching/Readme.md) | Simple card |
| [Syntax. Primitive types in patterns](./Syntax.%20Primitive%20types%20in%20patterns/Readme.md) | Simple card |
| [Syntax. Record classes](./Syntax.%20Record%20classes/Readme.md) | Simple card |
| [Syntax. Sealed classes](./Syntax.%20Sealed%20classes/Readme.md) | Simple card |
| [Syntax. Switch expression](./Syntax.%20Switch%20expression/Readme.md) | Simple card |
| [Syntax. Ternary operator](./Syntax.%20Ternary%20operator/Readme.md) | Simple card |
| [Syntax. Text block](./Syntax.%20Text%20block/Readme.md) | Simple card |
| [Syntax. Unnamed variables and patterns](./Syntax.%20Unnamed%20variables%20and%20patterns/Readme.md) | Simple card |
| [Syntax. Var type](./Syntax.%20Var%20type/Readme.md) | Simple card |

### Modifiers

| Topic | Format |
| --- | --- |
| [Modifiers. Interface default access](./Modifiers.%20Interface%20default%20access/Readme.md) | Simple card |
| [Modifiers. Transient](./Modifiers.%20Transient/Readme.md) | Simple card |
| [Modifiers. Type of modifiers](./Modifiers.%20Type%20of%20modifiers/Readme.md) | Simple card |

### Collections

| Topic | Format |
| --- | --- |
| [Collections. ArrayDeque](./Collections.%20ArrayDeque/Readme.md) | Simple card |
| [Collections. ArrayList](./Collections.%20ArrayList/Readme.md) | Article |
| [Collections. Fail-fast vs fail-safe](./Collections.%20Fail-fast%20vs%20fail-safe/Readme.md) | Article |
| [Collections. HashMap](./Collections.%20HashMap/Readme.md) | Article |
| [Collections. HashMap vs LinkedHashMap vs TreeMap](./Collections.%20HashMap%20vs%20LinkedHashMap%20vs%20TreeMap/Readme.md) | Simple card |
| [Collections. SequencedCollection](./Collections.%20SequencedCollection/Readme.md) | Simple card |
| [Collections. SequencedMap](./Collections.%20SequencedMap/Readme.md) | Simple card |
| [Collections. SequencedSet](./Collections.%20SequencedSet/Readme.md) | Simple card |
| [Collections. TreeMap](./Collections.%20TreeMap/Readme.md) | Article |

### Concurrency and the Java Memory Model

| Topic | Format |
| --- | --- |
| [Concurrency. ArrayBlockingQueue vs LinkedBlockingQueue](./Concurrency.%20ArrayBlockingQueue%20vs%20LinkedBlockingQueue/Readme.md) | Article |
| [Concurrency. Atomicity](./Concurrency.%20Atomicity/Readme.md) | Simple card |
| [Concurrency. CAS](./Concurrency.%20CAS/Readme.md) | Article |
| [Concurrency. Check-Then-Act](./Concurrency.%20Check-Then-Act/Readme.md) | Simple card |
| [Concurrency. ConcurrentHashMap](./Concurrency.%20ConcurrentHashMap/Readme.md) | Article |
| [Concurrency. ConcurrentLinkedDeque](./Concurrency.%20ConcurrentLinkedDeque/Readme.md) | Simple card |
| [Concurrency. ConcurrentLinkedQueue](./Concurrency.%20ConcurrentLinkedQueue/Readme.md) | Article |
| [Concurrency. ConcurrentSkipListMap](./Concurrency.%20ConcurrentSkipListMap/Readme.md) | Article |
| [Concurrency. CopyOnWriteArrayList](./Concurrency.%20CopyOnWriteArrayList/Readme.md) | Article |
| [Concurrency. Daemon thread](./Concurrency.%20Daemon%20thread/Readme.md) | Simple card |
| [Concurrency. Deadlock vs Livelock vs Starvation](./Concurrency.%20Deadlock%20vs%20Livelock%20vs%20Starvation/Readme.md) | Article |
| [Concurrency. Double checked locking](./Concurrency.%20Double%20checked%20locking/Readme.md) | Article |
| [Concurrency. Happens-before](./Concurrency.%20Happens-before/Readme.md) | Article |
| [Concurrency. Lock vs Monitor](./Concurrency.%20Lock%20vs%20Monitor/Readme.md) | Article |
| [Concurrency. LongAdder](./Concurrency.%20LongAdder/Readme.md) | Article |
| [Concurrency. Ordering](./Concurrency.%20Ordering/Readme.md) | Simple card |
| [Concurrency. Parallel Streams 1. Splitting the work](./Concurrency.%20Parallel%20Streams%201.%20Splitting%20the%20work/Readme.md) | Article |
| [Concurrency. Parallel Streams 2. Threads and correct results](./Concurrency.%20Parallel%20Streams%202.%20Threads%20and%20correct%20results/Readme.md) | Article |
| [Concurrency. Parallel Streams 3. Order and speed](./Concurrency.%20Parallel%20Streams%203.%20Order%20and%20speed/Readme.md) | Article |
| [Concurrency. Progress Guarantees](./Concurrency.%20Progress%20Guarantees/Readme.md) | Article |
| [Concurrency. ReentrantLock](./Concurrency.%20ReentrantLock/Readme.md) | Article |
| [Concurrency. ThreadLocal](./Concurrency.%20ThreadLocal/Readme.md) | Article |
| [Concurrency. VarHandle](./Concurrency.%20VarHandle/Readme.md) | Article |
| [Concurrency. Virtual Threads](./Concurrency.%20Virtual%20Threads/Readme.md) | Article |
| [Concurrency. Visibility](./Concurrency.%20Visibility/Readme.md) | Simple card |
| [Concurrency. Volatile](./Concurrency.%20Volatile/Readme.md) | Article |
| [Concurrency. wait(), notify() and notifyAll()](./Concurrency.%20wait%20notify%20notifyAll/Readme.md) | Article |
| [Concurrency. Word tearing](./Concurrency.%20Word%20tearing/Readme.md) | Simple card |
| [Java Memory Model](./Java%20Memory%20Model/Readme.md) | Article |

### JVM, compilation, and garbage collection

| Topic | Format |
| --- | --- |
| [AOT vs JIT](./AOT%20vs%20JIT/Readme.md) | Article |
| [GC. G1](./GC.%20G1/Readme.md) | Article |
| [GC. Snapshot-At-The-Beginning](./GC.%20Snapshot-At-The-Beginning/Readme.md) | Article |
| [GC. ZGC](./GC.%20ZGC/Readme.md) | Article |
| [JVM. Memory Organization](./JVM.%20Memory%20Organization/Readme.md) | Article |
| [WORA](./WORA/Readme.md) | Simple card |

### Persistence, transactions, and locking

| Topic | Format |
| --- | --- |
| [JPA. Inheritance mapping](./JPA.%20Inheritance%20mapping/Readme.md) | Article |
| [JPA. Locking](./JPA.%20Locking/Readme.md) | Article |
| [JPA. Primary key generation](./JPA.%20Primary%20key%20generation/Readme.md) | Article |
| [Optimistic vs Pessimistic Locking](./Optimistic%20vs%20Pessimistic%20Locking/Readme.md) | Article |
| [Transactions. Atomikos](./Transactions.%20Atomikos/Readme.md) | Simple card |

### Spring

| Topic | Format |
| --- | --- |
| [Spring. Scopes](./Spring.%20Scopes/Readme.md) | Article |

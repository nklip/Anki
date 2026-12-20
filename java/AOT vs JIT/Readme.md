# AOT vs. JIT in Modern Java

<sub>[Back to Java](../Readme.md#content)</sub>

**Ahead-of-time (AOT) compilation** generates machine code **before the program starts**. **Just-in-time (JIT) compilation** generates it **while the program runs**. Machine code, also called *native code*, consists of instructions a processor can execute directly.

Compiling early can reduce startup work. Compiling during execution gives the compiler evidence about real inputs. In Java, **AOT preparation** can also mean saving classes and execution data ahead of time so that a JIT compiler can get to work sooner.

Follow one shipping calculation from a Java source file into a running program. Then compare what you build, what you launch and what can still change at runtime.

1. [Why compile Java code twice?](#1-why-compile-java-code-twice)
2. [Where do C1 and C2 come from?](#2-where-do-c1-and-c2-come-from)
3. [How can you see which compiler ran?](#3-how-can-you-see-which-compiler-ran)
4. [How does warmup differ from startup?](#4-how-does-warmup-differ-from-startup)
5. [What does GraalVM Native Image build?](#5-what-does-graalvm-native-image-build)
6. [What can HotSpot reuse across runs?](#6-what-can-hotspot-reuse-across-runs)
7. [Which execution model fits the workload?](#7-which-execution-model-fits-the-workload)

## 1. Why compile Java code twice?

A shop offers free shipping on orders of 50 dollars or more. Otherwise it charges 5 dollars. The method `fee` in `Shipping.java` takes an order total in whole dollars. For example, `fee(30)` returns `5` and `fee(60)` returns `0`.

When you run `javac Shipping.java`, the Java compiler produces `Shipping.class`. It contains **bytecode**, instructions for the **Java Virtual Machine (JVM)**. The same class file can run on compatible JVMs on different processors.

A second compiler can translate bytecode into instructions for a particular processor. The two paths below start at the same class file. Look at **where the machine code ends up**.

- **HotSpot**, the JVM used by OpenJDK, can observe which methods run frequently and compile this *hot* code into memory during the run.
- **GraalVM Native Image** can find the code the application might use and compile it into an executable file before launch.

![From Java source to HotSpot’s code cache or a native executable — aot_vs_jit.svg](images/aot_vs_jit.svg)

## 2. Where do C1 and C2 come from?

**C1 and C2 are two JIT compilers built into the standard HotSpot JVM.** They work on the bytecode that `javac` produced earlier. The OpenJDK source uses the build flags `COMPILER1` and `COMPILER2` to include the respective implementations.

Historically, HotSpot offered separate *client* and *server* virtual machines. Choosing one at launch also selected its compiler.

- **C1, the client compiler**, was designed for programs that needed to start responding quickly. It spends less time compiling a method so the program can start using machine code sooner.
- **C2, the server compiler**, was designed for long-running programs. It can spend more time optimizing a hot method because thousands of later calls may benefit.

### Does Java 25 still use both?

**Yes. A single Java 25 HotSpot Server VM can use both C1 and C2.** With **tiered compilation** enabled by default, HotSpot chooses how to execute each method and can change that choice while the program runs. Even when `java -version` reports `Server VM`, you can see C1 and C2 in the same compilation log.

HotSpot starts many methods in the **interpreter**, which carries out bytecode instructions directly. That explains how the first call to `fee(30)` can return `5` before either JIT compiler has compiled it. HotSpot builds a **profile** from observations such as call counts, how often each branch runs and which object types appear at a call.

The compiler name identifies **which compiler generated the machine code**. The level describes **how the method runs and what profiling it does**. The table shows HotSpot’s usual C1/C2 configuration. Other JVM implementations can use different strategies.

| Level | Interpreter or compiler | Execution and profiling |
| --- | --- | --- |
| 0 | Interpreter | Executes bytecode and can collect profile data. |
| 1 | C1 | Runs compiled code without profiling. Useful for simple methods. |
| 2 | C1 | Counts calls and jumps back through loops. |
| 3 | C1 | Also records details such as branch frequencies and types. |
| 4 | C2 | Runs highly optimized code generated using the available profile. |

Follow the blue arrows for one possible path, **0 → 3 → 4**. At level 3, C1 produces machine code that gathers data as it runs. At level 4, C2 compiles the method’s bytecode again using that data. HotSpot stores compiled versions in an area of memory called the **code cache**. A method can skip levels or remain interpreted. Call counts, loop activity and compiler workload all affect the decision.

![HotSpot tiered compilation and deoptimization — aot_vs_jit_jit_flow.svg](images/aot_vs_jit_jit_flow.svg)

### What can make HotSpot change its mind?

Suppose the shop adds several shipping carriers. At a call such as `carrier.quote(order)`, HotSpot has seen only one carrier type so far. C2 might **inline** that implementation, putting its calculation directly into the calling method. A **guard** checks that the next carrier has the expected type.

The amber arrows show a possible response when a different carrier arrives. HotSpot can reconstruct the active call’s state and continue in the interpreter. This is **deoptimization**. It preserves the correct result, and the JIT can later compile a version that accounts for both types. An ordinary change from `fee(30)` to `fee(60)` can simply take a different branch if the compiled code already handles both cases.

## 3. How can you see which compiler ran?

Save this program as `Shipping.java`. It calls `fee` for 100,000 small orders, then checks one order that qualifies for free shipping.

```java
public class Shipping {
    static int fee(int orderTotal) {
        if (orderTotal >= 50) {
            return 0;
        }
        return 5;
    }

    public static void main(String[] args) {
        int fees = 0;
        for (int i = 0; i < 100_000; i++) {
            fees += fee(30);
        }
        System.out.println(fees);
        System.out.println(fee(60));
    }
}
```

Using version 25 of the Java Development Kit (JDK), run these commands in the directory containing the file.

```bash
javac Shipping.java
java Shipping
javap -c Shipping
java -XX:+UnlockDiagnosticVMOptions -XX:+CIPrintCompilerName -XX:+PrintCompilation Shipping
```

The ordinary run prints `500000` and then `0`. The last two commands let you inspect different stages.

- **`javap -c`** shows the bytecode stored in the class file. The numbers on the left are byte offsets within the method. At offset `3`, `if_icmplt 8` jumps to offset `8` if the total is below 50. Otherwise execution continues at offset `6`.
- **`-XX:+PrintCompilation`** logs JIT activity. The diagnostic option `-XX:+CIPrintCompilerName` adds the compiler name. The unlock option must come first.

Follow both branches at the top of the diagram, then compare the **Compiler** and **Level** columns in the log below them.

![Bytecode branch targets and two HotSpot compilation events — hotspot-compilation-trace.svg](images/hotspot-compilation-trace.svg)

Both log entries refer to the same `Shipping::fee` method. The **10 bytes** describe its bytecode length. C1 and C2 can generate different amounts of machine code from those same bytes. The time column records when each entry appeared, so subtracting the timestamps would not tell you how long C2 spent compiling.

The loop gives HotSpot opportunities to compile. Your run can have different timestamps, task IDs or compilation levels. This example demonstrates compilation decisions. Timing it would mix startup, compilation and the calculation itself.

## 4. How does warmup differ from startup?

For the shop’s server, **startup** lasts from launch until it can accept an order. **Warmup** is the time it takes to reach its usual performance under a particular workload. The two can overlap. Loading and linking classes prepares them for use. Profiling and compilation can continue long after the first order arrives.

Read the curve as **throughput**, the number of requests the server completes per second under steady demand. The band underneath follows just one method. Align the dashed lines with the moments when HotSpot installs its C1 and C2 versions.

![Server throughput alongside the code executing one method — aot_vs_jit_traditional_jit_warmup.svg](images/aot_vs_jit_traditional_jit_warmup.svg)

HotSpot usually compiles in the background, so requests can keep running on an earlier version until a new one is ready. Different methods become hot at different times. A service can reach steady throughput and still trigger more compilation when the traffic changes.

## 5. What does GraalVM Native Image build?

**GraalVM Native Image** compiles Java bytecode ahead of time into a **native executable**. It targets one operating system and processor architecture, such as Linux on x86-64. You launch that file directly. The application can start with machine code ready and run without HotSpot’s JIT.

The builder’s **static analysis** starts at entry points such as `main` and follows references to discover which classes, methods and fields the program could use. These elements are **reachable**. The builder compiles the reachable code and links in runtime services such as thread support and a garbage collector that reclaims unused memory.

Follow the top row from bytecode to executable. The two arrows from below show how you can tell the builder **what to include** and **what to optimize**.

![Native Image reachability analysis, compilation and profile-guided rebuild — aot_vs_jit_graalvm_native_image.svg](images/aot_vs_jit_graalvm_native_image.svg)

### What if the builder cannot see a call?

Native Image uses a **closed-world assumption**. The build must account for all Java code the executable may need. It can see that `main` calls `fee`. But suppose the shop reads a carrier’s class name from a configuration file and looks it up at runtime using **reflection**. The builder may have no way to infer every possible name.

**Reachability metadata** can register those classes and the constructors or methods used reflectively. Resources, dynamic proxies, serialization and calls through the Java Native Interface (JNI) can also need metadata. Missing registrations can cause failures when the application first exercises that path.

### Can an AOT compiler use real execution data?

With **profile-guided optimization (PGO)**, an instrumented executable contains counters that record how the program behaves. Run it with representative inputs, save the profile and feed it into a new build. In supported GraalVM editions, `--pgo-instrument` creates the instrumented build and `--pgo=shop.iprof` supplies a saved profile to the optimizing build.

The profile can help the compiler decide which calls to inline. A training workload made up entirely of small orders may favor the wrong path for a wholesale customer. The native executable can still calculate every fee correctly. To change the compiler’s decisions using a different profile, rebuild it.

## 6. What can HotSpot reuse across runs?

OpenJDK’s **Project Leyden** moves repeatable work ahead of time while retaining HotSpot’s adaptive JIT. An **AOT cache** is a file that a later JVM reads alongside the application. For example, a Java 25 cache can contain classes already loaded and linked, cached objects and method profiles from a training run.

The diagram shows two files entering the production JVM. The Java archive (`shop.jar`) contains the application. The AOT cache (`shop.aot`) carries prepared data between runs. The **code cache** is memory inside the live JVM where HotSpot stores generated machine code.

![Training, assembly and a later HotSpot run using both files — aot_vs_jit_hybrid.svg](images/aot_vs_jit_hybrid.svg)

### Why can a saved profile shorten warmup?

Without a saved profile, HotSpot often needs to observe calls before it can optimize a method effectively. With a useful profile available at launch, the JIT can start that work sooner. In the two timelines, the blue compilation block moves earlier and the green block shows when optimized code becomes available.

![Earlier optimized compilation with a cached method profile — aot_vs_jit_profile_guided_jvm_startup.svg](images/aot_vs_jit_profile_guided_jvm_startup.svg)

Both runs can collect fresh observations. If today’s orders favor a different branch, HotSpot can adjust future compilations. **Native Image PGO gives a profile to a build. Leyden gives a profile to a running JVM.**

### What did each JDK release add?

| Release | HotSpot capability | Why it matters |
| --- | --- | --- |
| JDK 24 · JEP 483 | Cache eligible classes in loaded and linked form. | Skip repeated class preparation at startup. |
| JDK 25 · JEP 514 | Request training and cache assembly with one launcher option. | The launcher starts the assembly JVM automatically. |
| JDK 25 · JEP 515 | Save method profiles from training. | Start optimizing hot code earlier. |
| JDK 26 · JEP 516 | Support cached Java objects with every HotSpot garbage collector, including ZGC. | A collector-independent representation lets different collectors load cached objects. |

<details>
<summary>Try the cache with the shipping program on JDK 25</summary>

From the directory containing `Shipping.class`, package the application, run it for training and launch it again with the cache.

```bash
jar --create --file shop.jar --main-class Shipping Shipping.class
java -XX:AOTCacheOutput=shop.aot -jar shop.jar
java -XX:AOTCache=shop.aot -jar shop.jar
```

The training run executes the application and records a configuration. A second JVM uses that configuration to assemble `shop.aot`. The final command still needs `shop.jar`. Recreate the cache when the application, JDK build, operating system or processor architecture changes.

This program demonstrates the file dependencies. For a production service, exercise its real startup paths and a representative mix of requests during training.

</details>

## 7. Which execution model fits the workload?

Start with the files you deploy. The first and third rows launch a JVM with the application archive. The middle row launches machine code built for the target platform.

![Build inputs, deployment files and runtime processes for three Java models — aot_vs_jit_modern_java_execution_paths.svg](images/aot_vs_jit_modern_java_execution_paths.svg)

| Decision | Standard HotSpot | GraalVM Native Image | HotSpot with a Java 25 AOT cache |
| --- | --- | --- | --- |
| When is application machine code produced? | During the run for selected methods. | During the native build. | During the run, potentially earlier using saved profiles. |
| Which observations guide optimization? | Current execution. | Optional profiles from an earlier instrumented build. | Training data and current execution. |
| What extra cost matters? | Profiling, JIT work and warmup. | Native builds per target, plus metadata for some dynamic behavior. | Training, cache storage and rebuilding after relevant changes. |

For a command that prints one quote and exits, measure **launch to first result**. Native Image can be attractive when startup dominates and memory is tight. For a checkout service that runs all day, also measure **sustained throughput** and **response times after warmup**. A service that frequently adds instances may benefit from cached startup work while retaining the JIT.

Compare the same application and inputs under realistic conditions. A faster first response alone cannot predict the rate a service will sustain.

## Check your understanding

1. `javac` already produced `Shipping.class`. Why might a second compiler still be useful?

   <details>
   <summary>Answer</summary>

   The class file contains JVM bytecode. Another compiler can translate that bytecode into native instructions for a specific processor, either before launch or while the application runs.

   </details>

2. Java 25 reports “Server VM” at startup. Can the same process use the client compiler?

   <details>
   <summary>Answer</summary>

   Yes. C1 and C2 are separate compilers inside standard HotSpot. Tiered compilation lets C1 produce machine code quickly and C2 optimize selected methods later.

   </details>

3. The log shows `C1` at level `3` and `C2` at level `4` for `Shipping::fee`. Why do both entries say `10 bytes`?

   <details>
   <summary>Answer</summary>

   Both compilers used the same ten bytes of bytecode. The entries describe two compilation tasks. The size of the generated machine code can differ.

   </details>

4. The server accepts requests but takes a minute to reach its usual throughput. What is still happening?

   <details>
   <summary>Answer</summary>

   Warmup can continue after startup. HotSpot may still be gathering profiles and installing optimized versions of hot methods.

   </details>

5. Native Image cannot discover a carrier class selected by name. Would a profile of typical orders solve the problem?

   <details>
   <summary>Answer</summary>

   Reachability metadata tells the builder which classes and members to include for reflective access. A PGO profile guides optimization of the included code.

   </details>

6. If `shop.aot` already contains method profiles, why does HotSpot still need a JIT?

   <details>
   <summary>Answer</summary>

   The profiles describe earlier execution. The JIT can use them to generate machine code sooner, then adapt to traffic in the current run.

   </details>

7. One build returns the first quote faster. What else would you check before choosing it for a long-running service?

   <details>
   <summary>Answer</summary>

   Compare throughput, response times after warmup and memory use under the same workload. Include build and training costs in the deployment decision.

   </details>

# Sources

- [Java Virtual Machine Specification §1.2 — Bytecode and the JVM](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-1.html#jvms-1.2)
- [Java Virtual Machine Specification §6.5 — Bytecode instructions and branch conditions](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-6.html#jvms-6.5)
- [Oracle — Compiling source files with `javac`](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html)
- [Oracle — Inspecting class files with `javap`](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javap.html)
- [Oracle — The origins of HotSpot’s client and server compilers](https://docs.oracle.com/javacomponents/jrockit-hotspot/migration-guide/comp-opt.htm)
- [Oracle — JIT compilation and method inlining](https://www.oracle.com/technical-resources/articles/java/architect-evans-pt1.html)
- [Oracle JDK 25 — Tiered compilation and the code cache](https://docs.oracle.com/en/java/javase/25/vm/java-hotspot-virtual-machine-performance-enhancements.html)
- [OpenJDK 25 — C1 and C2 implementations in HotSpot](https://github.com/openjdk/jdk25u/blob/master/src/hotspot/share/compiler/compilationPolicy.cpp#L45-L50)
- [OpenJDK 25 — Compilation levels, counters and transitions](https://github.com/openjdk/jdk25u/blob/master/src/hotspot/share/compiler/compilationPolicy.hpp#L112-L163)
- [OpenJDK 25 — Compiler names and fields in the compilation log](https://github.com/openjdk/jdk25u/blob/master/src/hotspot/share/compiler/compileTask.cpp#L204-L262)
- [Majo et al. — Integrating Profile Caching into the HotSpot Multi-Tier Compilation System, p. 3](https://cr.openjdk.org/~thartmann/papers/2017-ManLang-Profile_Caching.pdf#page=3)
- [GraalVM — Building and running a native executable](https://www.graalvm.org/latest/reference-manual/native-image/)
- [GraalVM — Native Image runtime and static analysis](https://www.graalvm.org/latest/reference-manual/native-image/basics/)
- [GraalVM — Reachability metadata](https://www.graalvm.org/latest/reference-manual/native-image/metadata/)
- [GraalVM — Profile-guided optimization](https://www.graalvm.org/latest/reference-manual/native-image/optimizations-and-performance/PGO/)
- [GraalVM — Instrumentation, profiles and optimized builds](https://www.graalvm.org/latest/reference-manual/native-image/optimizations-and-performance/PGO/basic-usage/)
- [Oracle JDK 25 — Creating an application archive with `jar`](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jar.html)
- [Oracle JDK 25 — Compiler and AOT cache options for `java`](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
- [OpenJDK JEP 483 — Ahead-of-Time Class Loading & Linking in JDK 24](https://openjdk.org/jeps/483)
- [OpenJDK JEP 514 — Ahead-of-Time Command-Line Ergonomics in JDK 25](https://openjdk.org/jeps/514)
- [OpenJDK JEP 515 — Ahead-of-Time Method Profiling in JDK 25](https://openjdk.org/jeps/515)
- [OpenJDK JEP 516 — Ahead-of-Time Object Caching with Any GC in JDK 26](https://openjdk.org/jeps/516)

---
id: m11-05-virtual-threads
module: m11-concurrency
order: 5
title: Virtual threads
since: java-21
java_version: 25
prerequisites: [m11-04-executors, m01-03-memory-and-gc]
minutes: 25
---

## Why it exists

A platform thread is mapped to an operating-system thread with a large stack
and other fixed resources. Starting one per request works until there are
thousands of requests: the OS threads become the limit, even though most are
blocked waiting for I/O.

**Virtual threads** (final in Java 21, JEP 444) are threads scheduled by the
Java runtime instead of the OS. They are cheap enough to create one per task,
and they use the same `Thread` API you already know. When a virtual thread
blocks on ordinary Java I/O or `Thread.sleep`, the runtime moves it off its
**carrier** platform thread so that carrier can run another virtual thread.
They are meant for blocking work, not for making CPU calculations faster.

## Syntax

```java title="Three ways to start"
Runnable task = () -> System.out.println(Thread.currentThread().getName());

Thread v = Thread.ofVirtual().start(task);   // started virtual thread
Thread w = Thread.startVirtualThread(task);  // shortcut for the same thing
Thread t = Thread.ofVirtual().name("vt-", 0).unstarted(task);
t.start();                                    // start later if you need to join
```

`Thread.ofVirtual()` returns a builder; it also has `factory()` for code that
needs a `ThreadFactory`. `isVirtual()` tells virtual from platform threads.
Virtual threads are always **daemon** and always have `NORM_PRIORITY`; setting
the priority has no effect, and their name is the empty string unless you set
one.

The natural executor is one virtual thread per submitted task:

```java title="One virtual thread per task"
try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<String> result = pool.submit(() -> "done");
    System.out.println(result.get());
}
```

Do not pool virtual threads: they are already cheap, and reusing them only
recreates the queueing problem they remove. Close the executor (or join the
threads) because virtual threads do not keep the JVM alive on their own.

### The pinning caveat

A virtual thread **unmounts** when it blocks in Java code. It is **pinned** to
its carrier while it executes a `native` method or a call through the Foreign
Function & Memory API that blocks or waits on a monitor. During pinning, that
carrier cannot run other virtual threads, so many long pins defeat the point
of using virtual threads. Keep such native sections short.

In Java 21–23, entering `synchronized` also pinned the carrier. JEP 491 (Java
24) removed that limitation; on Java 25 a `synchronized` block no longer pins
a virtual thread. The native-code caveat still applies. For structured
groups of tasks, structured concurrency is still a preview feature — see
`appendix-preview-features` rather than using it on the main track.

## Examples

### A thousand small tasks

Each virtual thread increments one shared `AtomicInteger` (from
`m11-02-memory-model`), so the shared write is safe. Joining all threads makes
the final read safe too.

```java title="ManyVirtual.java"
import java.util.concurrent.atomic.AtomicInteger;

public class ManyVirtual {
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger count = new AtomicInteger();
        Thread[] threads = new Thread[1000];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = Thread.ofVirtual().start(() -> {
                count.incrementAndGet();
            });
        }
        for (Thread thread : threads) {
            thread.join();
        }
        System.out.println("count=" + count.get());
    }
}
```

```bash title="Shell"
java ManyVirtual.java
```

```text title="Expected output"
count=1000
```

Creating 1000 platform threads would consume far more memory; 1000 virtual
threads are ordinary here.

### One task per virtual thread

The executor creates a fresh virtual thread for each submitted task. Futures
keep the results ordered, and try-with-resources waits for completion.

```java title="VirtualPool.java"
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class VirtualPool {
    public static void main(String[] args) throws Exception {
        try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
            Future<Integer> a = pool.submit(() -> 2 * 3);
            Future<Integer> b = pool.submit(() -> 4 * 5);
            System.out.println(a.get() + " " + b.get());
        }
    }
}
```

```bash title="Shell"
java VirtualPool.java
```

```text title="Expected output"
6 20
```

### Names and identity

The numbered-name builder starts at the given value, and `currentThread()`
still returns the virtual thread itself, not its carrier.

```java title="VirtualNames.java"
public class VirtualNames {
    public static void main(String[] args) throws InterruptedException {
        Thread t = Thread.ofVirtual().name("vt-", 0).unstarted(() -> {
            Thread here = Thread.currentThread();
            System.out.println(here.getName() + " virtual=" + here.isVirtual());
        });
        t.start();
        t.join();
    }
}
```

```bash title="Shell"
java VirtualNames.java
```

```text title="Expected output"
vt-0 virtual=true
```

## Gotchas

**Do not pool virtual threads.** Use
`Executors.newVirtualThreadPerTaskExecutor()` or create a thread per task. A
fixed pool of virtual threads just adds a queue in front of a resource that
was meant to be plentiful.

**Native blocking still pins.** JEP 491 fixed pinning for `synchronized` on
Java 24+, not for native methods or foreign calls. Long blocking native code
occupies a carrier thread and reduces scalability.

**Virtual threads are daemon threads.** If `main` returns without joining or
closing the executor, the JVM can exit while tasks are still running. Wait
explicitly for work that must finish.

**They do not speed up CPU-bound work.** Virtual threads help when threads
spend most of their time blocked. For heavy computation, more threads than CPU
cores rarely helps.

**`ThreadLocal` scales poorly with millions of threads.** Each virtual thread
carries its own map. Prefer passing parameters, or use scoped values
(`m11-06-scoped-values`).

**Platform-thread assumptions break.** An empty default name, fixed priority,
and always-daemon status are normal for virtual threads. Code that depends on
thread groups, priorities, or `Thread.activeCount()` sees different results.

## Exercises

### 1. Count with 500 virtual threads

Write `HalfThousand.java`: start 500 virtual threads, each incrementing a
shared `AtomicInteger`, join them all, and print `count=500`.

```bash title="Shell"
java HalfThousand.java
```

```text title="Expected output"
count=500
```

### 2. Submit two tasks

Write `TwoVirtual.java` using `newVirtualThreadPerTaskExecutor()`. Submit
callables returning `1 + 1` and `2 + 1`, then print both results on one line:
`2 3`.

```bash title="Shell"
java TwoVirtual.java
```

```text title="Expected output"
2 3
```

### 3. Name a virtual thread

Write `OneName.java` using the numbered-name builder starting at `0`. The
thread prints `<name> virtual=<true or false>` from inside itself; join it in
main.

```bash title="Shell"
java OneName.java
```

```text title="Expected output"
vt-0 virtual=true
```

## Solutions

### 1.

```java title="HalfThousand.java"
import java.util.concurrent.atomic.AtomicInteger;

public class HalfThousand {
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger count = new AtomicInteger();
        Thread[] threads = new Thread[500];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = Thread.ofVirtual().start(() -> count.incrementAndGet());
        }
        for (Thread t : threads) t.join();
        System.out.println("count=" + count.get());
    }
}
```

The atomic protects the write; each `join()` waits for one thread.

### 2.

```java title="TwoVirtual.java"
import java.util.concurrent.*;

public class TwoVirtual {
    public static void main(String[] args) throws Exception {
        try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
            Future<Integer> a = pool.submit(() -> 1 + 1);
            Future<Integer> b = pool.submit(() -> 2 + 1);
            System.out.println(a.get() + " " + b.get());
        }
    }
}
```

Each task gets its own virtual thread; reading the futures in order fixes the
print order.

### 3.

```java title="OneName.java"
public class OneName {
    public static void main(String[] args) throws InterruptedException {
        Thread t = Thread.ofVirtual().name("vt-", 0).unstarted(() -> {
            Thread here = Thread.currentThread();
            System.out.println(here.getName() + " virtual=" + here.isVirtual());
        });
        t.start();
        t.join();
    }
}
```

`currentThread()` returns the virtual thread; the name comes from the builder.

## References

- [`java.lang.Thread`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html)
- [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444)
- [JEP 491 — Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- [`Thread.Builder`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.Builder.html)
- [`java.util.concurrent.Executors`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Executors.html)

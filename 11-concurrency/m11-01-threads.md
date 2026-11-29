---
id: m11-01-threads
module: m11-concurrency
order: 1
title: Threads
since: java-1.0
java_version: 25
prerequisites: [m04-01-classes-constructors, m08-01-exceptions]
minutes: 25
---

## Why it exists

Every Java program runs inside a **thread**: a sequence of instructions with
its own call stack. The thread that starts at `main` is not alone — the JVM and
your code can start more. With several threads, one can wait for input while
another computes, or several can share a workload.

Threads give concurrency but also new responsibilities. Two threads can change
the same variable at the same time, operations can overlap in surprising ways,
and a thread can outlive the work you meant it to do. Learning to *start*,
*wait for*, and *stop* a thread is the first step; the later topics in this
module explain how to make shared data safe.

A thread is not a faster CPU. Creating one costs memory and scheduling work,
so real programs usually reuse threads through an executor (`m11-04-executors`)
or use cheap virtual threads (`m11-05-virtual-threads`).

## Syntax

```java title="Thread essentials"
Runnable task = () -> System.out.println("hello");   // lambda: m07-01-lambdas
Thread t = Thread.ofPlatform().name("worker").unstarted(task);
t.start();                                          // schedule the thread
t.join();                                           // wait for it to finish
```

`start()` asks the JVM to run `run()` on a new thread. Calling `run()` directly
just invokes the method on the current thread, which is almost never what you
want. `join()` blocks until the target thread terminates; it also guarantees
that writes made by that thread are visible to the thread that returns from
`join()` (the precise rule is in `m11-02-memory-model`).

`Thread.sleep(milliseconds)` pauses the current thread and throws
`InterruptedException` if another thread interrupts it. Interruption is a
*request*, delivered by `t.interrupt()`; the sleeping thread must respond,
usually by stopping its loop. `Thread.currentThread().isInterrupted()` and
`Thread.interrupted()` test the flag (the latter clears it).

```java title="Useful members"
Thread.currentThread().getName();   // name of the running thread
Thread.currentThread().threadId();  // stable numeric id
t.isAlive();                        // started and not yet terminated
Thread.ofPlatform().daemon().start(task);
Thread.startVirtualThread(task);    // Java 21+, covered in m11-05-virtual-threads
```

A **daemon** thread does not keep the JVM alive: when only daemon threads
remain, the JVM exits. Ordinary (non-daemon) threads do keep it alive, so a
forgotten thread can prevent a program from ending.

## Examples

### One worker, one result

The worker writes into a one-element array (arrays are covered in
`m02-07-arrays`) and prints one line. The main thread calls `join()` before
reading it, so the result is safe to read.

```java title="OneWorker.java"
public class OneWorker {
    public static void main(String[] args) throws InterruptedException {
        int[] total = { 0 };
        Thread worker = Thread.ofPlatform().name("worker").unstarted(() -> {
            for (int i = 1; i <= 3; i++) {
                total[0] += i;
            }
            System.out.println(Thread.currentThread().getName() + ": done");
        });
        worker.start();
        worker.join();
        System.out.println("sum=" + total[0]);
    }
}
```

```bash title="Shell"
java OneWorker.java
```

```text title="Expected output"
worker: done
sum=6
```

Only the worker touches `total` while it runs, and `join()` establishes the
order: worker write, then main read. Without the join, main could print `0`.

### Interrupt a waiting thread

The worker polls its interrupt flag and sleeps between checks. Main lets it
run briefly, interrupts it, then joins so the final line is printed before the
program ends.

```java title="StopWorker.java"
public class StopWorker {
    public static void main(String[] args) throws InterruptedException {
        Thread worker = Thread.ofPlatform().name("ticker").start(() -> {
            while (!Thread.currentThread().isInterrupted()) {
                try {
                    Thread.sleep(10);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();  // restore the flag
                }
            }
            System.out.println("worker stopped");
        });
        Thread.sleep(30);
        worker.interrupt();
        worker.join();
        System.out.println("main done");
    }
}
```

```bash title="Shell"
java StopWorker.java
```

```text title="Expected output"
worker stopped
main done
```

`Thread.sleep` clears the interrupt flag when it throws, so the catch restores
it. Otherwise the loop would never notice the request.

### `run()` versus `start()`

The same `Runnable` prints the name of whatever thread executes it. Calling
`run()` uses `main`; calling `start()` creates the named child thread.

```java title="RunVsStart.java"
public class RunVsStart {
    public static void main(String[] args) throws InterruptedException {
        Runnable task = () -> System.out.println(Thread.currentThread().getName());
        Thread child = Thread.ofPlatform().name("child").unstarted(task);
        child.run();                 // still main
        child.start();               // now a new thread
        child.join();
    }
}
```

```bash title="Shell"
java RunVsStart.java
```

```text title="Expected output"
main
child
```

## Gotchas

**`start()` is not `run()`.** `start()` creates a new thread and schedules it;
`run()` is an ordinary method call on the current thread. Starting the same
thread twice throws `IllegalThreadStateException`.

**Do not call `Thread.stop()`.** It was deprecated because it could leave
shared objects half-updated. Use a flag or `interrupt()` and let the thread
finish its own work.

**Interruption is cooperative.** `interrupt()` only sets a flag or wakes a
blocked thread; code that never checks the flag will keep running. `sleep`
clears the flag when it throws, so restore it if you are not exiting.

**Daemon threads do not hold the program open.** A daemon worker may be killed
mid-task when `main` ends. Use `join()` or a non-daemon thread when the work
must finish.

**`join()` on an unstarted thread returns immediately.** Start first, then
join. `join()` throws `InterruptedException`, so the waiting thread must
handle it too.

**Thread order is not a schedule.** Do not rely on sleep durations or startup
order to make two threads alternate. Coordinate with `join()`, locks
(`m11-03-synchronization`), or executors (`m11-04-executors`).

## Exercises

### 1. Greet from a named thread

Write `Named.java`. Start a platform thread named `helper` that prints
`hello from helper`, then join it and print `joined` from `main`.

```bash title="Shell"
java Named.java
```

```text title="Expected output"
hello from helper
joined
```

### 2. Add up a range

Write `Range.java`. A worker adds the integers 1 through 5 into a one-element
array. Main joins and prints `sum=15`.

```bash title="Shell"
java Range.java
```

```text title="Expected output"
sum=15
```

### 3. Show run versus start

Write `TwoCalls.java` using one `Runnable` that prints
`thread=<name>`. Call `run()` directly, then `start()` on a thread named
`child`, then join.

```bash title="Shell"
java TwoCalls.java
```

```text title="Expected output"
thread=main
thread=child
```

## Solutions

### 1.

```java title="Named.java"
public class Named {
    public static void main(String[] args) throws InterruptedException {
        Thread helper = Thread.ofPlatform().name("helper").start(
                () -> System.out.println("hello from " + Thread.currentThread().getName()));
        helper.join();
        System.out.println("joined");
    }
}
```

The worker prints its own name; `join()` makes `joined` the last line.

### 2.

```java title="Range.java"
public class Range {
    public static void main(String[] args) throws InterruptedException {
        int[] result = { 0 };
        Thread worker = Thread.ofPlatform().unstarted(() -> {
            for (int i = 1; i <= 5; i++) {
                result[0] += i;
            }
        });
        worker.start();
        worker.join();
        System.out.println("sum=" + result[0]);
    }
}
```

Only the worker writes during execution; the join makes `15` visible to main.

### 3.

```java title="TwoCalls.java"
public class TwoCalls {
    public static void main(String[] args) throws InterruptedException {
        Runnable task = () -> System.out.println("thread=" + Thread.currentThread().getName());
        Thread child = Thread.ofPlatform().name("child").unstarted(task);
        child.run();
        child.start();
        child.join();
    }
}
```

The first call stays on `main` because it is a plain method call; `start()`
runs the task on a new thread named `child`.

## References

- [JLS §17 — Threads and Locks](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html)
- [`java.lang.Thread`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html)
- [`java.lang.Runnable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Runnable.html)
- [`Thread.Builder`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.Builder.html)

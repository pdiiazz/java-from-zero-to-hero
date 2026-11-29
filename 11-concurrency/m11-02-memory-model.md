---
id: m11-02-memory-model
module: m11-concurrency
order: 2
title: The memory model
since: java-5
java_version: 25
prerequisites: [m11-01-threads, m01-03-memory-and-gc]
minutes: 25
---

## Why it exists

A single thread sees its own writes in order. With several threads, that
promise disappears: a value written by one thread may be held in a register or
cache and never noticed by another, and independent statements may appear to
swap order. The **Java Memory Model** (JLS §17) is the set of rules that says
when a write *must* be visible to a read in another thread.

The central rule is **happens-before**: if action A happens-before action B,
then A's effects are visible to B and A is ordered before B. Without such a
relationship, there is no guarantee — even if you can see the write happen
first in a debug run.

Knowing the rule lets you choose the smallest safe tool: `volatile` for one
flag, an atomic for one counter, a lock (`m11-03-synchronization`) for a group
of related values, and `join()` (`m11-01-threads`) when one thread must finish
before another reads its work.

## Syntax

```java title="Happens-before edges you can rely on"
// 1. Program order: actions in one thread are ordered.
x = 1;
y = 2;

// 2. Thread start: everything before start() happens-before the new thread.
ready = true;
Thread t = Thread.ofPlatform().start(task);

// 3. Thread join: everything in the joined thread happens-before join() returns.
t.join();
System.out.println(taskResult);

// 4. Volatile: a write happens-before every later read of that same field.
static volatile boolean running = true;

// 5. Monitor: unlock happens-before a later lock of the same object.
synchronized (lock) { shared++; }

// 6. Transitivity: if A -> B and B -> C, then A -> C.
```

A **volatile** field has two properties: reads and writes of the field are
atomic, and a read always sees the most recent write in the synchronization
order. It does *not* make a sequence of operations atomic. `volatile int n;
n++;` is still a read, an add, and a write that can interleave with another
thread.

For a single value with compound operations, use the atomic classes:

```java title="Atomic operations"
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.atomic.AtomicBoolean;

AtomicInteger count = new AtomicInteger(0);
count.incrementAndGet();              // atomic read-modify-write
int old = count.getAndAdd(10);        // returns the value before the add
AtomicBoolean flag = new AtomicBoolean(false);
flag.compareAndSet(false, true);      // true if the change happened
```

A `final` field is also helpful: when an object is constructed without
letting `this` escape, every thread that later gets the object sees the final
field values set by the constructor.

## Examples

### A stop flag: broken, then fixed

The first version looks reasonable but is **BROKEN**: `running` is an ordinary
field, so the worker may keep spinning forever after main writes `false`. It
is shown only as a demonstration — do not copy it.

```java title="BrokenFlag.java (BROKEN - may never stop)"
public class BrokenFlag {
    static boolean running = true;           // no happens-before edge

    public static void main(String[] args) throws InterruptedException {
        Thread worker = Thread.ofPlatform().start(() -> {
            while (running) { /* spin */ }
            System.out.println("off");
        });
        Thread.sleep(10);
        running = false;
        worker.join();
    }
}
```

The fix is one word: `volatile`. The write now happens-before the worker's
later read, so the loop ends.

```java title="VolatileFlag.java"
public class VolatileFlag {
    static volatile boolean running = true;

    public static void main(String[] args) throws InterruptedException {
        Thread worker = Thread.ofPlatform().start(() -> {
            while (running) { /* spin */ }
            System.out.println("off");
        });
        Thread.sleep(10);
        running = false;
        worker.join();
        System.out.println("joined");
    }
}
```

```bash title="Shell"
java VolatileFlag.java
```

```text title="Expected output"
off
joined
```

### A shared counter: broken, then fixed

`count++` is three steps, so four threads lose updates. This **BROKEN** version
usually prints a number below 1000; the exact value varies and is not an
expected result.

```java title="BrokenCount.java (BROKEN - lost updates)"
public class BrokenCount {
    static int count = 0;

    public static void main(String[] args) throws InterruptedException {
        Thread[] workers = new Thread[4];
        for (int i = 0; i < workers.length; i++) {
            workers[i] = Thread.ofPlatform().start(() -> {
                for (int n = 0; n < 250; n++) count++;
            });
        }
        for (Thread t : workers) t.join();
        System.out.println("count=" + count);   // not reliably 1000
    }
}
```

`AtomicInteger.incrementAndGet()` performs the whole read-modify-write as one
atomic action, so no update is lost.

```java title="SafeCount.java"
import java.util.concurrent.atomic.AtomicInteger;

public class SafeCount {
    static final AtomicInteger COUNT = new AtomicInteger();

    public static void main(String[] args) throws InterruptedException {
        Thread[] workers = new Thread[4];
        for (int i = 0; i < workers.length; i++) {
            workers[i] = Thread.ofPlatform().start(() -> {
                for (int n = 0; n < 250; n++) COUNT.incrementAndGet();
            });
        }
        for (Thread t : workers) t.join();
        System.out.println("count=" + COUNT.get());
    }
}
```

```bash title="Shell"
java SafeCount.java
```

```text title="Expected output"
count=1000
```

## Gotchas

**Volatile gives visibility, not compound atomicity.** A volatile flag is
enough for one boolean; a volatile counter with `++` still loses updates. Use
an atomic or a lock.

**Happens-before is a guarantee, not a timestamp.** Two actions with no edge
between them may behave in either order, and testing cannot prove they are
safe. Reason from the rules instead.

**`synchronized` provides both exclusion and visibility.** Unlocking a monitor
happens-before a later lock of that monitor, so protected fields are up to
date inside the block.

**`start()` and `join()` are real edges.** Writes before `start()` are visible
in the new thread; writes in a thread are visible after `join()` returns.
That is why the worker examples in `m11-01-threads` are safe.

**Atomics do not fix check-then-act.** `if (flag.compareAndSet(false, true))`
is fine; `if (!set.contains(x)) set.add(x)` is not, even if `set` is atomic in
parts. Use a lock for the whole invariant.

**Do not leak `this` from a constructor.** Starting a thread from a constructor
can let another thread read fields before initialization finishes. Build the
object fully, then publish it.

## Exercises

### 1. Make a flag visible

Write `StopFlag.java` with a `volatile boolean go` initially `true`. A worker
spins until it becomes `false`, then prints `stopped`. Main sleeps 10 ms,
sets `go = false`, joins, and prints `done`.

```bash title="Shell"
java StopFlag.java
```

```text title="Expected output"
stopped
done
```

### 2. Count with atomics

Write `AtomicSum.java`: start two platform threads, each calling
`COUNT.incrementAndGet()` 500 times on a shared `AtomicInteger`. Join both and
print `count=1000`.

```bash title="Shell"
java AtomicSum.java
```

```text title="Expected output"
count=1000
```

### 3. Read through `join()`

Write `Handoff.java`. A worker sets `data[0] = 42` in a one-element array;
main joins it and prints `value=42`. The array is not volatile — the join is
what makes the write visible.

```bash title="Shell"
java Handoff.java
```

```text title="Expected output"
value=42
```

## Solutions

### 1.

```java title="StopFlag.java"
public class StopFlag {
    static volatile boolean go = true;

    public static void main(String[] args) throws InterruptedException {
        Thread worker = Thread.ofPlatform().start(() -> {
            while (go) { /* spin */ }
            System.out.println("stopped");
        });
        Thread.sleep(10);
        go = false;
        worker.join();
        System.out.println("done");
    }
}
```

The volatile write happens-before the worker's next volatile read, so the spin
ends.

### 2.

```java title="AtomicSum.java"
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicSum {
    static final AtomicInteger COUNT = new AtomicInteger();

    public static void main(String[] args) throws InterruptedException {
        Thread a = Thread.ofPlatform().start(() -> {
            for (int i = 0; i < 500; i++) COUNT.incrementAndGet();
        });
        Thread b = Thread.ofPlatform().start(() -> {
            for (int i = 0; i < 500; i++) COUNT.incrementAndGet();
        });
        a.join();
        b.join();
        System.out.println("count=" + COUNT.get());
    }
}
```

Each increment is atomic; the joins ensure both threads finished before the
print.

### 3.

```java title="Handoff.java"
public class Handoff {
    public static void main(String[] args) throws InterruptedException {
        int[] data = { 0 };
        Thread worker = Thread.ofPlatform().start(() -> data[0] = 42);
        worker.join();
        System.out.println("value=" + data[0]);
    }
}
```

Termination of the worker happens-before `join()` returns, so main sees `42`
without `volatile`.

## References

- [JLS §17 — Threads and Locks](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html)
- [`java.lang.Thread`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html)
- [`java.util.concurrent.atomic.AtomicInteger`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html)
- [`java.util.concurrent.atomic.AtomicBoolean`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicBoolean.html)

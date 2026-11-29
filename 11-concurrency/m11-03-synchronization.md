---
id: m11-03-synchronization
module: m11-concurrency
order: 3
title: Synchronization
since: java-1.0
java_version: 25
prerequisites: [m11-01-threads, m11-02-memory-model]
minutes: 30
---

## Why it exists

`volatile` can publish one flag, and an atomic can update one number, but most
shared data comes in related pieces: a balance and its transaction log, a queue
and its size. Changing those in separate atomic steps leaves moments where
another thread sees a half-updated object.

**Synchronization** solves both problems at once. It gives **mutual exclusion**
(only one thread at a time runs the protected code) and **visibility** (unlocking
a monitor happens-before a later lock of that monitor, so the next thread sees
the previous writes). Java's original tool is the `synchronized` keyword; the
`java.util.concurrent` package adds more flexible locks and atomics.

## Syntax

Every object has an **intrinsic lock**, also called a monitor. A thread that
enters a `synchronized` block holds that lock until it leaves, normally or by
throwing.

```java title="Intrinsic lock forms"
private final Object lock = new Object();

synchronized (lock) {          // block: lock an explicit object
    sharedField++;
}

synchronized void increment() { // instance method: locks `this`
    count++;
}

static synchronized void reset() { // static method: locks the Class object
    count = 0;
}
```

Locks are **reentrant**: a thread that already holds a lock can acquire it
again (for example, a synchronized method calling another synchronized method
on the same object). Other threads wait. Locks are not fair: Java does not
promise which waiting thread goes next.

```java title="Coordination with wait and notify"
synchronized (lock) {
    while (!ready) {           // always a loop, never a single if
        lock.wait();           // releases the lock and waits
    }
    use(result);
}

synchronized (lock) {
    result = compute();
    ready = true;
    lock.notifyAll();          // wake every waiter
}
```

`wait`, `notify` and `notifyAll` must be called while holding the lock of the
same object, and `wait` throws `InterruptedException`. The loop handles
**spurious wakeups** and a condition that changes before a thread begins
waiting.

```java title="Explicit lock and atomics"
ReentrantLock gate = new ReentrantLock();
gate.lock();
try {
    sharedField++;
} finally {
    gate.unlock();              // mandatory, even on exceptions
}

AtomicInteger n = new AtomicInteger();
n.incrementAndGet();            // simpler for a single counter
```

## Examples

### Broken counter, fixed with an intrinsic lock

The **BROKEN** version uses `count++` from four threads. It is shown as a
demonstration of lost updates; its printed value varies and is not reliable.

```java title="RacyCount.java (BROKEN - lost updates)"
public class RacyCount {
    static int count;

    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[4];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = Thread.ofPlatform().start(() -> {
                for (int n = 0; n < 250; n++) count++;
            });
        }
        for (Thread t : threads) t.join();
        System.out.println("count=" + count);
    }
}
```

Guarding the increment with a private lock makes the read-modify-write one
indivisible action. It also publishes the value to the next thread that enters
the block.

```java title="LockedCount.java"
public class LockedCount {
    private static final Object LOCK = new Object();
    private static int count;

    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[4];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = Thread.ofPlatform().start(() -> {
                for (int n = 0; n < 250; n++) {
                    synchronized (LOCK) {
                        count++;
                    }
                }
            });
        }
        for (Thread t : threads) t.join();
        System.out.println("count=" + count);
    }
}
```

```bash title="Shell"
java LockedCount.java
```

```text title="Expected output"
count=1000
```

### A handoff box with wait and notifyAll

The consumer waits until an item exists. `wait()` releases the lock so the
producer can enter; `notifyAll()` wakes the consumer, which reacquires the lock
before returning from `wait()`.

```java title="HandoffBox.java"
public class HandoffBox {
    private final Object lock = new Object();
    private String item;

    void put(String value) {
        synchronized (lock) {
            item = value;
            lock.notifyAll();
        }
    }

    String take() throws InterruptedException {
        synchronized (lock) {
            while (item == null) {
                lock.wait();
            }
            String value = item;
            item = null;
            return value;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        HandoffBox box = new HandoffBox();
        Thread consumer = Thread.ofPlatform().start(() -> {
            try {
                System.out.println("got: " + box.take());
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });
        box.put("ping");
        consumer.join();
        System.out.println("producer done");
    }
}
```

```bash title="Shell"
java HandoffBox.java
```

```text title="Expected output"
got: ping
producer done
```

Whether `put` happens before or after the consumer starts waiting, the `while`
loop makes the result the same.

## Gotchas

**Lock a private final object.** `synchronized (this)` exposes your lock to
outside code, and `synchronized ("text")` uses an interned string shared
across the program. A `private final Object lock` belongs only to your class.

**`wait()` releases the lock; `sleep()` does not.** Calling `wait()` without
holding the lock throws `IllegalMonitorStateException`. Unlike `wait`,
`sleep` keeps every monitor it holds.

**Always wait in a loop.** A thread can wake without a `notify` (spurious
wakeup), and the condition may already have changed. Use `while (!ready)
lock.wait();`, never a single `if`.

**Prefer `notifyAll()` to `notify()`.** `notify()` wakes one arbitrary waiter;
if it wakes a thread that cannot make progress, the others stay asleep forever.
`notifyAll()` with a condition loop is simpler to reason about.

**Unlock in `finally`.** With `ReentrantLock`, an exception between `lock()`
and `unlock()` would leave the lock held forever. The `try`/`finally` pair is
not optional (exceptions are covered in `m08-01-exceptions`).

**Locks do not design your algorithm.** Two threads can lock correctly and
still deadlock if each waits for a lock the other holds. Keep critical sections
short and always acquire nested locks in a fixed order.

## Exercises

### 1. Guard the counter

Write `Guarded.java`: four threads each add 250 to a static `int` inside
`synchronized (LOCK)`, then join and print `total=1000`.

```bash title="Shell"
java Guarded.java
```

```text title="Expected output"
total=1000
```

### 2. Hand off a value

Write `WaitBox.java` with a `put` method and a `take` method using `wait()` in
a loop and `notifyAll()`. Start a consumer that prints `got: data`, put
`data` from main, join, then print `sent`.

```bash title="Shell"
java WaitBox.java
```

```text title="Expected output"
got: data
sent
```

### 3. Use a ReentrantLock

Write `Gated.java`: two threads each increment a shared `int` 500 times while
holding a static `ReentrantLock`, with `unlock()` in a `finally` block. Print
`count=1000` after joining.

```bash title="Shell"
java Gated.java
```

```text title="Expected output"
count=1000
```

## Solutions

### 1.

```java title="Guarded.java"
public class Guarded {
    private static final Object LOCK = new Object();
    private static int total;

    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[4];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = Thread.ofPlatform().start(() -> {
                for (int n = 0; n < 250; n++) {
                    synchronized (LOCK) {
                        total++;
                    }
                }
            });
        }
        for (Thread t : threads) t.join();
        System.out.println("total=" + total);
    }
}
```

The lock makes each increment atomic; the unlock before the next lock also
makes the value visible.

### 2.

```java title="WaitBox.java"
public class WaitBox {
    private final Object lock = new Object();
    private String value;

    void put(String v) {
        synchronized (lock) {
            value = v;
            lock.notifyAll();
        }
    }

    String take() throws InterruptedException {
        synchronized (lock) {
            while (value == null) lock.wait();
            return value;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        WaitBox box = new WaitBox();
        Thread t = Thread.ofPlatform().start(() -> {
            try {
                System.out.println("got: " + box.take());
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });
        box.put("data");
        t.join();
        System.out.println("sent");
    }
}
```

The `while` loop is correct whether the item arrives before or after the
consumer begins waiting.

### 3.

```java title="Gated.java"
import java.util.concurrent.locks.ReentrantLock;

public class Gated {
    private static final ReentrantLock LOCK = new ReentrantLock();
    private static int count;

    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[2];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = Thread.ofPlatform().start(() -> {
                for (int n = 0; n < 500; n++) {
                    LOCK.lock();
                    try {
                        count++;
                    } finally {
                        LOCK.unlock();
                    }
                }
            });
        }
        for (Thread t : threads) t.join();
        System.out.println("count=" + count);
    }
}
```

`finally` guarantees the lock is released even if the body throws.

## References

- [`java.lang.Object`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html)
- [`java.util.concurrent.locks.ReentrantLock`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)
- [`java.util.concurrent.locks.StampedLock`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/StampedLock.html)
- [`java.util.concurrent.atomic.AtomicInteger`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html)
- [`java.util.concurrent.atomic.AtomicReference`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html)

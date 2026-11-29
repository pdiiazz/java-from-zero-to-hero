---
id: m01-03-memory-and-gc
module: m01-the-platform
order: 3
title: Memory and garbage collection
since: java-1.0
java_version: 25
prerequisites: [m01-02-jvm-bytecode]
minutes: 25
---

## Why it exists

Java programs create objects without freeing them. The garbage collector (GC)
reclaims storage unreachable from a running computation: no dangling pointers or
double frees, but a cache of strong references still leaks and a file descriptor
is not reclaimed by a heap collector.

The JVM Specification describes abstract run-time data areas — a JVM stack per
thread, a shared heap, a method area — but does not mandate their layout. HotSpot,
the JVM in standard OpenJDK builds, keeps frames on per-thread stacks and objects
in a heap; another JVM may differ. Headers and collectors below are HotSpot facts,
not language guarantees.

In Java 25, G1 is the default on server-class configurations (JEP 248, JDK 9; JEP
523 makes it universal only in JDK 27). ZGC is the opt-in low-latency collector:
a product since JDK 15 (JEP 377), generational since JDK 21 (JEP 439), default
mode since JDK 23 (JEP 474), non-generational removed in JDK 24 (JEP 490).
Reference objects and `Cleaner` let a program observe reachability changes and
arrange cleanup without owning the object's lifetime.

## Syntax

A call creates a frame holding its locals and intermediate values; a local of
reference type points to a heap object. Frames vanish when methods return. JVMS
§2.5 neither requires the abstract areas to be contiguous nor fixes their
physical layout.

### Object headers (HotSpot)

```text title="Traditional 64-bit HotSpot object layout (conceptual)"
ordinary object: [ mark word 64 bits ][ klass pointer 32 bits (compressed) ]
array object:    [ mark word ][ klass pointer ][ length 32 bits ][ elements ]
```

The **mark word** holds the identity hash code once computed, GC age bits, and
lock/tag bits. The **klass pointer** identifies the class; arrays add a 32-bit
length field. Field references are compressed by default (32-bit offsets, about
32 GB of heap; `-XX:+UseCompressedOops`), as are class pointers. JDK 25 delivers
*compact object headers* as a product feature (JEP 519): the class pointer is
folded into a 64-bit header. It is **not** the default in Java 25 — enable it with
`-XX:+UseCompactObjectHeaders` and no experimental unlock; JEP 534 changes the
default in JDK 27.

### Collectors and roots

A **GC root** is a reference from outside the heap treated as definitely live:
locals and operand stacks of live threads, static fields, JNI references, and
internal JVM structures. Tracing follows references from the roots; everything
reached is live. **Mark–sweep–compact** marks that reachable graph, sweeps the
unmarked objects, then slides survivors together and updates references.

- **G1** divides the heap into equally sized *regions* (1–32 MB, ergonomically
  chosen) and reclaims space by *evacuation*: live objects are copied out of
  selected regions, compacting them as they go. `-XX:MaxGCPauseMillis=200`
  (default 200 ms) is a pause-time goal, not a promise.
- **ZGC** (`-XX:+UseZGC`) targets sub-millisecond pauses largely independent of
  heap size, at some throughput cost. It encodes metadata in *colored pointers*
  and checks them with *load barriers* injected when code reads a reference;
  generational ZGC adds store barriers for cross-generation references.

```bash title="HotSpot options (Java 25)"
java -XX:+UseG1GC App                   # select G1
java -XX:+UseZGC App                    # select generational ZGC
java -XX:MaxGCPauseMillis=100 App       # G1 pause goal
java -XX:+UseCompactObjectHeaders App   # opt-in layout
```

### Reference objects

An **object** is a value built from a class (`m04-01-classes-constructors`), and
`null` means "no object" (`m02-02-variables-scope`). The `<T>` in
`SoftReference<T>` is a type parameter (`m05-01-generics`), and `implements`
supplies the methods promised by an interface (`m04-08-abstract-vs-interface`).

| Type | `get()` | Cleared when | Typical use |
| --- | --- | --- | --- |
| `SoftReference<T>` | referent, until cleared | at the collector's discretion under memory pressure | memory-sensitive caches |
| `WeakReference<T>` | referent, until cleared | when the referent is only weakly reachable | canonicalizing maps |
| `PhantomReference<T>` | always `null` | after the referent becomes unreachable and finalized | post-mortem cleanup |

Register a reference with a `ReferenceQueue` to learn when its referent changed
reachability: the collector clears the reference so `get()` returns `null`, then
enqueues the reference object, which the program then `poll()`s or `remove()`s.
Construction and queue handling appear in the second example below.

### Cleaner

`Cleaner` builds on phantom references. Its `Runnable` action **must not refer to
the object being registered**, or that object never becomes phantom reachable
and the action never runs. Keep cleanup state in a `static` nested class holding
only the data the action needs.

```java title="Cleaner state-holder pattern"
private static final Cleaner CLEANER = Cleaner.create();
static final class State implements Runnable {
    private final long nativeHandle; // no reference to the owner
    State(long nativeHandle) { this.nativeHandle = nativeHandle; }
    public void run() { /* release nativeHandle */ }
}
private final Cleaner.Cleanable cleanable = CLEANER.register(this, new State(handle));
void close() { cleanable.clean(); } // prompt, at most once
```

## Examples

### Frames on the stack, one object on the heap

Each recursive call gets its own frame with its own `depth`, but all frames share
the single array on the heap.

```java title="Frames.java"
int[] shared = {0};
void descend(int depth, int[] values) {
    values[0] += depth;
    IO.println("depth " + depth + ", total " + values[0]);
    if (depth > 0) descend(depth - 1, values);
}
void main() {
    descend(2, shared);
    IO.println("final " + shared[0]);
}
```

Run it with `java Frames.java`:

```text title="Expected output"
depth 2, total 2
depth 1, total 3
depth 0, total 3
final 3
```

### Three reference strengths and a queue

A strong local keeps the referent alive, so `soft.get()` and `weak.get()` return
it; a phantom reference never returns its referent. Explicit `clear()` and
`enqueue()` calls make the queue mechanism observable without waiting for a GC
cycle — in production the collector performs both steps.

```java title="References.java"
import java.lang.ref.*;

void main() {
    ReferenceQueue<Object> queue = new ReferenceQueue<>();
    Object value = new Object();
    SoftReference<Object> soft = new SoftReference<>(value, queue);
    WeakReference<Object> weak = new WeakReference<>(value, queue);
    PhantomReference<Object> phantom = new PhantomReference<>(value, queue);
    IO.println("soft " + (soft.get() != null) + " weak " + (weak.get() != null)
            + " phantom " + (phantom.get() != null));
    for (Reference<?> r : new Reference<?>[]{soft, weak, phantom}) {
        r.clear();
        r.enqueue();
    }
    int count = 0;
    while (queue.poll() != null) count++;
    IO.println("enqueued: " + count);
}
```

Run it with `java References.java`:

```text title="Expected output"
soft true weak true phantom false
enqueued: 3
```

### Cleaner as a backstop for `close`

`State` holds only an `int` label, standing in for a native handle, with no path
back to `Cleanup`. Explicit `close()` is the normal route; the cleaner is the
fallback.

```java title="Cleanup.java"
import java.lang.ref.Cleaner;

public class Cleanup {
    private static final Cleaner CLEANER = Cleaner.create();
    static final class State implements Runnable {
        private final int id;
        State(int id) { this.id = id; }
        public void run() { IO.println("cleanup " + id); }
    }
    private final Cleaner.Cleanable cleanable;
    Cleanup(int id) { cleanable = CLEANER.register(this, new State(id)); }
    public void close() { cleanable.clean(); }
    public static void main(String[] args) {
        Cleanup resource = new Cleanup(7);
        IO.println("open 7");
        resource.close();
        resource.close(); // at most one action
    }
}
```

Run it with `java Cleanup.java`:

```text title="Expected output"
open 7
cleanup 7
```

## Gotchas

**The spec defines the heap only abstractly.** JVMS §2.5.3 says the heap is the
shared run-time data area from which class instances and arrays are allocated and
whose storage is reclaimed by a GC. It mandates no physical layout, header
format, region structure, or collection algorithm. HotSpot's headers, regions,
and barriers are implementation facts; do not write code that depends on them.
Compact headers are supported but not the Java 25 default (JEP 519; JEP 534
changes that in JDK 27). JDK 24 required an experimental unlock; earlier JDKs do
not have the flag.

**G1 is the default only in server configurations in Java 25.** HotSpot may still
choose Serial on small, constrained machines; JDK 27's JEP 523 changes that.
`-XX:MaxGCPauseMillis=100` is a goal, not real-time; ZGC's sub-millisecond pauses
trade away some throughput. Check GC logs before asserting which collector ran.

**`System.gc()` is a suggestion.** No specification fixes when a weak reference
is cleared. Tests must not depend on GC timing; drive the queue explicitly or
poll with a bounded wait.

**Phantom references, queues and cleaning actions.** `phantom.get()` is always
`null`; store post-mortem data in a custom `Reference` subclass or a `Cleaner`
state holder. A reference object must itself stay reachable: the API notes that
a queue does not track its references, so an unreachable `WeakReference` is never
enqueued. A cleaning action must never capture the referent — a lambda reading
its fields or an inner class with an implicit outer reference prevents phantom
reachability. Use a `static` nested state class.

**A cleaner is not a destructor.** Its action runs on the cleaner thread, at
most once, after an unspecified delay; exceptions are ignored and behaviour at
`System.exit` is implementation-specific. Close resources with
try-with-resources (`m08-02-try-with-resources`) and let `Cleaner` be the
fallback.

## Exercises

### 1. Share heap state across stack frames

Write `Shared.java` with field `int[] counts = {0};` and `void bump(int n)` that
adds `n` to `counts[0]` and prints `n=<n> sum=<sum>`; `void main()` calls `bump(1)`,
`bump(2)`, then prints `total 3`. Expected output after `java Shared.java`:

```text title="Expected output"
n=1 sum=1
n=2 sum=3
total 3
```

### 2. Observe a weak reference and its queue

Write `WeakSeen.java` with a `WeakReference<Object>` registered with a
`ReferenceQueue<Object>`. Keep a strong local to the referent and print
`present true`; then `clear()` and `enqueue()` it, poll the queue and print
`queued true`, then print `present false`. Expected output after
`java WeakSeen.java`:

```text title="Expected output"
present true
queued true
present false
```

### 3. Give a cleaner a state holder

Write `Nativeish.java` with a `Cleaner`, a `static` nested `State implements
Runnable` holding a `String` label (no owner reference), and a `close()` that
calls `cleanable.clean()`. In `main`, print `using A` and close twice. Expected
output after `java Nativeish.java`:

```text title="Expected output"
using A
released A
```

## Solutions

### 1.

```java title="Shared.java"
int[] counts = {0};
void bump(int n) {
    counts[0] += n;
    IO.println("n=" + n + " sum=" + counts[0]);
}
void main() {
    bump(1);
    bump(2);
    IO.println("total " + counts[0]);
}
```

Each call has its own frame holding `n`; `counts` is one heap array.

### 2.

```java title="WeakSeen.java"
import java.lang.ref.*;

void main() {
    ReferenceQueue<Object> queue = new ReferenceQueue<>();
    Object value = new Object();
    WeakReference<Object> ref = new WeakReference<>(value, queue);
    IO.println("present " + (ref.get() != null));
    ref.clear();
    ref.enqueue();
    IO.println("queued " + (queue.poll() == ref));
    IO.println("present " + (ref.get() != null));
}
```

The strong local explains the first `true`; `enqueue()` mimics the collector.

### 3.

```java title="Nativeish.java"
import java.lang.ref.Cleaner;

public class Nativeish {
    private static final Cleaner CLEANER = Cleaner.create();
    static final class State implements Runnable {
        private final String label;
        State(String label) { this.label = label; }
        public void run() { IO.println("released " + label); }
    }
    private final Cleaner.Cleanable cleanable;
    Nativeish(String label) { cleanable = CLEANER.register(this, new State(label)); }
    void close() { cleanable.clean(); }
    public static void main(String[] args) {
        Nativeish resource = new Nativeish("A");
        IO.println("using A");
        resource.close();
        resource.close();
    }
}
```

`State` is `static` and stores only a `String`, so it cannot retain the owner;
the second `close()` is harmless.

## References

- [`java.lang.ref` package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ref/package-summary.html)
- [`java.lang.ref.Cleaner`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ref/Cleaner.html)
- [`java.lang.ref.WeakReference`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ref/WeakReference.html)
- [`java.lang.ref.SoftReference`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ref/SoftReference.html)
- [`java.lang.ref.PhantomReference`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ref/PhantomReference.html)
- [JVMS §2.5 — Runtime Data Areas](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5)
- [`java` tool — GC and layout options](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
- [HotSpot GC Tuning Guide — G1](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html)
- [JEP 248 — Make G1 the Default Garbage Collector](https://openjdk.org/jeps/248)
- [JEP 377 — ZGC: A Scalable Low-Latency Garbage Collector (Production)](https://openjdk.org/jeps/377)
- [JEP 439 — Generational ZGC](https://openjdk.org/jeps/439)
- [JEP 474 — ZGC: Generational Mode by Default](https://openjdk.org/jeps/474)
- [JEP 490 — ZGC: Remove the Non-Generational Mode](https://openjdk.org/jeps/490)
- [JEP 519 — Compact Object Headers](https://openjdk.org/jeps/519)
- [JEP 523 — Make G1 the Default Garbage Collector in All Environments](https://openjdk.org/jeps/523)
- [JEP 534 — Compact Object Headers by Default](https://openjdk.org/jeps/534)

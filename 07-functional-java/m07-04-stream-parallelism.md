---
id: m07-04-stream-parallelism
module: m07-functional-java
order: 4
title: Stream parallelism and gatherers
since: java-8
java_version: 25
prerequisites: [m07-02-stream-pipelines]
minutes: 30
---

## Why it exists

Streams are sequential by default. Calling `parallel()` asks the runtime to
split the work into chunks and process them on several threads. For a large,
CPU-bound pipeline whose steps do not interfere, that can be faster.

The word "asks" matters. Splitting has a cost, results must be combined, and
the JDK uses a shared pool of threads. A small pipeline, a quick operation, or
work that waits on I/O can end up slower than the sequential version. Worse,
lambdas that change shared state give different answers when several threads
run them.

Gatherers, added in Java 24 (JEP 485), fill a gap between built-in stream
operations and a full custom collector. They let you write a new *intermediate*
operation, such as grouping values into windows or producing a running total,
and drop it into a normal pipeline.

## Syntax

```java title="ParallelStreams.java"
import java.util.List;
import java.util.stream.IntStream;

int total = IntStream.rangeClosed(1, 10).parallel().sum();  // 55
List<Integer> values = List.of(1, 2, 3).parallelStream().toList();
List<Integer> back = values.stream().parallel().sequential().toList();
```

`parallel()` and `sequential()` return a stream with that mode set; the last
call on a pipeline wins. `parallelStream()` is a shortcut for
`collection.stream().parallel()`.

```java title="Gatherers.java"
import java.util.List;
import java.util.stream.Gatherers;
import java.util.stream.Stream;

List<List<Integer>> windows = Stream.of(1, 2, 3, 4, 5)
    .gather(Gatherers.windowFixed(2))       // [[1, 2], [3, 4], [5]]
    .toList();

List<Integer> running = Stream.of(1, 2, 3)
    .gather(Gatherers.scan(() -> 0, Integer::sum)) // [1, 3, 6]
    .toList();
```

A `Gatherer<T, A, R>` consumes `T`, keeps optional state `A`, and produces `R`.
It has an initializer, an integrator that accepts one element, an optional
combiner for splitting work, and a finisher. The built-in `Gatherers` class
supplies ready-made ones: `windowFixed`, `windowSliding`, `scan`, `fold` and
`mapConcurrent`. `gather` is an intermediate operation, so everything after it
stays lazy until a terminal operation runs.

`Gatherers.mapConcurrent(n, mapper)` runs a function concurrently with at most
`n` tasks at a time, using virtual threads (covered in
`m11-05-virtual-threads`). It preserves encounter order.

## Examples

### Parallel sum stays correct because addition combines cleanly

```java title="ParallelSum.java"
import java.util.stream.IntStream;

void main() {
    int sequential = IntStream.rangeClosed(1, 10).sum();
    int parallel = IntStream.rangeClosed(1, 10).parallel().sum();
    IO.println("sequential: " + sequential);
    IO.println("parallel: " + parallel);
}
```

```text title="Expected output"
sequential: 55
parallel: 55
```

Sum has an identity (`0`) and an associative combining step, so splitting the
numbers into groups and adding the partial sums gives the same answer. This is
the shape parallel streams handle well: independent elements and a clean
reduction.

### Keep order with `forEachOrdered`

```java title="Ordered.java"
import java.util.ArrayList;
import java.util.List;
import java.util.stream.IntStream;

void main() {
    List<Integer> seen = new ArrayList<>();
    IntStream.rangeClosed(1, 4).parallel().forEachOrdered(seen::add);
    IO.println(seen);
}
```

```text title="Expected output"
[1, 2, 3, 4]
```

`forEachOrdered` delivers elements in encounter order even when they were
processed in parallel. Plain `forEach` may deliver them in any order, and
adding to an `ArrayList` from several threads is not safe. Prefer a collector
or reduction over a shared container.

### Gatherers add an intermediate step without a loop

```java title="Windows.java"
import java.util.List;
import java.util.stream.Gatherers;
import java.util.stream.Stream;

void main() {
    List<List<Integer>> windows = Stream.of(1, 2, 3, 4, 5, 6, 7)
        .gather(Gatherers.windowFixed(3))
        .toList();
    IO.println("windows: " + windows);

    List<Integer> totals = Stream.of(1, 2, 3, 4)
        .gather(Gatherers.scan(() -> 0, Integer::sum))
        .toList();
    IO.println("running totals: " + totals);
}
```

```text title="Expected output"
windows: [[1, 2, 3], [4, 5, 6], [7]]
running totals: [1, 3, 6, 10]
```

`windowFixed(3)` emits each group of three; the last window is shorter when
the stream does not divide evenly. `scan` emits the running accumulation after
each element.

## Gotchas

**Parallel is not automatically faster.** Splitting, scheduling and combining
cost time. Small streams, cheap operations and I/O-bound work usually do better
sequentially. Measure before adding `parallel()`, and remember that the shared
pool has a limited number of threads.

**Shared mutable state breaks the promise.** Incrementing an outside counter
or adding to one `ArrayList` from a parallel `forEach` can lose updates or
throw. Stateful lambdas are the classic cause of "works sequentially, fails in
parallel". Use `reduce`, `collect` or `forEachOrdered` instead.

**Reductions must be associative.** `(a + b) + c` equals `a + (b + c)`, so
summation is safe; `(a - b) - c` is not `a - (b - c)`, so a parallel
`reduce(0, (a, b) -> a - b)` can change the answer. Choose an operation with an
identity and a combining function that ignores grouping.

**Order has a price.** `findAny` can finish sooner than `findFirst` on an
ordered parallel stream. `forEachOrdered`, `limit` and `skip` on ordered
pipelines may reduce the benefit of parallelism. If the order is not part of
the answer, use an unordered source or say so explicitly.

**Not every gatherer splits.** To take part in a parallel pipeline, a gatherer
must supply a combiner that merges partial states. Built-in gatherers differ in
that respect; check the API documentation before assuming a gatherer speeds up
a parallel stream. `mapConcurrent` is about bounded concurrency with virtual
threads, not about making the whole stream parallel.

**Gatherers are an intermediate operation.** They do not run until a terminal
operation, and they produce a new stream rather than a result. A pipeline that
ends at `gather(...)` does nothing, just like one that ends at `map(...)`.

## Exercises

### 1. Parallel sum

Write `PSum.java`: compute and print the sum of `1..10` using
`IntStream.rangeClosed(1, 10).parallel().sum()`.

```text title="Expected output"
55
```

### 2. Preserve delivery order

Write `POrder.java`: use `IntStream.rangeClosed(1, 4).parallel()` with
`forEachOrdered` to add values to a fresh `ArrayList`, then print the list.

```text title="Expected output"
[1, 2, 3, 4]
```

### 3. Fixed windows

Write `Win.java`: stream `List.of(1, 2, 3, 4, 5, 6, 7)`, apply
`Gatherers.windowFixed(3)`, collect with `toList()` and print the result.

```text title="Expected output"
[[1, 2, 3], [4, 5, 6], [7]]
```

### 4. Running total

Write `Scan.java`: stream `List.of(1, 2, 3, 4)`, apply
`Gatherers.scan(() -> 0, Integer::sum)` and print the collected integers.

```text title="Expected output"
[1, 3, 6, 10]
```

## Solutions

### 1.

```java title="PSum.java"
import java.util.stream.IntStream;

void main() {
    IO.println(IntStream.rangeClosed(1, 10).parallel().sum());
}
```

The sum is a clean reduction: splits can be combined with `+`.

### 2.

```java title="POrder.java"
import java.util.ArrayList;
import java.util.List;
import java.util.stream.IntStream;

void main() {
    List<Integer> seen = new ArrayList<>();
    IntStream.rangeClosed(1, 4).parallel().forEachOrdered(seen::add);
    IO.println(seen);
}
```

`forEachOrdered` keeps encounter order; plain `forEach` would not promise it.

### 3.

```java title="Win.java"
import java.util.List;
import java.util.stream.Gatherers;

void main() {
    IO.println(List.of(1, 2, 3, 4, 5, 6, 7).stream()
        .gather(Gatherers.windowFixed(3))
        .toList());
}
```

The gatherer is lazy; `toList()` is the terminal operation that runs it.

### 4.

```java title="Scan.java"
import java.util.List;
import java.util.stream.Gatherers;

void main() {
    IO.println(List.of(1, 2, 3, 4).stream()
        .gather(Gatherers.scan(() -> 0, Integer::sum))
        .toList());
}
```

`scan` starts at `0` and emits `1`, `1+2`, `1+2+3` and so on.

## References

- [`java.util.stream.Stream`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html)
- [`java.util.stream.Gatherer`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherer.html)
- [JEP 485 — Gatherers for Java Streams](https://openjdk.org/jeps/485)
- [`java.util.stream.Gatherers`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherers.html)
- [`Stream.parallel`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/BaseStream.html#parallel())
- [`Stream.forEachOrdered`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html#forEachOrdered(java.util.function.Consumer))
- [`java.util.concurrent.ForkJoinPool`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinPool.html)

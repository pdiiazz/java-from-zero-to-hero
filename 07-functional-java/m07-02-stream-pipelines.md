---
id: m07-02-stream-pipelines
module: m07-functional-java
order: 2
title: Stream pipelines
since: java-8
java_version: 25
prerequisites: [m07-01-lambdas, m06-01-collection-contracts]
minutes: 35
---

## Why it exists

A loop says *how* to process elements step by step. A **stream pipeline** says
*what* should happen to each element: keep the long ones, turn them into
numbers, add them up. The steps are connected and evaluated as one operation.

A pipeline has three parts:

1. A **source** — a collection, an array, a range of numbers or explicit values.
2. Zero or more **intermediate** operations — `filter`, `map`, `sorted`, `limit`
   and friends. They return a new stream and do no work yet.
3. Exactly one **terminal** operation — `toList`, `count`, `findFirst`, `sum`.
   It starts the work and produces a result.

This design buys laziness: a pipeline can stop early, and it can avoid building
temporary collections between steps. It also asks you to keep the steps
**mutation-free**: describe transformations, do not reach outside and change
shared state.

## Syntax

```text title="Pipeline shape"
source.stream()
      .filter(...)    // intermediate: keep or drop elements
      .map(...)       // intermediate: transform each element
      .sorted()       // intermediate: establish an order
      .toList();      // terminal: run the pipeline and collect the result
```

```java title="Sources.java"
import java.util.List;
import java.util.stream.IntStream;
import java.util.stream.Stream;

List<String> fromCollection = List.of("a", "b").stream();
Stream<String> explicit = Stream.of("a", "b", "c");
IntStream numbers = IntStream.rangeClosed(1, 5);  // 1,2,3,4,5 inclusive
```

```java title="Operations.java"
import java.util.List;
import java.util.function.Predicate;
import java.util.stream.Stream;

List<String> words = List.of("a", "bb", "ccc");
Predicate<String> longEnough = s -> s.length() > 2;

Stream<String> filtered = words.stream().filter(longEnough); // lazy
Stream<Integer> lengths = words.stream().map(String::length); // lazy
Stream<String> flattened = words.stream()
    .flatMap(word -> Stream.of(word, word.toUpperCase()));    // one-to-many

// Each terminal operation needs a fresh stream:
words.stream().filter(longEnough).toList();                  // unmodifiable List
words.stream().filter(longEnough).count();                   // long
words.stream().filter(longEnough).findFirst().orElse("none"); // String
words.stream().filter(longEnough).anyMatch(String::isEmpty); // boolean
```

Intermediate operations also include `distinct`, `skip`, `limit`, `takeWhile`,
`dropWhile` and `peek`. Terminal operations include `forEach`, `min`, `max`,
`reduce` and, on `IntStream`, `sum()` and `average()`.

## Examples

### Filter, map, then collect

```java title="Loud.java"
import java.util.List;

void main() {
    List<String> words = List.of("a", "bb", "ccc", "dddd");
    List<String> loud = words.stream()
        .filter(word -> word.length() > 1)
        .map(String::toUpperCase)
        .toList();

    IO.println(loud);
}
```

```text title="Expected output"
[BB, CCC, DDDD]
```

`filter` keeps three elements, `map` changes each one, and `toList` produces the
answer. Neither step changes `words`.

### Laziness lets a pipeline stop early

```java title="Lazy.java"
import java.util.stream.Stream;

void main() {
    String first = Stream.of("a", "bb", "ccc", "dddd")
        .peek(word -> IO.println("seen: " + word))
        .filter(word -> word.length() > 2)
        .findFirst()
        .orElse("none");

    IO.println("result: " + first);
}
```

```text title="Expected output"
seen: a
seen: bb
seen: ccc
result: ccc
```

Elements are pulled through the pipeline one at a time. Once `findFirst` has an
answer, no later element is examined. `peek` is useful here only as a window
into that process; ordinary pipelines should not depend on printing from a
step.

### A primitive stream computes without a shared accumulator

```java title="EvenSum.java"
import java.util.stream.IntStream;

void main() {
    int evenSum = IntStream.rangeClosed(1, 5)
        .filter(n -> n % 2 == 0)
        .sum();

    IO.println("even sum: " + evenSum);
}
```

```text title="Expected output"
even sum: 6
```

`IntStream` avoids boxing each number into an `Integer`. `sum()` belongs to the
pipeline; there is no `total` variable that several steps have to take turns
updating.

## Gotchas

**No terminal operation means no work.** A line ending in `filter(...)` or
`map(...)` just builds a description. Assigning it to a variable and stopping
there produces no output and no result.

**A stream can be consumed only once.** After a terminal operation, calling
another terminal operation on the same stream throws
`IllegalStateException`. Build a fresh stream from the source when you need a
second answer.

**Do not change the source while the pipeline runs.** Adding to the list you
are streaming can produce the fail-fast failure described in
`m06-04-iteration-failfast`. Treat the source as fixed for the duration of the
pipeline.

**Side effects make results hard to reason about.** Incrementing an outside
counter from `filter` or `peek` works only by accident in a sequential stream,
and it breaks under parallelism (see `m07-04-stream-parallelism`). Prefer a
terminal operation that returns the value you want.

**`toList()` returns an unmodifiable list.** Calling `add` on it throws
`UnsupportedOperationException`. To get a mutable result, use
`collect(Collectors.toCollection(ArrayList::new))`, covered in
`m07-03-collectors`.

**`map` and `flatMap` are different shapes.** Mapping a word to two strings
should use `flatMap` with a stream of those strings; plain `map` would give you
a stream of streams. Also remember that `HashSet` has no encounter order, so a
pipeline over one has no stable order unless you call `sorted`.

## Exercises

### 1. Filter and collect

Write `Three.java`: from `List.of("one", "two", "three")`, keep words longer
than three characters, map them to upper case, and print the `toList()` result.

```text title="Expected output"
[THREE]
```

### 2. Watch laziness

Write `Peek.java`: stream `List.of("a", "bb", "ccc")`, print each element from
`peek`, keep those with length greater than one, then use `findFirst()` and
`orElse("none")` and print the result.

```text title="Expected output"
seen: a
seen: bb
result: bb
```

### 3. Sum odd numbers

Write `OddSum.java`: use `IntStream.rangeClosed(1, 6)` and `filter` to sum only
the odd numbers. Print `odd sum: ` followed by the total.

```text title="Expected output"
odd sum: 9
```

### 4. Flatten pairs

Write `Pairs.java`: stream `List.of("ab", "cd")` and use `flatMap` to turn each
two-character string into two one-character strings. Print the collected list.

```text title="Expected output"
[a, b, c, d]
```

## Solutions

### 1.

```java title="Three.java"
import java.util.List;

void main() {
    List<String> longWords = List.of("one", "two", "three").stream()
        .filter(word -> word.length() > 3)
        .map(String::toUpperCase)
        .toList();
    IO.println(longWords);
}
```

The terminal `toList()` is what makes the filter and map run.

### 2.

```java title="Peek.java"
import java.util.List;

void main() {
    String first = List.of("a", "bb", "ccc").stream()
        .peek(word -> IO.println("seen: " + word))
        .filter(word -> word.length() > 1)
        .findFirst()
        .orElse("none");
    IO.println("result: " + first);
}
```

`findFirst` short-circuits: `"ccc"` is never pulled through `peek`.

### 3.

```java title="OddSum.java"
import java.util.stream.IntStream;

void main() {
    int total = IntStream.rangeClosed(1, 6)
        .filter(n -> n % 2 != 0)
        .sum();
    IO.println("odd sum: " + total);
}
```

The odd values are 1, 3 and 5, so the sum is 9.

### 4.

```java title="Pairs.java"
import java.util.List;
import java.util.stream.Stream;

void main() {
    List<String> letters = List.of("ab", "cd").stream()
        .flatMap(pair -> Stream.of(pair.substring(0, 1), pair.substring(1)))
        .toList();
    IO.println(letters);
}
```

`flatMap` replaces each element with a stream, then joins all those streams
into one.

## References

- [`java.util.stream` package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html)
- [`java.util.stream.BaseStream`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/BaseStream.html)
- [`java.util.stream.Stream`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html)
- [`java.util.stream.IntStream`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/IntStream.html)
- [`Stream.toList`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html#toList())
- [`java.util.stream.Collectors`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html)

---
id: m07-03-collectors
module: m07-functional-java
order: 3
title: Collectors
since: java-8
java_version: 25
prerequisites: [m07-02-stream-pipelines]
minutes: 30
---

## Why it exists

A terminal operation has to produce *one* answer. Sometimes that answer is a
single number (`sum`, `count`). Often it is a group of results: a list of
matching values, a map of values by category, or a formatted report.

A **collector** is a reusable recipe for building that group. It creates an
empty container, adds elements to it, merges partial containers when work is
split, and optionally transforms the final container. The JDK supplies the
recipes you need most of the time through `java.util.stream.Collectors`.

The important boundary: the collector owns its container. Your lambdas stay
mutation-free descriptions of the data. You do not push elements into a shared
list yourself.

## Syntax

```java title="Collect.java"
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

List<String> words = List.of("a", "b", "c");
List<String> values = words.stream()
    .collect(Collectors.toList());                 // a List<String>

String joined = words.stream()
    .collect(Collectors.joining(", "));            // "a, b, c"

long count = words.stream()
    .collect(Collectors.counting());               // equivalent to count()

Map<Integer, List<String>> byLength = words.stream()
    .collect(Collectors.groupingBy(String::length));

Map<Boolean, List<String>> split = words.stream()
    .collect(Collectors.partitioningBy(s -> s.length() > 2));
```

```text title="What a collector does"
supplier    make an empty container
accumulator add one element to it
combiner    merge two containers (used when work is split)
finisher    optionally turn the container into the final result
```

```java title="More recipes"
import java.util.TreeMap;
import java.util.TreeSet;
import java.util.stream.Collectors;

words.stream().collect(Collectors.toSet());                  // duplicates removed
words.stream().collect(Collectors.toCollection(TreeSet::new)); // choose the set
words.stream().collect(Collectors.summingInt(String::length)); // int
words.stream().collect(Collectors.groupingBy(
    String::length, TreeMap::new, Collectors.counting()));     // downstream
words.stream().collect(Collectors.teeing(
    Collectors.counting(), Collectors.joining(","),
    (n, text) -> n + ":" + text));                            // two results
```

A **downstream collector** reduces the values inside each group. That is how
`groupingBy` produces counts or sets per key instead of always producing lists.

`Stream.mapMulti` is a separate intermediate operation, not a collector. It
lets one element produce several values before the final `collect`.

## Examples

### Lists, sets and joined text

```java title="CollectBasics.java"
import java.util.List;
import java.util.stream.Collectors;

void main() {
    List<String> words = List.of("a", "bb", "c");
    List<String> upper = words.stream()
        .map(String::toUpperCase)
        .collect(Collectors.toList());

    String line = words.stream().collect(Collectors.joining(", ", "[", "]"));
    long size = words.stream().collect(Collectors.counting());

    IO.println("list: " + upper);
    IO.println("joined: " + line);
    IO.println("count: " + size);
}
```

```text title="Expected output"
list: [A, BB, C]
joined: [a, bb, c]
count: 3
```

`joining` takes an optional prefix and suffix, which is handy for formatting a
whole line in one step.

### Group and then reduce each group

```java title="Group.java"
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

void main() {
    List<String> words = List.of("a", "bb", "ccc", "dd");

    Map<Integer, Long> counts = words.stream()
        .collect(Collectors.groupingBy(
            String::length, TreeMap::new, Collectors.counting()));

    Map<Integer, List<String>> lists = words.stream()
        .collect(Collectors.groupingBy(String::length, TreeMap::new));

    IO.println("counts: " + counts);
    IO.println("lists: " + lists);
}
```

```text title="Expected output"
counts: {1=1, 2=2, 3=1}
lists: {1=[a], 2=[bb, dd], 3=[ccc]}
```

`TreeMap::new` fixes the order of the keys. The last argument of `groupingBy`
is the downstream recipe: `counting()` gives numbers. The two-argument form
`groupingBy(String::length, TreeMap::new)` uses `toList()` downstream.

### Two summaries at once, plus flattening

```java title="Tee.java"
import java.util.List;
import java.util.function.Consumer;
import java.util.stream.Collectors;

void main() {
    List<Integer> values = List.of(1, 2, 3, 4);
    String summary = values.stream().collect(Collectors.teeing(
        Collectors.summingInt(Integer::intValue),
        Collectors.counting(),
        (sum, count) -> "sum=" + sum + " count=" + count));
    IO.println(summary);

    List<String> letters = List.of("ab", "cd").stream()
        .mapMulti((String pair, Consumer<String> out) -> {
            out.accept(pair.substring(0, 1));
            out.accept(pair.substring(1));
        })
        .collect(Collectors.toList());
    IO.println("letters: " + letters);
}
```

```text title="Expected output"
sum=10 count=4
letters: [a, b, c, d]
```

`teeing` sends every element to both collectors, then merges their results.
`mapMulti` lets one input element emit two outputs; its `Consumer` is how you
push each output into the stream.

## Gotchas

**`Stream.toList()` and `Collectors.toList()` are not the same.** The short
form returns an unmodifiable list. `Collectors.toList()` makes no promise about
the type or mutability of its list, although it is normally mutable. Use
`toCollection(ArrayList::new)` when you need a specific mutable type.

**Duplicate keys stop `toMap`.** `Collectors.toMap(key, value)` throws
`IllegalStateException` if two elements map to the same key. Supply a merge
function, for example `(a, b) -> a + b`, when collisions are expected.

**Grouping maps have no promised order.** `groupingBy` may return any `Map`.
Pass `TreeMap::new` as the map factory when you want sorted keys, or
`LinkedHashMap::new` for insertion order of the first occurrence of each key.

**Downstream `filtering` keeps empty groups.** With
`groupingBy(key, filtering(test, toList()))`, a key whose elements all fail the
test still appears with an empty list. A stream `filter` before `groupingBy`
would drop that key entirely.

**Both sides of `teeing` see every element.** It does not split the stream in
two; it runs two independent reductions over the same elements. Keep both
collectors side-effect-free and let the merger only combine their results.

**`mapMulti` needs its consumer called.** Forgetting `out.accept(...)` silently
drops elements. It is an alternative to `flatMap` when one input produces a few
outputs without building a temporary stream. For parallel behaviour, see
`m07-04-stream-parallelism`.

## Exercises

### 1. Join and count

Write `Summary.java`: stream `List.of("red", "green", "blue")`, print the
values joined by `, ` inside square brackets and the count collected with
`Collectors.counting()`.

```text title="Expected output"
joined: [red, green, blue]
count: 3
```

### 2. Count by first letter

Write `ByLetter.java`: from `List.of("ant", "bee", "ape", "bat")`, group by
`String.charAt(0)` into a `TreeMap` with `Collectors.counting()` downstream,
and print the map.

```text title="Expected output"
{a=2, b=2}
```

### 3. Partition even and odd

Write `Split.java`: partition `List.of(1, 2, 3, 4)` with `n -> n % 2 == 0`
using `Collectors.counting()` downstream, then print the `true` and `false`
counts on separate lines.

```text title="Expected output"
even: 2
odd: 2
```

### 4. Collect two answers

Write `Both.java`: stream `List.of(2, 4, 6)` and use `Collectors.teeing` with
`summingInt(Integer::intValue)` and `counting()` to print
`sum=12 count=3`.

```text title="Expected output"
sum=12 count=3
```

## Solutions

### 1.

```java title="Summary.java"
import java.util.List;
import java.util.stream.Collectors;

void main() {
    List<String> colors = List.of("red", "green", "blue");
    IO.println("joined: " + colors.stream()
        .collect(Collectors.joining(", ", "[", "]")));
    IO.println("count: " + colors.stream()
        .collect(Collectors.counting()));
}
```

A fresh stream is started for each terminal answer; streams are one-shot.

### 2.

```java title="ByLetter.java"
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

void main() {
    Map<Character, Long> counts = List.of("ant", "bee", "ape", "bat").stream()
        .collect(Collectors.groupingBy(
            word -> word.charAt(0), TreeMap::new, Collectors.counting()));
    IO.println(counts);
}
```

`TreeMap` sorts the character keys; the downstream collector counts instead
of gathering lists.

### 3.

```java title="Split.java"
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

void main() {
    Map<Boolean, Long> counts = List.of(1, 2, 3, 4).stream()
        .collect(Collectors.partitioningBy(
            n -> n % 2 == 0, Collectors.counting()));
    IO.println("even: " + counts.get(true));
    IO.println("odd: " + counts.get(false));
}
```

`partitioningBy` always creates both keys, so reading `get(false)` is safe.

### 4.

```java title="Both.java"
import java.util.List;
import java.util.stream.Collectors;

void main() {
    String result = List.of(2, 4, 6).stream().collect(Collectors.teeing(
        Collectors.summingInt(Integer::intValue),
        Collectors.counting(),
        (sum, count) -> "sum=" + sum + " count=" + count));
    IO.println(result);
}
```

Each collector walks the same three elements; the merger formats the two
results.

## References

- [`java.util.stream.Collectors`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html)
- [`java.util.stream.Stream`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html)
- [`Collectors.groupingBy`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html#groupingBy(java.util.function.Function))
- [`Collectors.teeing`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html#teeing(java.util.stream.Collector,java.util.stream.Collector,java.util.function.BiFunction))
- [`Stream.mapMulti`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html#mapMulti(java.util.function.BiConsumer))
- [`java.util.stream.Collector`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collector.html)

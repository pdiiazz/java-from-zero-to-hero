---
id: m06-01-collection-contracts
module: m06-collections
order: 1
title: Collection contracts
since: java-1.2
java_version: 25
prerequisites: [m05-01-generics, m04-08-abstract-vs-interface]
minutes: 30
---

## Why it exists

An array has a fixed length. Real programs need groups that grow, groups that
refuse duplicates, and groups that answer "what is the value for this key?".
The **Java Collections Framework** answers with a small set of interfaces and
many implementations of them.

An interface is a **contract**: it says which operations are available and what
they mean, without saying how the work is done. Code written against `List`
works with an `ArrayList` today and a `LinkedList` tomorrow. The type parameter
`<E>` names the element type, so the compiler stops you from putting a `String`
into a `List<Integer>` (generics are covered in `m05-01-generics`).

Four questions choose the contract:

- **List** — order matters, duplicates are allowed, and elements have indexes.
- **Set** — each element appears once; membership is the main question.
- **Queue / Deque** — elements are processed in a chosen order, often first in,
  first out, or from either end.
- **Map** — a key finds a value. A map is *not* a `Collection`, but it is part of
  the same framework.

This topic covers those contracts, mutability, and the helper class
`Collections`. The concrete implementations and their costs come in
`m06-02-implementations`.

## Syntax

```text title="The collection family"
Iterable<E>          can be walked with a for-each loop
└── Collection<E>    a group of elements; adds size, add, remove, contains
    ├── List<E>      ordered; indexable; duplicates allowed
    ├── Set<E>       each element appears once
    ├── Queue<E>     a processing order (often first in, first out)
    └── Deque<E>     a queue usable from both ends

Map<K,V>             keys mapped to values; separate interface, not a Collection
```

```java title="Common operations"
List<String> names = new ArrayList<>();  // an empty, growable list
names.add("Ada");                        // append: true (the list changed)
names.get(0);                            // "Ada", by index
names.size();                            // 1

Set<String> unique = new HashSet<>();    // duplicates are ignored
unique.add("Ada");
unique.contains("Ada");                  // true

Map<String, Integer> ages = new HashMap<>();
ages.put("Ada", 36);                     // associate a key with a value
ages.get("Ada");                         // 36, or null if the key is absent
ages.getOrDefault("Grace", 0);           // 0 when the key is absent
```

Two ways to make a group up front:

```java title="Factories.java"
List<String> fixed = List.of("red", "blue");   // immutable, Java 9+
Set<String> distinct = Set.of("red", "blue");  // immutable, Java 9+
Map<String, Integer> scores = Map.of("Ada", 10, "Grace", 9);
```

`List.of`, `Set.of` and `Map.of` are **factory methods**: they build the object
and return it. The resulting collection is immutable; use `new ArrayList<>(fixed)`
when you need to change it.

Mutability comes in three flavours:

```java title="Mutability.java"
List<String> original = new ArrayList<>(List.of("red", "blue"));

List<String> view = Collections.unmodifiableList(original); // live view
List<String> copy = List.copyOf(original);                  // snapshot

original.add("green");
IO.println("view: " + view);
IO.println("copy: " + copy);
```

A view reads through to the original; a copy keeps the values it had when it
was made. Neither stops the *original* from changing.

## Examples

### A list keeps order and duplicates; a set removes them

```java title="ListAndSet.java"
List<String> names = List.of("Ada", "Grace", "Ada");
Set<String> once = new LinkedHashSet<>(names);

IO.println("list: " + names);
IO.println("set:  " + once);
IO.println("list size: " + names.size() + ", set size: " + once.size());
```

```text title="Expected output"
list: [Ada, Grace, Ada]
set:  [Ada, Grace]
list size: 3, set size: 2
```

`LinkedHashSet` keeps insertion order, so the printed order is predictable. A
plain `HashSet` would contain the same two names but would not promise an order.

### A map answers lookup questions

```java title="Lookup.java"
Map<String, Integer> scores = new HashMap<>();
scores.put("Ada", 10);
scores.put("Grace", 9);

IO.println("Ada: " + scores.get("Ada"));
IO.println("Linus: " + scores.getOrDefault("Linus", 0));
IO.println("has Grace? " + scores.containsKey("Grace"));
IO.println("size: " + scores.size());
```

```text title="Expected output"
Ada: 10
Linus: 0
has Grace? true
size: 2
```

`keySet()` also gives a `Set` view of the keys. Changing the map changes that
view, and removing a key from the view removes the entry from the map. A plain
`HashMap` does not promise an order for that view.

### A queue processes work in arrival order

```java title="QueueDemo.java"
Queue<String> tasks = new ArrayDeque<>();
tasks.offer("compile");
tasks.offer("test");
tasks.offer("package");

while (!tasks.isEmpty()) {
    IO.println("running " + tasks.poll());
}
IO.println("left: " + tasks.size());
```

```text title="Expected output"
running compile
running test
running package
left: 0
```

`offer` adds at the tail; `poll` removes from the head. A `while` loop (covered
in `m02-06-loops`) repeats until the queue is empty.

## Gotchas

**`Map` is not a `Collection`.** You cannot pass a `Map<String, Integer>` to a
method expecting `Collection<Integer>`. Use `keySet()`, `values()` or
`entrySet()` to get a collection view when you need one.

**`List.of` never changes.** Calling `add`, `set` or `remove` on it throws
`UnsupportedOperationException` (an unchecked exception, covered in
`m08-01-exceptions`). It also rejects `null` elements. Make a mutable copy first
if you need to edit the data.

**An unmodifiable view is not a copy.** `Collections.unmodifiableList(original)`
still sees every later change to `original`. Use `List.copyOf(original)` when
you want a snapshot; remember that `copyOf` also rejects `null`.

**Equality rules matter inside sets and maps.** A `HashSet` uses `equals` and
`hashCode` to decide duplication; a `HashMap` uses them for keys. If your own
class breaks the `equals`/`hashCode` contract (see `m04-04-object-contract`),
lookups silently fail. Never mutate an object after using it as a map key.

**`Collections` utilities change their argument.** `Collections.sort(list)`,
`reverse(list)` and `shuffle(list)` work in place and return `void`.
`Collections.binarySearch` requires the list to be sorted first, using the same
ordering the search uses.

**"Fast" depends on the implementation.** The contracts say *what* `get` or
`contains` does, not how long it takes. A hash-based `Set` has average constant
time lookup, while a tree-based one takes logarithmic time. The next topic
makes that trade-off concrete.

## Exercises

### 1. Grow a list from a fixed factory

Write `GrowList.java`: make `List.of("one", "two")`, copy it into an
`ArrayList`, append `"three"`, and print the list.

```text title="Expected output"
[one, two, three]
```

### 2. Keep first occurrences only

Write `Unique.java`: start from `List.of("b", "a", "b", "c", "a")` and print a
`Set` that holds each name once and keeps the order in which names first
appeared.

```text title="Expected output"
[b, a, c]
```

### 3. Look up with a default

Write `Scores.java`: put `"Ada" -> 7` and `"Grace" -> 9` in a `HashMap`, then
print the score for `"Ada"`, for `"Linus"` using a default of `0`, and whether
`"Grace"` is present.

```text title="Expected output"
Ada: 7
Linus: 0
Grace present: true
```

### 4. View versus snapshot

Write `Snapshot.java`: create `new ArrayList<>(List.of("x"))`, make both an
`Collections.unmodifiableList` view and a `List.copyOf` snapshot, add `"y"` to
the original, then print the view and the snapshot.

```text title="Expected output"
view: [x, y]
snapshot: [x]
```

## Solutions

### 1.

```java title="GrowList.java"
import java.util.ArrayList;
import java.util.List;

void main() {
    List<String> values = new ArrayList<>(List.of("one", "two"));
    values.add("three");
    IO.println(values);
}
```

`List.of` is immutable, so the copy is what makes `add` legal.

### 2.

```java title="Unique.java"
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

void main() {
    Set<String> unique = new LinkedHashSet<>(List.of("b", "a", "b", "c", "a"));
    IO.println(unique);
}
```

`LinkedHashSet` removes duplicates through `equals` while remembering the
first position of each element.

### 3.

```java title="Scores.java"
import java.util.HashMap;
import java.util.Map;

void main() {
    Map<String, Integer> scores = new HashMap<>();
    scores.put("Ada", 7);
    scores.put("Grace", 9);
    IO.println("Ada: " + scores.get("Ada"));
    IO.println("Linus: " + scores.getOrDefault("Linus", 0));
    IO.println("Grace present: " + scores.containsKey("Grace"));
}
```

`get` returns `null` for an absent key; `getOrDefault` avoids that special case.

### 4.

```java title="Snapshot.java"
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

void main() {
    List<String> original = new ArrayList<>(List.of("x"));
    List<String> view = Collections.unmodifiableList(original);
    List<String> snapshot = List.copyOf(original);

    original.add("y");
    IO.println("view: " + view);
    IO.println("snapshot: " + snapshot);
}
```

The view delegates to `original`; `List.copyOf` takes its own values at the
moment it is called.

## References

- [`java.util` package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/package-summary.html)
- [`java.util.Collection`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html)
- [`java.util.List`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html)
- [`java.util.Set`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Set.html)
- [`java.util.Map`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html)
- [`java.util.Collections`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collections.html)
- [`java.util.Queue`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Queue.html)
- [`java.util.Deque`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Deque.html)
- [`List.of`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#of(E...))
- [`List.copyOf`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#copyOf(java.util.Collection))
- [JLS §4.5.1 — Type Arguments and Wildcards](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)

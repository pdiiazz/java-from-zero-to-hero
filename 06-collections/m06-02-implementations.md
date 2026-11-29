---
id: m06-02-implementations
module: m06-collections
order: 2
title: Collection implementations
since: java-1.2
java_version: 25
prerequisites: [m06-01-collection-contracts]
minutes: 30
---

## Why it exists

`List`, `Set` and `Map` describe *what* a collection does. They do not say how
it does it. `ArrayList` and `LinkedList` both implement `List`, but one is an
array that grows and the other is a chain of linked nodes. That choice changes
how fast each operation is and how much memory it uses.

The right default is usually simple: use `ArrayList` for a general list,
`HashSet` for membership, `HashMap` for lookup by key, and `ArrayDeque` for a
queue or stack. Reach for the ordered variants — `LinkedHashSet`,
`LinkedHashMap`, `TreeSet`, `TreeMap` — when the order is part of the answer,
not just a nice extra.

Declare the variable with the interface (`List<String> names`) and instantiate
the implementation (`new ArrayList<>()`). That keeps your options open.

## Syntax

```text title="Choosing an implementation"
List:    ArrayList      array behind it; fast indexing; cheap append
         LinkedList     linked nodes; cheap insert at a known position; no indexing
Set:     HashSet        hash table; fast membership; no order promise
         LinkedHashSet  hash table + insertion order; a little more memory
         TreeSet        sorted tree; ordered, slower, needs a comparison rule
Map:     HashMap        hash table; fast lookup; no order promise
         LinkedHashMap  hash table + insertion order
         TreeMap        sorted tree; keys in sorted order
Deque:   ArrayDeque     resizable array; fast at both ends; a good queue or stack
```

The table uses two informal cost ideas. **Constant time** means the work does
not grow with the size of the collection (an average case for hash tables).
**Linear time** means every element may have to be examined; **logarithmic
time** sits between the two and grows very slowly.

```java title="Implementations.java"
import java.util.ArrayList;
import java.util.ArrayDeque;
import java.util.HashMap;
import java.util.LinkedHashSet;
import java.util.LinkedList;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.TreeMap;
import java.util.Deque;

List<String> list = new ArrayList<>();          // or new LinkedList<>()
Set<String> unique = new LinkedHashSet<>();      // keeps first-seen order
Map<String, Integer> byKey = new HashMap<>();    // or new TreeMap<>()
Deque<String> queue = new ArrayDeque<>();        // use addLast / removeFirst
```

All of them share the contracts from `m06-01-collection-contracts`; only their
strengths differ.

## Examples

### Indexed list versus linked list

```java title="Lists.java"
List<String> array = new ArrayList<>(List.of("a", "b", "c"));
array.add(1, "d");                 // insert in the middle: later elements shift
IO.println("by index: " + array.get(2));

LinkedList<String> linked = new LinkedList<>();
linked.addLast("b");
linked.addFirst("a");              // cheap: just relink the ends
IO.println("linked: " + linked);
```

```text title="Expected output"
by index: b
linked: [a, b]
```

An `ArrayList` finds index 2 immediately, but inserting at index 1 shifted the
later elements. A `LinkedList` adds at the ends cheaply, but `get(2)` walks from
an end. Use `ListIterator` when you need many edits while walking a linked list.

### Hash, insertion-order and sorted maps

```java title="Maps.java"
Map<String, Integer> hash = new HashMap<>();
Map<String, Integer> linked = new LinkedHashMap<>();
Map<String, Integer> tree = new TreeMap<>();

for (String key : List.of("c", "a", "b")) {
    hash.put(key, key.length());
    linked.put(key, key.length());
    tree.put(key, key.length());
}

IO.println("hash lookup: " + hash.get("b"));
IO.println("insertion order: " + linked.keySet());
IO.println("sorted order: " + tree.keySet());
IO.println("first key: " + ((TreeMap<String, Integer>) tree).firstKey());
```

```text title="Expected output"
hash lookup: 1
insertion order: [c, a, b]
sorted order: [a, b, c]
first key: a
```

The cast to `TreeMap` is needed because `firstKey` is not on the `Map`
interface. `HashMap` has no order promise: its keys may appear in any order, so
do not print them when a predictable answer matters. A `TreeMap` needs keys
that can be compared, as explained in `m06-03-comparable-comparator`.

### A deque as a stack and as a queue

```java title="DequeDemo.java"
Deque<String> stack = new ArrayDeque<>();
stack.push("first");
stack.push("second");              // last in, first out
IO.println("pop: " + stack.pop());

Deque<String> queue = new ArrayDeque<>();
queue.offer("first");
queue.offer("second");             // first in, first out
IO.println("poll: " + queue.poll());
IO.println("remaining: " + queue);
```

```text title="Expected output"
pop: second
poll: first
remaining: [second]
```

`push`/`pop` work at the head; `offer`/`poll` work at the tail/head pair. The
old `Stack` class is legacy; `ArrayDeque` is the usual choice for both jobs.

## Gotchas

**`ArrayList` is bad at middle edits, `LinkedList` is bad at indexing.**
Inserting or removing near the middle of an array list shifts elements (linear
time). Calling `get(i)` on a linked list walks to position `i` (linear time).
Choose by the operations your program does most.

**`HashSet` and `HashMap` need well-behaved keys.** They call `hashCode` and
`equals` (see `m04-04-object-contract`). Do not change a field that participates
in `hashCode` after putting the object in a set or using it as a map key: the
collection will no longer find it.

**The ordered variants cost something.** `LinkedHashSet` and `LinkedHashMap`
keep extra links to remember insertion order; `TreeSet` and `TreeMap` compare
on every insert and lookup. Use them only when you need the order, and prefer
`TreeMap.firstKey()`/`lastKey()` over printing an unordered `HashMap`.

**`ArrayDeque` rejects `null`.** Adding `null` throws `NullPointerException`.
It is also not the right type when you need an index; use `ArrayList`. For a
priority queue where "smallest first" matters, `PriorityQueue` is a separate
implementation of `Queue`.

**Concurrent collections are not a magic fix.** `ConcurrentHashMap` is built
for reads and writes from several threads and does not allow `null` keys or
values. A sequence such as "check, then put" is still two operations: use its
`putIfAbsent` or `compute` methods for a single atomic step. Thread safety is
covered in `m11-03-synchronization`.

**Read-only does not mean immutable.** `Collections.unmodifiableMap(map)`
blocks writes through the wrapper, but the underlying `map` can still change.
Use `Map.copyOf` for a snapshot when the contents must stay fixed.

## Exercises

### 1. Pick a list for indexing

Write `RandomAccess.java`: build an `ArrayList` from `List.of("x", "y", "z")`,
then print the element at index 2 and the size.

```text title="Expected output"
element 2: z
size: 3
```

### 2. Preserve first-seen order

Write `Tags.java`: start from
`List.of("java", "set", "java", "list", "set")` and collect the distinct tags
into a set that remembers the order of first appearance. Print it.

```text title="Expected output"
[java, set, list]
```

### 3. Use a sorted map

Write `Sorted.java`: put `"c" -> 3`, `"a" -> 1`, `"b" -> 2` into a `TreeMap`,
then print its keys and the value for `"b"`.

```text title="Expected output"
keys: [a, b, c]
value for b: 2
```

### 4. Drain a deque

Write `Drain.java`: offer `"one"`, `"two"` and `"three"` to an `ArrayDeque`,
then poll until empty and print each value on its own line with the prefix
`item: `.

```text title="Expected output"
item: one
item: two
item: three
```

## Solutions

### 1.

```java title="RandomAccess.java"
import java.util.ArrayList;
import java.util.List;

void main() {
    List<String> values = new ArrayList<>(List.of("x", "y", "z"));
    IO.println("element 2: " + values.get(2));
    IO.println("size: " + values.size());
}
```

An array-backed list makes `get(2)` a direct lookup.

### 2.

```java title="Tags.java"
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

void main() {
    Set<String> tags = new LinkedHashSet<>(
        List.of("java", "set", "java", "list", "set"));
    IO.println(tags);
}
```

`LinkedHashSet` hashes for fast membership and remembers insertion order.

### 3.

```java title="Sorted.java"
import java.util.Map;
import java.util.TreeMap;

void main() {
    Map<String, Integer> values = new TreeMap<>();
    values.put("c", 3);
    values.put("a", 1);
    values.put("b", 2);
    IO.println("keys: " + values.keySet());
    IO.println("value for b: " + values.get("b"));
}
```

`TreeMap` keeps its keys sorted, so the key view is predictable.

### 4.

```java title="Drain.java"
import java.util.ArrayDeque;
import java.util.Deque;

void main() {
    Deque<String> queue = new ArrayDeque<>();
    queue.offer("one");
    queue.offer("two");
    queue.offer("three");
    while (!queue.isEmpty()) {
        IO.println("item: " + queue.poll());
    }
}
```

`poll` removes from the head, giving first-in, first-out order.

## References

- [`java.util.ArrayList`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html)
- [`java.util.LinkedList`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedList.html)
- [`java.util.HashSet`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html)
- [`java.util.LinkedHashSet`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashSet.html)
- [`java.util.TreeSet`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html)
- [`java.util.HashMap`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html)
- [`java.util.LinkedHashMap`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashMap.html)
- [`java.util.TreeMap`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html)
- [`java.util.ArrayDeque`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)
- [`java.util.concurrent.ConcurrentHashMap`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)
- [`java.util.PriorityQueue`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html)
- [`java.util.Comparator`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html)

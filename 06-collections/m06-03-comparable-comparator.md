---
id: m06-03-comparable-comparator
module: m06-collections
order: 3
title: Comparable and Comparator
since: java-1.2
java_version: 25
prerequisites: [m04-04-object-contract, m06-01-collection-contracts]
minutes: 25
---

## Why it exists

A `Set` asks "is this element already here?" A sorted collection asks a
different question: "does this element come before or after that one?" Java has
two ways to answer.

`Comparable` is for a type with one obvious natural order. A `String` sorts
alphabetically; an `Integer` sorts by number. The class itself defines the rule
by implementing `compareTo`.

`Comparator` is for an *external* rule, or when a class has several possible
orders. You can sort people by age in one place and by name in another without
changing the `Person` class. Sorted collections such as `TreeSet` and `TreeMap`
use one of these rules to decide both order and identity.

## Syntax

```java title="Comparable.java"
final class Task implements Comparable<Task> {
    private final int priority;
    private final String label;

    Task(int priority, String label) {
        this.priority = priority;
        this.label = label;
    }

    @Override
    public int compareTo(Task other) {
        int byPriority = Integer.compare(this.priority, other.priority);
        return byPriority != 0 ? byPriority : this.label.compareTo(other.label);
    }

    int priority() { return priority; }
    String label() { return label; }

    @Override
    public String toString() { return priority + ":" + label; }
}
```

`compareTo` returns a negative number when `this` comes first, zero when the
two are equal in ordering, and a positive number when `this` comes second. Use
`Integer.compare(a, b)` rather than `a - b`: subtraction can overflow.

```java title="Comparator.java"
import java.util.Comparator;

Comparator<String> byLength = Comparator.comparing(String::length);
Comparator<String> byLengthThenText = byLength.thenComparing(Comparator.naturalOrder());
Comparator<String> longestFirst = byLength.reversed();
```

`String::length` is a method reference — a short way to pass a method as a
function value (covered in `m07-01-lambdas`). `thenComparing` adds a tie-breaker;
`reversed()` reverses the *whole* chain built so far.

```java title="UsingTheRules.java"
import java.util.Collections;
import java.util.TreeSet;

List<Task> tasks = new ArrayList<>();
Collections.sort(tasks);                    // uses compareTo
tasks.sort(Comparator.comparing(Task::toString)); // uses a Comparator

Set<String> names = new TreeSet<>(String.CASE_INSENSITIVE_ORDER);
```

`Collections.sort(list)` and `list.sort(comparator)` both change the list in
place. Pass `null` to `list.sort` to use natural ordering.

## Examples

### Natural ordering puts tasks in a predictable sequence

```java title="NaturalOrder.java"
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

void main() {
    List<Task> tasks = new ArrayList<>(List.of(
        new Task(2, "test"), new Task(1, "design"), new Task(2, "build")));
    Collections.sort(tasks);
    IO.println(tasks);
}
```

```text title="Expected output"
[1:design, 2:build, 2:test]
```

Lower priority numbers come first; `label` breaks ties, so the two priority-2
tasks appear as `build` then `test`.

### A comparator supplies a different order

```java title="ChainedComparator.java"
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

void main() {
    List<Task> tasks = new ArrayList<>(List.of(
        new Task(2, "test"), new Task(1, "design"), new Task(2, "build")));

    Comparator<Task> byLabel = Comparator.comparing(Task::label);
    tasks.sort(byLabel);
    IO.println("by label: " + tasks);

    tasks.sort(byLabel.reversed());
    IO.println("reversed: " + tasks);
}
```

```text title="Expected output"
by label: [2:build, 1:design, 2:test]
reversed: [2:test, 1:design, 2:build]
```

The `Task` class did not change. That is the point of a `Comparator`: one type,
many orders. `Task::label` reads the private field through the `label()`
accessor declared in the class.

### A sorted set uses the rule for identity too

```java title="CaseInsensitive.java"
import java.util.List;
import java.util.Set;
import java.util.TreeSet;

void main() {
    Set<String> names = new TreeSet<>(String.CASE_INSENSITIVE_ORDER);
    names.addAll(List.of("ada", "Grace", "Ada"));
    IO.println("size: " + names.size());
    IO.println("names: " + names);
}
```

```text title="Expected output"
size: 2
names: [ada, Grace]
```

`TreeSet` treats `"ada"` and `"Ada"` as the same element because the comparator
returns zero for them. The first one added is kept.

## Gotchas

**`compareTo` is a three-way answer, not a boolean.** It must be negative, zero
or positive. Returning `true`/`false` will not compile, and returning only `0`
or `1` breaks the sorting algorithms that rely on "comes before".

**Ordering should agree with `equals`.** For a sorted set or map, two objects
that compare as zero are treated as the same key. If `equals` says they differ
but `compareTo` says zero, one silently disappears. Compare the same fields in
both; see `m04-04-object-contract` for the `equals`/`hashCode` rules.

**Subtraction is not a safe shortcut.** `a - b` can overflow for large integers
and give the wrong sign. `Integer.compare(a, b)`, `Double.compare(a, b)` and
`Comparator.comparingInt` handle the edge cases for you.

**`reversed()` changes everything before it.** In
`Comparator.comparing(Task::priority).thenComparing(Task::label).reversed()`,
both the priority and the label run backwards. To reverse only the tie-breaker,
write `thenComparing(Comparator.reverseOrder())` on that step instead.

**Sorted collections dislike `null`.** A `TreeMap` rejects a `null` key, and a
`TreeSet` cannot compare a `null` element with an ordinary comparator. Use
`Comparator.nullsFirst(...)` or `nullsLast(...)` if `null` must be supported.

**The comparator must match the data already in the collection.** Sorting a
list with one rule and then calling `Collections.binarySearch` with another
gives an arbitrary answer. Keep the rule in one variable and reuse it.

## Exercises

### 1. Give a class a natural order

Write `Item.java` with a `String name`, a constructor, `compareTo` by name, and
a `toString` returning the name. Sort a mutable list built from
`List.of(new Item("z"), new Item("a"))` and print it.

```text title="Expected output"
[a, z]
```

### 2. Chain two keys

Write `ByLength.java`: sort the words `List.of("bb", "a", "cc", "ddd")` first
by length, then alphabetically, and print the result.

```text title="Expected output"
[a, bb, cc, ddd]
```

### 3. Compare without case

Write `CaseSet.java`: add `"Banana"`, `"apple"` and `"APPLE"` to a `TreeSet`
using `String.CASE_INSENSITIVE_ORDER`, then print its size and contents.

```text title="Expected output"
size: 2
[Banana, apple]
```

### 4. Find the largest element

Write `Longest.java`: use `Collections.max` with a comparator based on
`String::length` to find the longest of `"a"`, `"ccc"`, `"bb"`, and print it.

```text title="Expected output"
ccc
```

## Solutions

### 1.

```java title="Item.java"
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

final class Item implements Comparable<Item> {
    private final String name;

    Item(String name) { this.name = name; }

    @Override
    public int compareTo(Item other) { return name.compareTo(other.name); }

    @Override
    public String toString() { return name; }
}

void main() {
    List<Item> items = new ArrayList<>(List.of(new Item("z"), new Item("a")));
    Collections.sort(items);
    IO.println(items);
}
```

`String.compareTo` already gives the alphabetical order, so the class simply
delegates to it.

### 2.

```java title="ByLength.java"
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

void main() {
    List<String> words = new ArrayList<>(List.of("bb", "a", "cc", "ddd"));
    Comparator<String> rule = Comparator.comparing(String::length)
        .thenComparing(Comparator.naturalOrder());
    words.sort(rule);
    IO.println(words);
}
```

`thenComparing` only runs when the lengths are equal.

### 3.

```java title="CaseSet.java"
import java.util.Set;
import java.util.TreeSet;

void main() {
    Set<String> names = new TreeSet<>(String.CASE_INSENSITIVE_ORDER);
    names.add("Banana");
    names.add("apple");
    names.add("APPLE");
    IO.println("size: " + names.size());
    IO.println(names);
}
```

"apple" and "APPLE" compare as zero, so the second add is ignored.

### 4.

```java title="Longest.java"
import java.util.Collections;
import java.util.Comparator;
import java.util.List;

void main() {
    String longest = Collections.max(
        List.of("a", "ccc", "bb"), Comparator.comparing(String::length));
    IO.println(longest);
}
```

`Collections.max` walks once, keeping the greatest element under the given
comparator.

## References

- [`java.lang.Comparable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Comparable.html)
- [`java.util.Comparator`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html)
- [`java.util.Collections.sort`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collections.html#sort(java.util.List))
- [`java.util.List.sort`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#sort(java.util.Comparator))
- [`java.util.TreeSet`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html)
- [`java.util.TreeMap`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html)
- [`Integer.compare`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#compare(int,int))

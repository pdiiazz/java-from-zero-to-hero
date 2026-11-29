---
id: m06-04-iteration-failfast
module: m06-collections
order: 4
title: Iteration and fail-fast behavior
since: java-1.2
java_version: 25
prerequisites: [m06-01-collection-contracts, m08-01-exceptions]
minutes: 25
---

## Why it exists

The for-each loop is convenient, but it hides a small helper: an **iterator**.
Understanding that helper explains a common surprise — why removing an element
from a list *while* walking over it can fail.

Most JDK collections are **fail-fast**. Their iterators notice that the
collection was structurally changed after the iterator was created, and throw
`ConcurrentModificationException` rather than continue with corrupt state. It
is a best-effort bug detector, not a concurrency tool. The exception is
unchecked; see `m08-01-exceptions` for what that means and how `try`/`catch`
works.

There are three good answers when you need to remove during a walk: use
`Iterator.remove()`, use `removeIf`, or walk a copy and edit the original.

## Syntax

```java title="IteratorDemo.java"
import java.util.Iterator;

List<String> names = new ArrayList<>(List.of("a", "b", "c"));
Iterator<String> it = names.iterator();

while (it.hasNext()) {       // is there another element?
    String name = it.next();  // move forward and return that element
    if (name.equals("b")) {
        it.remove();          // remove through the iterator, safely
    }
}
```

A for-each loop uses the same machinery behind the scenes:

```java title="ForEach.java"
List<String> names = new ArrayList<>(List.of("a", "b", "c"));
for (String name : names) {  // equivalent to hasNext()/next() in a loop
    IO.println(name);
}
```

`Iterator` has three core methods: `hasNext()`, `next()` and `remove()`.
`ListIterator` extends it for lists, adding backward movement, `set` and
index-aware operations. `Spliterator` is a different interface built for
splitting work into chunks; parallel streams (covered in
`m07-04-stream-parallelism`) use it.

```text title="Fail-fast in one sentence"
Iterator created -> collection records its modification count -> iterator checks
that count on each next() -> mismatch means ConcurrentModificationException
```

## Examples

### Remove through the iterator

```java title="SafeRemove.java"
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

void main() {
    List<String> names = new ArrayList<>(List.of("a", "b", "c", "d"));
    Iterator<String> it = names.iterator();
    while (it.hasNext()) {
        String name = it.next();
        if (name.equals("b") || name.equals("d")) {
            it.remove();
        }
    }
    IO.println(names);
}
```

```text title="Expected output"
[a, c]
```

The iterator updates its own position and the collection's modification count
together, so no mismatch is detected.

### Remove directly and watch it fail

```java title="FailFast.java"
import java.util.ArrayList;
import java.util.ConcurrentModificationException;
import java.util.List;

void main() {
    List<String> names = new ArrayList<>(List.of("a", "b", "c", "d"));
    try {
        for (String name : names) {
            if (name.equals("b")) {
                names.remove("b");   // structural change outside the iterator
            }
        }
    } catch (ConcurrentModificationException e) {
        IO.println(e.getClass().getSimpleName());
    }
    IO.println("names: " + names);
}
```

```text title="Expected output"
ConcurrentModificationException
names: [a, c, d]
```

The element is removed before the check, but the next `next()` call sees that
the collection changed behind the iterator's back and throws.

### Walk a copy when the original must change

```java title="CopyWalk.java"
import java.util.ArrayList;
import java.util.List;

void main() {
    List<String> original = new ArrayList<>(List.of("keep", "drop", "keep"));
    List<String> copy = new ArrayList<>(original);

    for (String name : copy) {
        if (name.equals("drop")) {
            original.remove(name);   // safe: we are iterating over copy
        }
    }
    IO.println("copy: " + copy);
    IO.println("original: " + original);
}
```

```text title="Expected output"
copy: [keep, drop, keep]
original: [keep, keep]
```

This costs a second list, but the rule is easy to remember: do not change the
collection you are iterating. `removeIf(predicate)` does the same job in one
call; it takes a small function value (a lambda, covered in
`m07-01-lambdas`).

## Gotchas

**Fail-fast is best-effort, not guaranteed.** The exception is thrown when the
check detects a change, usually on `next()`. Some changes are missed, so never
use it as a synchronization mechanism. Its purpose is to turn a silent bug into
a loud one.

**"Concurrent" does not mean "from another thread".** A single thread that
changes a list through a different reference can trigger the same exception.
The name describes the possibility of concurrent change, not a requirement.

**`Iterator.remove()` has a strict position rule.** You may call it only once
immediately after `next()`. Calling it before `next()`, twice in a row, or after
`hasNext()` alone throws `IllegalStateException` (an unchecked exception,
covered in `m08-01-exceptions`).

**Replacing a value is not always a structural change.** `ListIterator.set`
changes an element without changing the size, so fail-fast iterators do not
object. Adding or removing elements is what invalidates a walk.

**Some collections do not fail fast.** Iterators over `ConcurrentHashMap` and
`CopyOnWriteArrayList` are *weakly consistent*: they may or may not see a
change made during iteration, but they do not throw this exception. They are
built for concurrent use, covered in `m11-03-synchronization` and
`m11-04-executors`.

**Streams add one more rule.** A stream pipeline reads its source while it is
being evaluated. Changing the source collection before the terminal operation
runs can fail in the same way; see `m07-02-stream-pipelines` for why pipelines
are designed around mutation-free steps.

## Exercises

### 1. Remove with the iterator

Write `DropSkip.java`: start with
`List.of("ok", "skip", "ok", "skip")`, use an `Iterator` to remove every
`"skip"`, and print the list.

```text title="Expected output"
[ok, ok]
```

### 2. Predict and catch the failure

Write `Predict.java`: iterate a mutable `ArrayList` of `"a", "b", "c", "d"`
with a for-each loop, call `names.remove("b")` inside the loop, catch
`ConcurrentModificationException`, print its simple class name and then print
the final list.

```text title="Expected output"
ConcurrentModificationException
final: [a, c, d]
```

### 3. Iterate a copy

Write `FromCopy.java`: make a mutable list of `"on", "off", "on"`, iterate a
copy and remove `"off"` from the original, then print both lists.

```text title="Expected output"
copy: [on, off, on]
original: [on, on]
```

### 4. Count without changing anything

Write `Count.java`: make a mutable list of `"x", "y", "x", "z"`, use
`hasNext()`/`next()` to count how many elements equal `"x"`, and print the
count.

```text title="Expected output"
x count: 2
```

## Solutions

### 1.

```java title="DropSkip.java"
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

void main() {
    List<String> values = new ArrayList<>(List.of("ok", "skip", "ok", "skip"));
    Iterator<String> it = values.iterator();
    while (it.hasNext()) {
        if (it.next().equals("skip")) {
            it.remove();
        }
    }
    IO.println(values);
}
```

Removing through the iterator keeps the modification count in step.

### 2.

```java title="Predict.java"
import java.util.ArrayList;
import java.util.ConcurrentModificationException;
import java.util.List;

void main() {
    List<String> names = new ArrayList<>(List.of("a", "b", "c", "d"));
    try {
        for (String name : names) {
            if (name.equals("b")) {
                names.remove("b");
            }
        }
    } catch (ConcurrentModificationException e) {
        IO.println(e.getClass().getSimpleName());
    }
    IO.println("final: " + names);
}
```

The removal succeeds; the *next* iterator step throws, and the catch block
reports it.

### 3.

```java title="FromCopy.java"
import java.util.ArrayList;
import java.util.List;

void main() {
    List<String> original = new ArrayList<>(List.of("on", "off", "on"));
    List<String> copy = new ArrayList<>(original);
    for (String value : copy) {
        if (value.equals("off")) {
            original.remove(value);
        }
    }
    IO.println("copy: " + copy);
    IO.println("original: " + original);
}
```

The iterator belongs to `copy`, so modifying `original` cannot invalidate it.

### 4.

```java title="Count.java"
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

void main() {
    List<String> values = new ArrayList<>(List.of("x", "y", "x", "z"));
    Iterator<String> it = values.iterator();
    int count = 0;
    while (it.hasNext()) {
        if (it.next().equals("x")) {
            count++;
        }
    }
    IO.println("x count: " + count);
}
```

A read-only walk has no modification-count mismatch, so no exception is thrown.

## References

- [`java.lang.Iterable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Iterable.html)
- [`java.util.Iterator`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Iterator.html)
- [`java.util.Spliterator`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Spliterator.html)
- [`java.util.ConcurrentModificationException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ConcurrentModificationException.html)
- [`java.util.ListIterator`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ListIterator.html)
- [`Collection.removeIf`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html#removeIf(java.util.function.Predicate))
- [`java.util.concurrent.CopyOnWriteArrayList`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html)
- [JLS §14.14.2 — The Enhanced `for` Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)

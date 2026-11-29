---
id: m05-03-erasure
module: m05-type-system
order: 3
title: Type erasure
since: java-5
java_version: 25
prerequisites: [m05-01-generics]
minutes: 25
---

## Why it exists

Generics are checked by the compiler. The JVM does not create a new class for
every type argument: there is one `Box` class, not a `Box<String>` class and a
separate `Box<Integer>` class. The compiler removes the type arguments,
replaces a type parameter with its bound, and inserts casts where the source
needs them. That is **type erasure**.

This explains why generics work with older libraries, why some code is
forbidden, and why "unchecked" warnings matter. Wildcards (`m05-02-wildcards`)
are erased too: they are compile-time promises about a reference.

## Syntax

A type parameter with no bound becomes `Object`; one with a bound becomes that
bound:

```java title="Box.java"
class Box<T> {
    private T value;                 // erased to Object
    T get() { return value; }         // erased to Object get()
}
```

```java title="Metric.java"
class Metric<T extends Number> {
    private T value;                 // erased to Number
    double doubleValue() { return value.doubleValue(); }
}
```

At `String s = box.get();`, the compiler emits a checkcast to `String` after the call, so a broken promise fails at run time.

## Examples

### Two type arguments, one runtime class

```java title="SameClassDemo.java"
class Box<T> {
    private final T value;
    Box(T value) { this.value = value; }
}

class SameClassDemo {
    public static void main(String[] args) {
        Box<String> words = new Box<>("hi");
        Box<Integer> numbers = new Box<>(7);
        System.out.println("same class: "
                + (words.getClass() == numbers.getClass()));
        System.out.println("class name: " + words.getClass().getSimpleName());
    }
}
```

```text title="Expected output"
same class: true
class name: Box
```

Both variables refer to objects of the one erased `Box` class.

### The cast the compiler inserts

A **raw type** (a generic class used without type arguments) bypasses checks.
The compiler warns, and the inserted cast fails when the value is read.

```java title="CastDemo.java"
class Box<T> {
    private T value;
    Box(T value) { this.value = value; }
    void set(T value) { this.value = value; }
    T get() { return value; }
}

class CastDemo {
    public static void main(String[] args) {
        Box<String> words = new Box<>("hi");
        Box raw = words;              // unchecked warning
        raw.set(42);                  // set(Object) after erasure
        String value = words.get();   // inserted cast fails
        System.out.println(value);
    }
}
```

```text title="Expected output (abridged)"
Exception in thread "main" java.lang.ClassCastException:
class java.lang.Integer cannot be cast to class java.lang.String
```

Failure occurs at `words.get()`, not at `raw.set`. Exception handling is in
`m08-01-exceptions`.

### Why some expressions are illegal

Since `T` is gone at run time, the compiler cannot create or test against it:

```java title="Illegal.java"
class Illegal<T> {
    T make() {
        return new T();          // error: cannot instantiate type variable T
    }

    boolean check(Object value) {
        return value instanceof T;   // error: T is not a runtime type
    }
}
```

```text title="Compiler diagnostic (abridged)"
error: unexpected type
  required: class
  found:    type parameter T
error: Object cannot be safely cast to T
```

A `Class<T>` token passed to the constructor, or a check against a concrete
type such as `instanceof Box<?>`, works.

## Gotchas

**Type arguments cannot distinguish overloads.** `void print(Box<String>)`
and `void print(Box<Integer>)` both erase to `print(Box)`, so declaring both
is a name-clash error.

**`instanceof T` and `new T[10]` are impossible.** Use a concrete type,
`instanceof Box<?>`, or a standard collection (`m06-01-collection-contracts`).

**Raw types trade safety for warnings.** Writing `Box raw` disables checks and produces an `unchecked` warning.

**Reflection cannot recover a runtime type argument.** An object knows its
class is `Box`; it does not know it was written as `Box<String>`. Reflection
(`m05-05-reflection`) can read declared signature information, not the
argument stored in one object.

## Exercises

### 1. Compare runtime classes

Write `class Box<T>` with a constructor and `get()`. Create a `Box<String>`
and a `Box<Integer>`, print whether their classes are the same object, then
print the simple class name.

```text title="Expected output"
same class: true
Box
```

### 2. Accept either box

Write `static void show(Box<?> box)` printing the box's value. Call it with a
`Box<String>` holding `"hi"` and a `Box<Integer>` holding `7`.

```text title="Expected output"
value: hi
value: 7
```

### 3. Bound the erasure

Write `class Metric<T extends Number>` with a constructor and `double value()`
returning `value.doubleValue()`. Print the value of a `Metric<Integer>` built
from `7`.

```text title="Expected output"
value: 7.0
```

## Solutions

### 1.

```java title="SameSolution.java"
class Box<T> {
    private final T value;
    Box(T value) { this.value = value; }
    T get() { return value; }
}

class SameSolution {
    public static void main(String[] args) {
        Box<String> a = new Box<>("hi");
        Box<Integer> b = new Box<>(7);
        System.out.println("same class: " + (a.getClass() == b.getClass()));
        System.out.println(a.getClass().getSimpleName());
    }
}
```

Both objects came from the one erased `Box` class.

### 2.

```java title="ShowSolution.java"
class Box<T> {
    private final T value;
    Box(T value) { this.value = value; }
    T get() { return value; }
}

class ShowSolution {
    static void show(Box<?> box) {
        System.out.println("value: " + box.get());
    }

    public static void main(String[] args) {
        show(new Box<>("hi"));
        show(new Box<>(7));
    }
}
```

The wildcard allows one method to read from both boxes.

### 3.

```java title="MetricDemo.java"
class Metric<T extends Number> {
    private final T value;
    Metric(T value) { this.value = value; }
    double value() { return value.doubleValue(); }
}

class MetricDemo {
    public static void main(String[] args) {
        System.out.println("value: " + new Metric<Integer>(7).value());
    }
}
```

Erasure replaces `T` with `Number`, whose `doubleValue()` is safe to call.

## References

- [JLS §4.6 — Type Erasure](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)
- [`java.lang.SafeVarargs`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/SafeVarargs.html)
- [`java.util.List`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html)
- [JLS §4.7 — Erased Signatures](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)
- [`java.lang.ClassCastException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ClassCastException.html)

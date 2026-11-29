---
id: m05-01-generics
module: m05-type-system
order: 1
title: Generic types and methods
since: java-5
java_version: 25
prerequisites: [m04-01-classes-constructors, m04-05-inheritance-super]
minutes: 25
---

## Why it exists

A container written for `Object` can hold anything, but reading a value back
needs a cast that fails only at run time. Writing a separate class for every
element type would be safe but ridiculous. Generics give one class a **type
parameter** that the caller fills in:

```java title="Concept.java"
Box<String> words = new Box<>("hello");   // this box holds String values
String word = words.get();                 // no cast needed
```

The compiler checks every use against `String` before the program runs. At
run time the argument is erased, as explained in `m05-03-erasure`. Collections
such as `List` (`m06-01-collection-contracts`) use the same idea.

## Syntax

Type parameters go in angle brackets after the class name; `T` means "type":

```java title="Box.java"
class Box<T> {
    private T value;
    Box(T value) { this.value = value; }
    void set(T value) { this.value = value; }
    T get() { return value; }
}
```

```java title="UseBox.java"
Box<String> words = new Box<>("hello");
words.set("world");
String word = words.get();

Box<Integer> count = new Box<>(7);       // Integer, not int
int number = count.get();
```

The empty brackets in `new Box<>()` are the **diamond**: the compiler reads
the type from the variable on the left. `Integer` is the object wrapper for
`int` (`m02-04-conversions`).

Methods may be generic on their own, with the parameter before the return
type. A **bound** restricts which types are allowed:

```java title="Methods.java"
static <T> T last(T a, T b) { return b; }

static <T extends Number> double twice(T value) {
    return value.doubleValue() * 2;
}
```

`T extends Number` means `Number` or a subclass, so `doubleValue()` is
available. Several parameters are separated by commas: `class Pair<K, V>`.

## Examples

### One class, two element types

```java title="BoxDemo.java"
class Box<T> {
    private final T value;
    Box(T value) { this.value = value; }
    T get() { return value; }
}

class BoxDemo {
    public static void main(String[] args) {
        Box<String> word = new Box<>("hello");
        Box<Integer> count = new Box<>(7);
        System.out.println("word: " + word.get());
        System.out.println("count: " + count.get());
    }
}
```

```text title="Expected output"
word: hello
count: 7
```

The same body serves both types; `String s = count.get()` would not compile.

### A generic method infers its type

```java title="LastDemo.java"
class LastDemo {
    static <T> T last(T first, T second) { return second; }

    public static void main(String[] args) {
        System.out.println("last: " + last("alpha", "beta"));
        System.out.println("last: " + last(1, 2));
    }
}
```

```text title="Expected output"
last: beta
last: 2
```

The compiler infers `T` from the arguments; writing
`LastDemo.<String>last("alpha", "beta")` is legal but unnecessary.

### A bound gives access to shared methods

```java title="NumberDemo.java"
class NumberDemo {
    static <T extends Number> double twice(T value) {
        return value.doubleValue() * 2;
    }

    public static void main(String[] args) {
        System.out.println("twice: " + twice(4.25));
        System.out.println("twice: " + twice(7));
    }
}
```

```text title="Expected output"
twice: 8.5
twice: 14.0
```

Both `Double` and `Integer` extend `Number`; a `String` is rejected at compile
time.

## Gotchas

**Primitive types cannot be type arguments.** `Box<int>` is a syntax error;
write `Box<Integer>`. The compiler unboxes where an `int` is needed.

**Static members cannot use a class's type parameter.** In `class Box<T>`,
`static T shared;` does not compile. A static method may declare its own
parameter: `static <U> U identity(U value)`.

**`Box<String>` is not a subtype of `Box<Object>`.** Otherwise someone could
put an `Object` into a box that promises to hold strings. Use wildcards
(`m05-02-wildcards`) when a method must accept several element types.

**You cannot write `new T()` or `new T[10]`.** The runtime does not know what
`T` is (`m05-03-erasure`); pass a `Class<T>` token or use a collection.

## Exercises

### 1. Store one typed value

Write `class Crate<T>` with a constructor taking `T` and a method `T item()`.
Create a `Crate<String>` holding `"book"` and print its item.

```text title="Expected output"
item: book
```

### 2. Write a generic method

Write `static <T> T last(T[] values)` returning the final array element. Call
it with `new Integer[] { 3, 6, 9 }` and print `last: ` plus the result.

```text title="Expected output"
last: 9
```

### 3. Bound a type parameter

Write `static <T extends Number> int whole(T value)` returning
`value.intValue()`. Print the result for `7.5`.

```text title="Expected output"
whole: 7
```

## Solutions

### 1.

```java title="CrateDemo.java"
class Crate<T> {
    private final T value;
    Crate(T value) { this.value = value; }
    T item() { return value; }
}

class CrateDemo {
    public static void main(String[] args) {
        Crate<String> crate = new Crate<>("book");
        System.out.println("item: " + crate.item());
    }
}
```

The diamond takes `String` from the variable type, so `item()` needs no cast.

### 2.

```java title="LastSolution.java"
class LastSolution {
    static <T> T last(T[] values) {
        return values[values.length - 1];
    }

    public static void main(String[] args) {
        System.out.println("last: " + last(new Integer[] { 3, 6, 9 }));
    }
}
```

Arrays are covered in `m02-07-arrays`; `T[]` is allowed as a parameter even
though `new T[...]` is not.

### 3.

```java title="WholeDemo.java"
class WholeDemo {
    static <T extends Number> int whole(T value) {
        return value.intValue();
    }

    public static void main(String[] args) {
        System.out.println("whole: " + whole(7.5));
    }
}
```

The bound guarantees `intValue()`; converting a `double` to `int` discards the
fractional part.

## References

- [JLS §4.5 — Parameterized Types](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)
- [JLS §8.1.2 — Generic Classes and Type Parameters](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [`java.util.List`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html)
- [JLS §8.4.4 — Generic Methods](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [JLS §4.9 — Intersection Types](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)

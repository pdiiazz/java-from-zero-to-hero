---
id: m05-02-wildcards
module: m05-type-system
order: 2
title: Wildcards and variance
since: java-5
java_version: 25
prerequisites: [m05-01-generics]
minutes: 25
---

## Why it exists

`Box<String>` is not a subtype of `Box<Object>`: otherwise someone could put
an `Object` into a box that promises to hold only strings. That rule is safe,
but a method that merely *reads* a number from any numeric box should accept
`Box<Integer>`, `Box<Double>` and `Box<Long>` without caring which it gets.

A **wildcard** is a type argument that says "some type, but I will not name
it". The three forms describe different flexibility:

- `? extends Number` — some unknown subtype of `Number`: good for **reading**.
- `? super Integer` — `Integer` or a supertype: good for **writing**.
- `?` — some unknown type: read as `Object`, write nothing but `null`.

The rule is shortened to **PECS**: producer `extends`, consumer `super`. A
container that produces values for your method uses `extends`; one that
consumes values you supply uses `super`.

## Syntax

Assume `Box<T>` has `T get()` and `void set(T value)` as in `m05-01-generics`:

```java title="Forms.java"
Box<?> unknown;                  // element type unknown
Box<? extends Number> source;    // source.get() is a Number
Box<? super Integer> sink;       // sink.set(7) is allowed

Number n = source.get();         // OK
// source.set(7);                // error: source might be Box<Double>

sink.set(7);                     // OK
Object o = sink.get();           // only Object is guaranteed
```

Wildcards appear in declarations and parameters, not in `new Box<?>()` or in
an `extends` clause.

## Examples

### A producer of numbers

```java title="ReadDemo.java"
class Crate<T> {
    private final T value;
    Crate(T value) { this.value = value; }
    T get() { return value; }
}

class ReadDemo {
    static double read(Crate<? extends Number> crate) {
        return crate.get().doubleValue();
    }

    public static void main(String[] args) {
        System.out.println("integer: " + read(new Crate<Integer>(3)));
        System.out.println("double: " + read(new Crate<Double>(4.5)));
    }
}
```

```bash title="Shell"
javac -d out ReadDemo.java
java -cp out ReadDemo
```

```text title="Expected output"
integer: 3.0
double: 4.5
```

One method accepts two type arguments; inside it the value is known to be a
`Number`, which is all the method needs.

### A consumer of values

```java title="WriteDemo.java"
class Crate<T> {
    private T value;
    Crate(T value) { this.value = value; }
    void set(T value) { this.value = value; }
    T get() { return value; }
}

class WriteDemo {
    static void write(Crate<? super Integer> crate, int value) {
        crate.set(value);
    }

    public static void main(String[] args) {
        Crate<Number> numbers = new Crate<>(0);
        write(numbers, 7);
        System.out.println("numbers: " + numbers.get());
    }
}
```

```text title="Expected output"
numbers: 7
```

A `Crate<Number>` can hold an `Integer`; reading through the wildcard
parameter would only promise `Object`, so the method does not try.

## Gotchas

**`Box<?>` is not `Box<Object>`.** The first means "some specific but unknown
type"; the second means "exactly `Object`". A `Box<String>` fits the first,
not the second.

**`extends` means read, not write.** In `Crate<? extends Number>`, the
compiler does not know whether the real type is `Integer` or `Double`, so
`crate.set(7)` is rejected. Even `crate.set(crate.get())` fails: the uses have
separate captures.

**`super` gives a weak read type.** With `Crate<? super Integer>`, writing an
`Integer` is safe, but `get()` is only known to be an `Object`.

**No wildcard in construction or inheritance.** `new Box<?>()` and
`class MyBox extends Box<?>` are errors. Use a concrete type argument, or the
diamond with a target type.

## Exercises

### 1. Read through extends

Write `class Crate<T>` with a constructor and `T get()`. Write
`static double valueOf(Crate<? extends Number>)` returning
`crate.get().doubleValue()`. Print the result for `new Crate<Integer>(3)`.

```text title="Expected output"
double: 3.0
```

### 2. Write through super

Using `Crate<T>` with `void set(T)`, write `static void store(Crate<? super
String>)` calling `crate.set("hi")`. Call it with a `Crate<Object>` and print
that crate's value.

```text title="Expected output"
stored: hi
```

### 3. Keep the guarantee local

Declare `Crate<? extends Number> source = new Crate<Integer>(5);` and print
`source.get().doubleValue()`. The concrete type stays private to the right
side.

```text title="Expected output"
5.0
```

## Solutions

### 1.

```java title="ReadSolution.java"
class Crate<T> {
    private final T value;
    Crate(T value) { this.value = value; }
    T get() { return value; }
}

class ReadSolution {
    static double valueOf(Crate<? extends Number> crate) {
        return crate.get().doubleValue();
    }

    public static void main(String[] args) {
        System.out.println("double: " + valueOf(new Crate<Integer>(3)));
    }
}
```

`? extends Number` guarantees `doubleValue()` without a cast.

### 2.

```java title="WriteSolution.java"
class Crate<T> {
    private T value;
    Crate(T value) { this.value = value; }
    void set(T value) { this.value = value; }
    T get() { return value; }
}

class WriteSolution {
    static void store(Crate<? super String> crate) {
        crate.set("hi");
    }

    public static void main(String[] args) {
        Crate<Object> crate = new Crate<>("empty");
        store(crate);
        System.out.println("stored: " + crate.get());
    }
}
```

`Object` is a supertype of `String`, so a `Crate<Object>` satisfies
`? super String`.

### 3.

```java title="CaptureSolution.java"
class Crate<T> {
    private final T value;
    Crate(T value) { this.value = value; }
    T get() { return value; }
}

class CaptureSolution {
    public static void main(String[] args) {
        Crate<? extends Number> source = new Crate<Integer>(5);
        System.out.println(source.get().doubleValue());
    }
}
```

The variable promises only `Number`, which is enough for `doubleValue()`;
writing through it remains forbidden.

## References

- [JLS §4.5.1 — Type Arguments and Wildcards](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)
- [`java.util.List`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html)
- [`java.util.Collection`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html)
- [JLS §4.10.2 — Subtyping among Class and Interface Types](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)
- [JLS §5.1.10 — Capture Conversion](https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html)

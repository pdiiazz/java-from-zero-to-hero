---
id: m07-01-lambdas
module: m07-functional-java
order: 1
title: Lambdas and method references
since: java-8
java_version: 25
prerequisites: [m04-08-abstract-vs-interface, m05-01-generics]
minutes: 30
---

## Why it exists

Often you want to pass *behaviour*, not just data: "keep the short words",
"turn this into a number", "tell me when the task is done". Before Java 8 that
meant writing a class just to hold one method. A **lambda** is a compact way to
write that one method inline.

A lambda does not introduce a new kind of type. It needs a target type: an
instance of a **functional interface**, an interface with exactly one abstract
method. That single method is what the lambda implements. The JDK provides a
small family of such interfaces in `java.util.function`, so most of the time
you do not declare your own.

Method references are a shorter spelling for a lambda that only calls an
existing method. Together they make the collection and stream code in M06 and
M07 readable instead of noisy. No framework is involved — this is core Java.

## Syntax

```text title="Lambda shapes"
(parameter) -> expression              // returns the expression's value
(String s) -> s.length()               // parameter type written out
s -> s.length()                        // type inferred from the target interface
() -> "ready"                          // no parameters
(a, b) -> a.compareTo(b)               // two parameters
s -> {                                 // block body: use return explicitly
    int n = s.length();
    return n > 3;
}
```

```java title="A functional interface"
@FunctionalInterface
interface Validator {
    boolean valid(String text);   // the one abstract method
}

Validator nonEmpty = text -> !text.isEmpty();
boolean ok = nonEmpty.valid("Ada");   // true
```

`@FunctionalInterface` is optional, but it asks the compiler to check that the
interface really has exactly one abstract method. It also permits `default`
and `static` methods; those are not abstract.

```java title="The java.util.function family"
import java.util.function.Predicate;
import java.util.function.Function;
import java.util.function.Consumer;
import java.util.function.Supplier;
import java.util.function.UnaryOperator;
import java.util.function.BiFunction;

Predicate<String>    isShort = s -> s.length() < 5;  // boolean test(T)
Function<String, Integer> length = String::length;   // R apply(T)
Consumer<String>     print = s -> IO.println(s);     // void accept(T)
Supplier<String>     hello = () -> "hello";          // T get()
UnaryOperator<String> shout = s -> s.toUpperCase();  // T apply(T)
BiFunction<Integer, Integer, Integer> sum = (a, b) -> a + b;
```

```java title="Method reference forms"
import java.util.function.Function;
import java.util.function.Supplier;

Function<String, Integer> parse = Integer::parseInt; // static method
Function<String, String> trim = String::trim;        // instance method on the argument
String name = "Ada";
Supplier<String> upper = name::toUpperCase;          // bound to one object
Supplier<java.util.ArrayList<String>> make = java.util.ArrayList::new; // constructor
```

A method reference ends in `::methodName` with **no parentheses**. It describes
a function; it does not call the method yet.

## Examples

### A predicate decides what to keep

```java title="KeepShort.java"
import java.util.ArrayList;
import java.util.List;
import java.util.function.Predicate;

void main() {
    List<String> words = new ArrayList<>(List.of("a", "bb", "ccc"));
    Predicate<String> longerThanOne = text -> text.length() > 1;

    words.removeIf(text -> !longerThanOne.test(text));
    IO.println(words);
}
```

```text title="Expected output"
[bb, ccc]
```

`removeIf` asks the predicate about each element and removes the ones it
rejects. The lambda is the rule; the list supplies the data.

### A function turns values into other values

```java title="TotalLength.java"
import java.util.List;
import java.util.function.Function;

void main() {
    Function<String, Integer> length = String::length;
    int total = 0;
    for (String word : List.of("bb", "ccc")) {
        total += length.apply(word);
    }
    IO.println("total: " + total);
}
```

```text title="Expected output"
total: 5
```

`String::length` stands for "take a `String`, return its length". Calling
`apply` runs it. The same function object can be reused for every element.

### A lambda captures a local value

```java title="Capture.java"
import java.util.function.Predicate;

void main() {
    int limit = 3;
    Predicate<String> withinLimit = text -> text.length() <= limit;

    IO.println("Ada: " + withinLimit.test("Ada"));
    IO.println("Grace: " + withinLimit.test("Grace"));
}
```

```text title="Expected output"
Ada: true
Grace: false
```

`limit` is not a parameter of the lambda, but the lambda can read it. Such a
local variable must be **effectively final**: you may assign it once, but never
change it afterwards.

## Gotchas

**A lambda needs a target type.** `var f = s -> s.length();` cannot compile
because the compiler has no interface to match. Write
`Function<String, Integer> f = s -> s.length();` or pass the lambda directly to
a method whose parameter type is a functional interface.

**Captured locals must not change.** `int limit = 3; limit = 4;` before using
`limit` inside a lambda is a compile error. The value is copied into the
function object, so Java forbids the two copies from disagreeing. Fields, by
contrast, may be changed.

**Expression bodies and block bodies differ.** `s -> s.length()` implicitly
returns the value. `s -> { s.length(); }` returns nothing, so it cannot
implement `Function`. In a block body you must write `return` explicitly.

**`this` inside a lambda means the enclosing object.** Unlike an anonymous
inner class, a lambda does not introduce a new `this`. That is usually what you
want, but it surprises code that relied on `this` referring to the helper
object.

**Method references are not calls.** `String::length` is a function value;
`String.length()` is not valid Java. If you need to pass arguments of your own,
write a lambda such as `(s, n) -> s.substring(n)` instead.

**Lambdas do not imply parallelism.** They just package behaviour. Whether
that behaviour runs on one thread or many is decided by the operation that
receives them, as `m07-04-stream-parallelism` explains.

## Exercises

### 1. Test even numbers

Write `Even.java`: declare `Predicate<Integer> even = n -> n % 2 == 0;` and
print `even.test(4)` and `even.test(7)`.

```text title="Expected output"
4 is even: true
7 is even: false
```

### 2. Use a method reference as a function

Write `Upper.java`: declare `Function<String, String> upper = String::toUpperCase;`
and print `upper.apply("java")`.

```text title="Expected output"
JAVA
```

### 3. Capture a value

Write `Within.java`: declare `int max = 5;` then a
`Predicate<String> fits = s -> s.length() <= max;`, and print its result for
`"abc"` and `"abcdef"`.

```text title="Expected output"
abc fits: true
abcdef fits: false
```

### 4. Declare your own functional interface

Write `Labeller.java` with
`@FunctionalInterface interface Labeller { String label(String value); }`,
then create one with a lambda that prefixes `Item: ` and print the result for
`"pen"`.

```text title="Expected output"
Item: pen
```

## Solutions

### 1.

```java title="Even.java"
import java.util.function.Predicate;

void main() {
    Predicate<Integer> even = n -> n % 2 == 0;
    IO.println("4 is even: " + even.test(4));
    IO.println("7 is even: " + even.test(7));
}
```

`Predicate.test` returns a `boolean`, matching the single abstract method.

### 2.

```java title="Upper.java"
import java.util.function.Function;

void main() {
    Function<String, String> upper = String::toUpperCase;
    IO.println(upper.apply("java"));
}
```

The method reference supplies the body of `Function.apply`.

### 3.

```java title="Within.java"
import java.util.function.Predicate;

void main() {
    int max = 5;
    Predicate<String> fits = s -> s.length() <= max;
    IO.println("abc fits: " + fits.test("abc"));
    IO.println("abcdef fits: " + fits.test("abcdef"));
}
```

`max` is assigned once, so it is effectively final and safe to capture.

### 4.

```java title="Labeller.java"
@FunctionalInterface
interface Labeller {
    String label(String value);
}

void main() {
    Labeller labeller = value -> "Item: " + value;
    IO.println(labeller.label("pen"));
}
```

The lambda implements the one abstract method; `@FunctionalInterface` guards
against adding a second one later.

## References

- [JLS §15.27 — Lambda Expressions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
- [`java.util.function.Function`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/Function.html)
- [`java.util.function.Predicate`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/Predicate.html)
- [`java.util.function.Supplier`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/Supplier.html)
- [`java.lang.Runnable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Runnable.html)
- [`java.util.function` package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/package-summary.html)
- [`java.util.function.Consumer`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/Consumer.html)
- [`java.util.function.BiFunction`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/BiFunction.html)
- [JLS §9.8 — Functional Interfaces](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html)

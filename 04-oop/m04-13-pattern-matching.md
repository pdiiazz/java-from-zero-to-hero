---
id: m04-13-pattern-matching
module: m04-oop
part: inheritance
order: 13
title: Pattern matching
since: java-16
java_version: 25
prerequisites: [m04-07-polymorphism-casting, m04-08-abstract-vs-interface, m04-11-records]
minutes: 30
---

## Why it exists

Inspecting an object of unknown type used to take three steps: test with
`instanceof`, cast it, then declare a variable (`m04-07-polymorphism-casting`).
The type name appeared twice, and it was easy to test one type but cast to
another. A **pattern** combines test and binding: `value instanceof String s`
checks the type and creates `s` when it matches.

Patterns also work in `switch`, where cases can match different types, and
**record patterns** take a record apart into its components (`m04-11-records`).
With a sealed hierarchy (`m04-10-sealed`) the compiler can check that every
case is covered. These are final language features; the release that
introduced each form is in the version map at `m12-01-feature-map`.

## Syntax

```java title="PatternForms.java"
Object value = "hello";

if (value instanceof String text) {          // type pattern
    System.out.println(text.length());
}

String label = switch (value) {              // pattern switch
    case String text -> "text: " + text;
    case Integer number -> "number: " + number;
    case null -> "none";
    default -> "other";
};
```

A type pattern is `Type name`. A record pattern is
`Type(pattern, pattern, ...)` and binds each component:

```java title="RecordPattern.java"
record Point(int x, int y) { }

Object value = new Point(3, 4);

if (value instanceof Point(int a, int b)) {
    System.out.println(a + b);
}
```

A case can add a condition with `when`, as in
`case Integer n when n % 2 == 0 -> "even"`. Case order matters: a general case
first makes specific cases unreachable.

## Examples

### Replace a test-and-cast with one pattern

```java title="InstanceofDemo.java"
record Circle(double radius) { }

class InstanceofDemo {
    public static void main(String[] args) {
        Object shape = new Circle(2);

        if (!(shape instanceof Circle c)) {   // old form
            return;
        }
        Circle old = (Circle) shape;
        System.out.println("old: " + old.radius());

        if (shape instanceof Circle r) {      // new form
            System.out.println("new: " + r.radius());
        }
    }
}
```

```text title="Expected output"
old: 2.0
new: 2.0
```

The new variable exists only where the match is known to have succeeded.

### Switch over a sealed hierarchy

```java title="ShapeDemo.java"
sealed interface Shape permits Circle, Rectangle { }

record Circle(double radius) implements Shape { }
record Rectangle(double width, double height) implements Shape { }

class ShapeDemo {
    static String describe(Shape shape) {
        return switch (shape) {
            case Circle c -> "circle radius " + c.radius();
            case Rectangle r -> "rectangle width " + r.width();
            case null -> "none";
        };
    }

    public static void main(String[] args) {
        System.out.println(describe(new Circle(2)));
        System.out.println(describe(new Rectangle(3, 4)));
        System.out.println(describe(null));
    }
}
```

```text title="Expected output"
circle radius 2.0
rectangle width 3.0
none
```

A sealed interface lets the compiler accept the switch without `default`.
Adding a permitted subtype later breaks it until you add a case.

## Gotchas

**A pattern variable is in scope only where the match is guaranteed.** After
`if (x instanceof String s) { ... }`, `s` is not available outside the braces.
Inverting the test and returning early puts `s` in scope for later statements.

**`default` does not handle `null` in a pattern switch.** A pattern matches a
value's type, and `null` has no type to match. Write `case null` when `null` is
possible; otherwise the switch throws a `NullPointerException`.

**A general case first hides specific ones.** `case Object o -> ...` matches
every non-null value, so later cases are reported as dominated and the file
does not compile. Put narrow patterns first.

**Exhaustiveness needs a closed hierarchy.** The two-case switch above
compiles because `Shape` is sealed; an open interface needs `default`.

**Pattern variables are effectively final, and patterns do not validate.** You
cannot reassign `s` in the matching branch. A record pattern checks shape only;
invariants remain the constructor's job (`m04-11-records`).

## Exercises

### 1. Use an instanceof pattern

Given `Object obj = "hello";`, print the string's length using a type pattern
in an `if` statement, without a cast.

```text title="Expected output"
length: 5
```

### 2. Match numbers in a switch

Write `String parity(Object)` with a guarded pattern switch: even `Integer`
values return `"even"`, odd ones `"odd"`, `null` returns `"none"`, anything
else `"other"`. Print results for `4`, `3` and `null`.

```text title="Expected output"
even
odd
none
```

### 3. Decompose a record

Write `record Pair(int a, int b) { }`. Given `Object value = new Pair(2, 5);`,
use a record pattern to print the sum of its components.

```text title="Expected output"
sum: 7
```

## Solutions

### 1.

```java title="LengthDemo.java"
class LengthDemo {
    public static void main(String[] args) {
        Object obj = "hello";
        if (obj instanceof String s) {
            System.out.println("length: " + s.length());
        }
    }
}
```

`instanceof String s` tests and binds in one step.

### 2.

```java title="ParityDemo.java"
class ParityDemo {
    static String parity(Object value) {
        return switch (value) {
            case Integer n when n % 2 == 0 -> "even";
            case Integer n -> "odd";
            case null -> "none";
            default -> "other";
        };
    }

    public static void main(String[] args) {
        System.out.println(parity(4));
        System.out.println(parity(3));
        System.out.println(parity(null));
    }
}
```

The guarded case runs first; the second `Integer` case catches the rest.

### 3.

```java title="PairDemo.java"
record Pair(int a, int b) { }

class PairDemo {
    public static void main(String[] args) {
        Object value = new Pair(2, 5);
        if (value instanceof Pair(int left, int right)) {
            System.out.println("sum: " + (left + right));
        }
    }
}
```

`left` and `right` are new variables bound by the pattern, not field names.

## References

- [JLS §14.11 — The switch Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
- [JLS §15.20.2 — The Type Comparison Operator instanceof](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
- [JEP 394 — Pattern Matching for instanceof](https://openjdk.org/jeps/394)
- [JEP 432 — Pattern Matching for Records](https://openjdk.org/jeps/432)
- [JEP 441 — Pattern Matching for switch](https://openjdk.org/jeps/441)
- [JEP 440 — Record Patterns](https://openjdk.org/jeps/440)
- [JLS §16 — Definite Assignment and Pattern Variables](https://docs.oracle.com/javase/specs/jls/se25/html/jls-16.html)

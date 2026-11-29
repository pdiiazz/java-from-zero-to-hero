---
id: m04-10-sealed
module: m04-oop
part: inheritance
order: 10
title: Sealed classes and interfaces
since: java-17
java_version: 25
prerequisites: [m04-08-abstract-vs-interface]
minutes: 25
---

## Why it exists

An ordinary class can be extended by anyone who can see it. Sometimes you
want the opposite: a small, closed family you control completely. A `Shape`
that is only ever a `Circle` or a `Rectangle` is easier to reason about when
no other subclass can appear.

A **sealed** class or interface states exactly which types may extend or
implement it, and the compiler enforces the list. The `permits` clause sits
in the declaration beside the methods that depend on it. Sealed types pair
with polymorphism (`m04-07-polymorphism-casting`), and pattern matching
(`m04-13-pattern-matching`) can use the closed family to check every case.

## Syntax

```java title="Shape.java"
sealed abstract class Shape permits Circle, Rectangle {
    abstract double area();
}

final class Circle extends Shape {
    private final double radius;
    Circle(double radius) { this.radius = radius; }
    @Override double area() { return Math.PI * radius * radius; }
}

final class Rectangle extends Shape {
    private final double width;
    private final double height;
    Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }
    @Override double area() { return width * height; }
}
```

`permits` names the **direct** subclasses. Each must be `final`, `sealed`, or
`non-sealed`. If all subclasses are in the same source file, `permits` may be
omitted; writing it explicitly works across files too. To reopen one branch, write `non-sealed class Branch extends Shape { ... }`;
then `class SpecialBranch extends Branch { }` is allowed. A sealed interface
uses the same clause with `implements`:

```java title="Outcome.java"
sealed interface Outcome permits Success, Failure {
    String message();
}
```

`Class.getPermittedSubclasses()` returns the permitted types as `Class`
objects at run time.

## Examples

### A closed family of shapes

```java title="ShapeDemo.java"
class ShapeDemo {
    public static void main(String[] args) {
        Shape a = new Circle(1);
        Shape b = new Rectangle(2, 3);
        System.out.println("circle area: " + a.area());
        System.out.println("rectangle area: " + b.area());
    }
}
```

With the classes from Syntax, the output is:

```text title="Expected output"
circle area: 3.141592653589793
rectangle area: 6.0
```

No cast is needed: `area()` is declared on `Shape`, and the object decides
which implementation runs.

### A sealed interface for results

```java title="OutcomeDemo.java"
sealed interface Outcome permits Success, Failure {
    String message();
}

final class Success implements Outcome { public String message() { return "ok"; } }
final class Failure implements Outcome { public String message() { return "failed"; } }

class OutcomeDemo {
    public static void main(String[] args) {
        System.out.println(new Success().message());
        System.out.println(new Failure().message());
        System.out.println("allowed types: "
                + Outcome.class.getPermittedSubclasses().length);
    }
}
```

```text title="Expected output"
ok
failed
allowed types: 2
```

`getPermittedSubclasses()` reflects the declaration, not the objects created.

## Gotchas

**`permits` lists direct children only.** A grandchild such as
`class Json extends Binary` needs no entry when `Binary` is permitted. Moving
`Json` up to extend the sealed type directly would require adding it.

**Every permitted type needs a closing modifier.** A subclass that is neither
`final`, `sealed`, nor `non-sealed` is a compile error. Say `non-sealed` on
purpose when further extension is intended.

**`non-sealed` reopens that branch.** Code relying on a complete family cannot
treat that branch as exhaustive once arbitrary subclasses may appear.

**Location matters.** Permitted subclasses must live in the same package in
ordinary code, and in the same module when modules are used (`m01-05-jpms`).
Sealed only controls extension: instances behave like any other objects.

## Exercises

### 1. A sealed vehicle family

Write `sealed abstract class Vehicle permits Bike, Car` with
`abstract String wheels()`; both subclasses are `final` and return `"2"` and
`"4"`. Print `bike: ` and `car: ` followed by each result.

```text title="Expected output"
bike: 2
car: 4
```

### 2. A sealed signal interface

Write `sealed interface Signal permits Stop, Go` with `String action()`. Two
`final` classes return `"wait"` and `"go"`. Print both actions.

```text title="Expected output"
wait
go
```

### 3. Keep a non-sealed branch

Write `sealed abstract class Node permits Leaf, Branch` with `String kind()`.
`Leaf` is `final` and returns `"leaf"`; `Branch` is `non-sealed` and returns
`"branch"`. Add `final class Special extends Branch` overriding `kind()` to
return `"special"`. Print a `Node` holding a `Special` and the permitted count.

```text title="Expected output"
special
2
```

## Solutions

### 1.

```java title="VehicleDemo.java"
sealed abstract class Vehicle permits Bike, Car {
    abstract String wheels();
}

final class Bike extends Vehicle { @Override String wheels() { return "2"; } }
final class Car extends Vehicle { @Override String wheels() { return "4"; } }

class VehicleDemo {
    public static void main(String[] args) {
        System.out.println("bike: " + new Bike().wheels());
        System.out.println("car: " + new Car().wheels());
    }
}
```

Both subclasses are named in `permits` and are `final`.

### 2.

```java title="SignalDemo.java"
sealed interface Signal permits Stop, Go {
    String action();
}

final class Stop implements Signal { @Override public String action() { return "wait"; } }
final class Go implements Signal { @Override public String action() { return "go"; } }

class SignalDemo {
    public static void main(String[] args) {
        System.out.println(new Stop().action());
        System.out.println(new Go().action());
    }
}
```

A sealed interface needs the same explicit list; `final` classes satisfy it.

### 3.

```java title="NodeDemo.java"
sealed abstract class Node permits Leaf, Branch {
    abstract String kind();
}

final class Leaf extends Node { @Override String kind() { return "leaf"; } }
non-sealed class Branch extends Node { @Override String kind() { return "branch"; } }
final class Special extends Branch { @Override String kind() { return "special"; } }

class NodeDemo {
    public static void main(String[] args) {
        Node node = new Special();
        System.out.println(node.kind());
        System.out.println(Node.class.getPermittedSubclasses().length);
    }
}
```

`Special` is a grandchild, so the permitted count stays at two.

## References

- [JLS §8.1.6 — Sealed Classes](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [`java.lang.Class`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Class.html)
- [JEP 409 — Sealed Classes](https://openjdk.org/jeps/409)
- [JLS §9.1.4 — Sealed Interfaces](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html)
- [`java.lang.Class.getPermittedSubclasses()`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Class.html#getPermittedSubclasses())

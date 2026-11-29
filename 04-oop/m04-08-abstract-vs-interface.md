---
id: m04-08-abstract-vs-interface
module: m04-oop
part: inheritance
order: 8
title: Abstract classes and interfaces
since: java-1.0
java_version: 25
prerequisites: [m04-05-inheritance-super, m04-07-polymorphism-casting]
minutes: 35
---

## Why it exists

An **abstract class** is an incomplete class: it can hold fields, constructors
and complete methods, plus `abstract` methods subclasses must finish. Use it for
shared state and common identity — a `Square` *is a* `Shape` and every shape has
a name.

An **interface** is a set of promises: "anything implementing me can do these
things." It cannot hold instance state or have constructors, but a class can
implement many interfaces, so interfaces describe *capabilities*. Since Java 8
an interface can supply a **default method** with a body; since Java 9 it can
have `private` helpers. No framework is involved. A one-method interface can be
written as a lambda (covered in `m07-01-lambdas`).

In short: abstract class for a shared base with state, interface for a role
several unrelated classes may play.

## Syntax

```java title="Shape.java"
public abstract class Shape {
    private final String name;
    protected Shape(String name) { this.name = name; }
    public abstract int area();            // subclass must implement
    public String label() { return name + ": " + area(); }
}
```

```java title="Movable.java"
public interface Movable {
    int step();                            // implicitly public abstract
    void move(int dx);
    default String status() {              // Java 8+: inherited body
        return "ready to move " + step();
    }
    static String kind() { return "movable"; }
}
```

| Question | Abstract class | Interface |
| --- | --- | --- |
| Relationship | `extends` one class | `implements` many interfaces |
| Instance fields | yes | no; fields are `public static final` |
| Constructors | yes | none |
| Method bodies | ordinary methods | `default`, `static` (Java 8+), `private` (Java 9+) |
| Bodyless methods | `abstract`, any non-private access | implicitly `public abstract` |

`@Override` is the compiler-checked marker from `m04-06-method-dispatch`. A class
that implements an interface must implement every abstract method or be abstract
itself. Classes and interfaces may be `sealed` (covered in `m04-10-sealed`).

## Examples

### An abstract class shares state

`Square` supplies the missing `area()`; the name and `label()` stay in `Shape`.

```java title="SquareMain.java"
class Square extends Shape {
    private final int side;
    Square(int side) { super("square"); this.side = side; }
    @Override public int area() { return side * side; }
}

public class SquareMain {
    public static void main(String[] args) {
        Shape s = new Square(3);
        System.out.println(s.label());
    }
}
```

```text title="Output"
square: 9
```

`label()` is inherited unchanged, but its `area()` call dispatches to `Square`.

### Interfaces describe capabilities

`Robot` implements two unrelated roles. The default `show()` calls `draw()` on
the same object.

```java title="RobotMain.java"
interface Drawable {
    void draw();
    default void show() {
        System.out.println("drawing next");
        draw();
    }
}

class Robot implements Drawable, Movable {
    private int x;
    @Override public void draw() { System.out.println("robot draws at " + x); }
    @Override public void move(int dx) {
        x += dx;
        System.out.println("moved to " + x);
    }
    @Override public int step() { return 1; }
}

public class RobotMain {
    public static void main(String[] args) {
        Robot r = new Robot();
        r.show();
        r.move(2);
        System.out.println(Movable.kind());
    }
}
```

```text title="Output"
drawing next
robot draws at 0
moved to 2
movable
```

A static interface method is called through the interface: `r.kind()` would not
compile.

### When two defaults disagree

Two interfaces with the same default force the class to choose, or combine them
with `InterfaceName.super.method()`.

```java title="MiddleMain.java"
interface Left { default String code() { return "L"; } }
interface Right { default String code() { return "R"; } }

class Middle implements Left, Right {
    @Override public String code() { return Left.super.code() + Right.super.code(); }
}

public class MiddleMain {
    public static void main(String[] args) {
        System.out.println(new Middle().code());
    }
}
```

```text title="Output"
LR
```

A method declared directly in the class wins over either default.

## Gotchas

**Extend one class, implement many interfaces.** Java has no multiple inheritance
of instance state; use composition or interfaces for extra roles.

**Interface fields are constants.** `int LIMIT = 10;` in an interface means
`public static final`; do not use one as a bag of constants.

**Class methods beat default methods.** A concrete superclass method with the
same signature wins over an interface default.

**Two defaults conflict.** A class implementing both must override the method,
as `Middle` does, or compilation fails.

**Interfaces have no constructors.** Only an abstract class can hold shared
state for subclasses. Value-like data may be a record (covered in
`m04-11-records`).

## Exercises

### 1. Finish an abstract class

Write `abstract class Employee` with private `final String name`, a constructor,
`abstract int pay()`, and `String summary()` returning `name + ": " + pay()`.
Write `Hourly extends Employee` with `pay()` returning `20` and passing `"Ada"`
to `super`. Print `summary()`.

```text title="Expected output"
Ada: 20
```

### 2. Add a default method

Write `interface Speakable` with `String speak();` and default `String
introduce()` returning `"I say " + speak()`. Write `class Cat implements
Speakable` whose `speak()` returns `"meow"`. Print `introduce()`.

```text title="Expected output"
I say meow
```

### 3. Resolve two defaults

Write `Left` and `Right` with default `String code()` returning `"L"` and
`"R"`. Write `Middle implements Left, Right` overriding `code()` to return
`Left.super.code() + Right.super.code()`. Print the result.

```text title="Expected output"
LR
```

## Solutions

### 1.

```java title="EmployeeMain.java"
abstract class Employee {
    private final String name;
    Employee(String name) { this.name = name; }
    abstract int pay();
    String summary() { return name + ": " + pay(); }
}

class Hourly extends Employee {
    Hourly(String name) { super(name); }
    @Override int pay() { return 20; }
}

public class EmployeeMain {
    public static void main(String[] args) {
        Employee e = new Hourly("Ada");
        System.out.println(e.summary());
    }
}
```

The base owns the name and summary format; only `pay()` varies.

### 2.

```java title="CatMain.java"
interface Speakable {
    String speak();
    default String introduce() { return "I say " + speak(); }
}

class Cat implements Speakable {
    @Override public String speak() { return "meow"; }
}

public class CatMain {
    public static void main(String[] args) {
        System.out.println(new Cat().introduce());
    }
}
```

`introduce()` is inherited and calls `speak()` by dynamic dispatch.

### 3.

```java title="ResolvedMain.java"
interface Left { default String code() { return "L"; } }
interface Right { default String code() { return "R"; } }

class Middle implements Left, Right {
    @Override public String code() { return Left.super.code() + Right.super.code(); }
}

public class ResolvedMain {
    public static void main(String[] args) {
        System.out.println(new Middle().code());
    }
}
```

Qualifying with `Left.super` and `Right.super` picks one default each; without
the override, compilation fails.

## References

- [JLS §8.1.1.1 — Abstract Classes](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [JLS §9 — Interfaces](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html)
- [JLS §9.4.3 — Interface Method Body](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html)
- [JLS §8.4.8 — Overriding and Hiding Methods](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [`java.lang.Override`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Override.html)

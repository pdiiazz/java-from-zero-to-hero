---
id: m04-09-nested-inner-anonymous
module: m04-oop
part: inheritance
order: 9
title: Nested, inner and anonymous classes
since: java-1.1
java_version: 25
prerequisites: [m04-08-abstract-vs-interface]
minutes: 30
---

## Why it exists

Some classes are useful in exactly one place: a helper for one object, a
callback used once, or a small class that only makes sense inside a method.
Giving each a top-level name clutters the package and invites other code to
depend on it. Java lets you declare a class inside another class or inside a
method, so the name stays local.

Four forms matter. A **static nested class** is an ordinary class whose name
lives inside another class; it holds no enclosing object. An
**inner class** (a non-static member) is tied to one enclosing object and can
read its fields directly. A **local class** is declared inside a method. An
**anonymous class** is a one-off implementation written in a `new` expression;
it has no name. All four are real classes with fields, methods and
constructors. Interfaces and `@Override` come from
`m04-08-abstract-vs-interface`.

## Syntax

```java title="NestedForms.java"
class Outer {
    private final String label = "outer";

    static class StaticNested {
        String describe() { return "static nested"; }
    }

    class Inner {
        String describe() { return label; }   // reads Outer's field
    }

    void demo() {
        class Local {                         // visible only inside demo()
            String describe() { return "local"; }
        }

        Runnable task = new Runnable() {
            @Override public void run() { System.out.println("anonymous"); }
        };

        System.out.println(new StaticNested().describe());
        System.out.println(new Inner().describe());
        System.out.println(new Local().describe());
        task.run();
    }
}
```

Creation differs: `new Outer.StaticNested()` for the first form, but
`outer.new Inner()` for the second. `Runnable` is a standard interface with
one method, `run()`, so an anonymous `Runnable` must implement that method. An
anonymous class uses `new InterfaceOrClass(arguments) { body }`; with an
interface there are no arguments.

## Examples

### A static nested class as a helper

```java title="Distance.java"
class Distance {
    static class Point {
        private final int x;
        private final int y;
        Point(int x, int y) { this.x = x; this.y = y; }
        double distanceTo(Point other) {
            return Math.hypot(x - other.x, y - other.y);
        }
    }

    public static void main(String[] args) {
        Distance.Point a = new Distance.Point(0, 0);
        Distance.Point b = new Distance.Point(3, 4);
        System.out.println("distance: " + a.distanceTo(b));
    }
}
```

```bash title="Shell"
javac -d out Distance.java
java -cp out Distance
```

```text title="Expected output"
distance: 5.0
```

`Distance.Point` is a name, not an object with a hidden parent pointer.

### An inner class that reads its outer object

```java title="Bag.java"
class Bag {
    private int size;
    void add() { size++; }

    class Inspector {
        String report() { return "size=" + size; }
    }

    public static void main(String[] args) {
        Bag bag = new Bag();
        bag.add();
        bag.add();
        System.out.println(bag.new Inspector().report());
    }
}
```

```text title="Expected output"
size=2
```

`report()` can name `size` because the inner object carries a reference to the
`Bag` that created it. Write `Bag.this` to say "the outer object" explicitly.

## Gotchas

**`static` changes how you construct the class.** `new Outer.StaticNested()`
works for a static member, but a non-static member needs an existing object:
`outer.new Inner()`. Writing `new Outer.Inner()` outside fails because there
is no enclosing instance to attach.

**`this` inside an inner class means the inner object.** To reach the outer
object's fields when names clash, qualify them: `Outer.this.field`. The same
rule applies inside anonymous classes.

**Captured locals must be effectively final.** A local or anonymous class may read a local variable only if it is never reassigned. In
`Runnable task = new Runnable() { ... }`, reading `n` and then writing `n = 2`
is a compile error; copy into a new variable instead.

**An anonymous class has no name to call extra methods through.** If its body
declares `special()` but the interface does not, a variable typed `Greeter`
cannot call it. Put the method in the interface, or use a local class whose
type you can name.

## Exercises

### 1. Write a static nested helper

Write `class Matrix` containing `static class Cell` with two `int` fields, a
constructor and `label()` returning `row + "," + col`. Print the label of
`new Matrix.Cell(2, 3)`.

```text title="Expected output"
2,3
```

### 2. Let an inner class read outer state

Write `class Bag` with a private `int count`, `void add()` that increases it,
and an inner `class Inspector` with `report()` returning `"count=" + count`.
Add two items and print one inspector's report.

```text title="Expected output"
count=2
```

### 3. Implement a Runnable anonymously

Create an anonymous `Runnable` whose `run()` prints `tick` on one line and
`tock` on the next. Call `run()` once.

```text title="Expected output"
tick
tock
```

## Solutions

### 1.

```java title="Matrix.java"
class Matrix {
    static class Cell {
        private final int row;
        private final int col;
        Cell(int row, int col) { this.row = row; this.col = col; }
        String label() { return row + "," + col; }
    }

    public static void main(String[] args) {
        System.out.println(new Matrix.Cell(2, 3).label());
    }
}
```

The nested class is `static`, so `new Matrix.Cell(...)` needs no `Matrix`.

### 2.

```java title="Bag.java"
class Bag {
    private int count;
    void add() { count++; }

    class Inspector {
        String report() { return "count=" + count; }
    }

    public static void main(String[] args) {
        Bag bag = new Bag();
        bag.add();
        bag.add();
        System.out.println(bag.new Inspector().report());
    }
}
```

`bag.new Inspector()` attaches the inner object to this bag, which is why
`count` is readable without a receiver.

### 3.

```java title="Tick.java"
class Tick {
    public static void main(String[] args) {
        Runnable task = new Runnable() {
            @Override
            public void run() {
                System.out.println("tick");
                System.out.println("tock");
            }
        };
        task.run();
    }
}
```

`Runnable` requires `run()`, so the anonymous class supplies exactly that
method and the variable can be used immediately.

## References

- [JLS §8.1.3 — Inner Classes and Enclosing Instances](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [JLS §15.9.5 — Anonymous Class Declarations](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
- [`java.lang.Runnable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Runnable.html)
- [JLS §14.16 — Local Class Declarations](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
- [JLS §8.1.5 — Nested Classes](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)

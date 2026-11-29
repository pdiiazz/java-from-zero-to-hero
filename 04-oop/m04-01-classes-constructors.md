---
id: m04-01-classes-constructors
module: m04-oop
part: modeling
order: 1
title: Classes and constructors
since: java-1.0
java_version: 25
prerequisites: [m02-02-variables-scope, m02-05-conditionals, m08-01-exceptions]
minutes: 30
---

## Why it exists

So far data lived in loose variables. A **class** bundles related data and
behavior into a new type; an **object** is one value of that type. The words used
all module long:

- **Field** — a named value stored in an object (`int x`), its state.
- **Method** — named behavior you call on an object (`moveBy`), which can read
  and change its fields.
- **Constructor** — a block run by `new` to give the object a valid starting
  state before anyone uses it.
- **Object** — one instance, with its own fields. `Point` is a type; `new
  Point(1, 2)` creates a value.

A constructor replaces "I hope somebody sets the fields later" with a guarantee.
One class can reuse another by inheritance (covered in
`m04-05-inheritance-super`), but these classes stand alone.

## Syntax

`private` and `public` control who may use a member; they are the subject of
`m04-02-encapsulation-access`. For now read `private` as "only this class" and
`public` as "anyone".

```java title="Counter.java"
public class Counter {
    private int value;

    public Counter() { this(0); }          // delegate to the other constructor
    public Counter(int start) { this.value = start; }

    public void tick() { value++; }
    public int value() { return value; }
}
```

`new Counter(5)` allocates an object and runs `Counter(int)`. The `this` in
`this.value` means the object being built. Keep `this(...)` as the first
statement; Java 25 relaxes that rule (covered in `m04-05-inheritance-super`).
The `static` in `main` means the method belongs to the class, not an object
(covered in `m04-03-static-final-init`).

```java title="Main.java"
public class Main {
    public static void main(String[] args) {
        Counter c = new Counter(5);
        c.tick();
        System.out.println("value: " + c.value());
    }
}
```

```text title="Output"
value: 6
```

Three rules: a constructor has the class's name and **no return type**; declaring
any constructor removes the compiler's free no-argument one; `this.field` picks
the field when a parameter has the same name.

## Examples

### A point that can move

Both constructors share one place that sets the fields.

```java title="Point.java"
public class Point {
    private int x;
    private int y;

    public Point(int x, int y) { this.x = x; this.y = y; }
    public Point() { this(0, 0); }

    public void moveBy(int dx, int dy) { x += dx; y += dy; }
    public String describe() { return "(" + x + ", " + y + ")"; }
}
```

```java title="PointMain.java"
public class PointMain {
    public static void main(String[] args) {
        Point p = new Point(2, 3);
        System.out.println("start: " + p.describe());
        p.moveBy(3, -2);
        System.out.println("after: " + p.describe());
    }
}
```

```text title="Output"
start: (2, 3)
after: (5, 1)
```

`p` refers to one object; `moveBy` changes that object's fields.

### Two references, one object

Assigning an object variable copies the reference, not the object.

```java title="Cell.java"
public class Cell {
    private int n;
    public Cell(int n) { this.n = n; }
    public void set(int n) { this.n = n; }
    public int get() { return n; }
}
```

```java title="CellMain.java"
public class CellMain {
    public static void main(String[] args) {
        Cell a = new Cell(1);
        Cell b = a;                       // same object
        b.set(9);
        Cell c = new Cell(1);             // separate object
        System.out.println("a=" + a.get());
        System.out.println("c=" + c.get());
    }
}
```

```text title="Output"
a=9
c=1
```

### The constructor you did not write

With no constructor, `new Empty()` works because the compiler supplies an empty
one. Adding `Labeled(String)` removes that free constructor.

```java title="Empty.java"
public class Empty { }
```

```java title="Labeled.java"
public class Labeled {
    private String label;
    public Labeled(String label) { this.label = label; }
    public String label() { return label; }
}
```

```java title="EmptyMain.java"
public class EmptyMain {
    public static void main(String[] args) {
        System.out.println("empty: " + (new Empty() != null));
        System.out.println("label: " + new Labeled("ready").label());
    }
}
```

```text title="Output"
empty: true
label: ready
```

`new Labeled()` would not compile: the only constructor needs a `String`.

## Gotchas

**A class is not an object.** `Point` is a type; `new Point()` is a value. You
cannot call `moveBy` on the class name.

**Assignment shares the object.** After `Cell b = a;` both names refer to one
object. Use `new` for an independent copy.

**One constructor removes the free one.** A class with only `Labeled(String)` has
no `Labeled()`.

**A constructor has no return type.** `void Point(int x)` is an ordinary method;
`new Point(x)` never calls it.

**Fields start at default values.** `0`, `false`, `null` until assigned; the exact
order is covered in `m04-03-static-final-init`.

## Exercises

### 1. Model a book

Write `Book` with `String title` and `int pages`, a constructor taking both, and
`String summary()` returning `title + " (" + pages + " pages)"`. Print the
summary of `new Book("Dune", 412)`.

```text title="Expected output"
Dune (412 pages)
```

### 2. Give a toggle two constructors

Write `Toggle`: `Toggle()` starts `off`, `Toggle(boolean)` uses the argument,
`flip()` reverses it, `isOn()` returns it. Print a default toggle, flip it, then
print one created with `true`.

```text title="Expected output"
start: false
after: true
custom: true
```

### 3. Show aliasing

Write `Counter` with a no-argument constructor starting at `0`, `void add(int)`
and `int value()`. Make `b` refer to `a`, add `9` through `b`, create a separate
`c`, and print `a` and `c`.

```text title="Expected output"
a=9
c=0
```

## Solutions

### 1.

```java title="BookMain.java"
class Book {
    private String title;
    private int pages;
    Book(String title, int pages) { this.title = title; this.pages = pages; }
    String summary() { return title + " (" + pages + " pages)"; }
}

public class BookMain {
    public static void main(String[] args) {
        System.out.println(new Book("Dune", 412).summary());
    }
}
```

The constructor gives both fields values before `summary()` runs.

### 2.

```java title="ToggleMain.java"
class Toggle {
    private boolean on;
    Toggle() { this(false); }
    Toggle(boolean on) { this.on = on; }
    void flip() { on = !on; }
    boolean isOn() { return on; }
}

public class ToggleMain {
    public static void main(String[] args) {
        Toggle t = new Toggle();
        System.out.println("start: " + t.isOn());
        t.flip();
        System.out.println("after: " + t.isOn());
        System.out.println("custom: " + new Toggle(true).isOn());
    }
}
```

Both constructors reach the same assignment, so there is one starting state.

### 3.

```java title="CounterMain.java"
class Counter {
    private int value;
    void add(int n) { value += n; }
    int value() { return value; }
}

public class CounterMain {
    public static void main(String[] args) {
        Counter a = new Counter();
        Counter b = a;
        b.add(9);
        Counter c = new Counter();
        System.out.println("a=" + a.value());
        System.out.println("c=" + c.value());
    }
}
```

`b.add(9)` changes the object `a` refers to; `c` stays at `0`.

## References

- [JLS §8.1 — Class Declarations](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [JLS §8.3 — Field Declarations](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [JLS §8.8 — Constructor Declarations](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [JLS §15.9 — Class Instance Creation Expressions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
- [`java.lang.Object`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html)
- [JEP 513 — Flexible Constructor Bodies](https://openjdk.org/jeps/513)

---
id: m04-11-records
module: m04-oop
part: inheritance
order: 11
title: Records
since: java-16
java_version: 25
prerequisites: [m04-04-object-contract, m04-08-abstract-vs-interface]
minutes: 30
---

## Why it exists

Many classes only carry a small, fixed set of values: a point with `x` and
`y`, a name and an email address, two numbers in a result. Writing those by
hand repeats private final fields, a constructor, reading methods, `equals`,
`hashCode` and `toString`. One piece is easy to get subtly wrong.

A **record** names the values and lets the compiler generate the rest. Its
`equals` and `hashCode` follow the Object contract
(`m04-04-object-contract`) consistently: equal components mean equal records.
Records can implement interfaces (`m04-08-abstract-vs-interface`), but they
are deliberately limited to being immutable data carriers.

## Syntax

```java title="Point.java"
record Point(int x, int y) { }
```

That line gives you private final fields, accessors `x()` and `y()` (not
`getX()`), a constructor taking both components, and `equals`, `hashCode` and
`toString` based on them:

```java title="Use.java"
Point p = new Point(3, 4);
System.out.println(p.x());                     // 3
System.out.println(p);                         // Point[x=3, y=4]
System.out.println(p.equals(new Point(3, 4)));  // true
```

A **compact constructor** validates or adjusts incoming values. Assign to the
parameters; the compiler stores their final values afterwards:

```java title="Range.java"
record Range(int from, int to) {
    Range {
        if (from > to) {
            throw new IllegalArgumentException("from exceeds to");
        }
    }
}
```

Records may declare methods, static fields and extra constructors, and may
implement interfaces:

```java title="Money.java"
interface Labeled {
    String label();
}

record Money(String currency, int cents) implements Labeled {
    static final String DEFAULT = "USD";

    @Override
    public String label() { return currency + " " + cents; }
}
```

## Examples

### Generated methods

```java title="PointDemo.java"
record Point(int x, int y) { }

class PointDemo {
    public static void main(String[] args) {
        Point a = new Point(3, 4);
        Point b = new Point(3, 4);
        System.out.println(a);
        System.out.println("accessor: " + a.y());
        System.out.println("equal: " + a.equals(b));
    }
}
```

```bash title="Shell"
javac -d out PointDemo.java
java -cp out PointDemo
```

```text title="Expected output"
Point[x=3, y=4]
accessor: 4
equal: true
```

Neither `toString()` nor `equals()` appears in the source; both are generated
from the components, so they cannot drift out of sync.

### A compact constructor keeps an invariant

```java title="RangeDemo.java"
record Range(int from, int to) {
    Range {
        if (from > to) {
            int oldFrom = from;
            from = to;
            to = oldFrom;
        }
    }
}

class RangeDemo {
    public static void main(String[] args) {
        System.out.println(new Range(9, 2));
    }
}
```

```text title="Expected output"
Range[from=2, to=9]
```

Every way of creating a `Range` passes through this constructor, so no caller
can obtain a reversed one.

## Gotchas

**Accessors are `x()`, not `getX()`.** Code written for ordinary
JavaBeans-style classes must use the record's convention.

**There are no setters.** Fields are final, so `p.x = 5` is impossible. To
"change" a record, create a new one with the new component value.

**A compact constructor reassigns parameters.** Writing `this.from = to`
inside `Range { ... }` is invalid; change `from` and `to` directly. The
compiler appends the field assignments at the end of the body.

**Records cannot extend another class.** Every record is implicitly `final`
and extends `java.lang.Record`. Implementing interfaces is allowed; extending
classes is not.

**Mutable components are not protected automatically.** A `byte[]` component
still points to a mutable object. Copy it in the constructor and return a copy
from the accessor if true immutability matters; array equality compares
references unless you override `equals`.

## Exercises

### 1. Use the generated methods

Write `record Pair(int left, int right) { }`. Print `new Pair(2, 5)` and then
whether it equals another `Pair` with the same components.

```text title="Expected output"
Pair[left=2, right=5]
equal: true
```

### 2. Validate a component

Write `record Temperature(int celsius)` whose compact constructor throws
`IllegalArgumentException` below `-273`. Print `new Temperature(20)`.

```text title="Expected output"
Temperature[celsius=20]
```

### 3. Normalize components

Write `record Window(int start, int end)` whose compact constructor swaps the
components when `start > end`. Print `new Window(9, 2)`.

```text title="Expected output"
Window[start=2, end=9]
```

## Solutions

### 1.

```java title="PairDemo.java"
record Pair(int left, int right) { }

class PairDemo {
    public static void main(String[] args) {
        Pair a = new Pair(2, 5);
        System.out.println(a);
        System.out.println("equal: " + a.equals(new Pair(2, 5)));
    }
}
```

Generated `toString()` and `equals()` both use the components.

### 2.

```java title="TemperatureDemo.java"
record Temperature(int celsius) {
    Temperature {
        if (celsius < -273) {
            throw new IllegalArgumentException("below absolute zero");
        }
    }
}

class TemperatureDemo {
    public static void main(String[] args) {
        System.out.println(new Temperature(20));
    }
}
```

The compact constructor runs for every instance; throwing an exception is
covered in `m08-01-exceptions`.

### 3.

```java title="WindowDemo.java"
record Window(int start, int end) {
    Window {
        if (start > end) {
            int oldStart = start;
            start = end;
            end = oldStart;
        }
    }
}

class WindowDemo {
    public static void main(String[] args) {
        System.out.println(new Window(9, 2));
    }
}
```

Changing the parameters before the implicit assignments guarantees
`start <= end` for every `Window`.

## References

- [JLS §8.10 — Record Classes](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [`java.lang.Record`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Record.html)
- [JEP 395 — Records](https://openjdk.org/jeps/395)
- [JLS §8.10.3 — Record Constructor Declarations](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [`java.util.Objects`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html)

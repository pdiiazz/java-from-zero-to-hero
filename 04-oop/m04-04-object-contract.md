---
id: m04-04-object-contract
module: m04-oop
part: modeling
order: 4
title: The Object contract
since: java-1.0
java_version: 25
prerequisites: [m04-01-classes-constructors, m04-02-encapsulation-access, m08-01-exceptions]
minutes: 30
---

## Why it exists

Every class inherits from `java.lang.Object` (covered in
`m04-05-inheritance-super`): `equals`, `hashCode` and `toString`. Their defaults
are identity-based; a value class needs value equality instead.

**Overriding `equals` requires overriding `hashCode` with a consistent
implementation.** Hash collections (covered in `m06-01-collection-contracts`)
use hashes to locate objects; equal objects with different hashes can become
unreachable. The
contract is in the official [`java.lang.Object` API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html)
and [JLS §8.4.8](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html).

## Syntax

Write the pair together, using the same fields:

```java title="Point.java"
import java.util.Objects;
public final class Point {
    private final int x;
    private final int y;
    public Point(int x, int y) { this.x = x; this.y = y; }
    @Override
    public boolean equals(Object other) {
        if (this == other) return true;
        if (!(other instanceof Point)) return false;
        Point p = (Point) other;
        return x == p.x && y == p.y;
    }
    @Override public int hashCode() { return Objects.hash(x, y); }
    @Override public String toString() { return "(" + x + ", " + y + ")"; }
}
```

The parameter must be `Object`, or this is a new overload; `@Override` catches
that. The shorter `other instanceof Point p` form is covered in
`m04-13-pattern-matching`; annotations are covered in `m05-04-annotations`.

`equals` must be reflexive, symmetric, transitive, consistent, and `false` for
`null`. Matching `hashCode`: equal objects **must** share a hash; unequal ones may
collide; the hash stays stable while fields do not change. `Objects.hash(...)` uses
the same fields `equals` compares; `Objects.equals(a, b)` is null-safe.

## Examples

### Identity versus value equality

`==` compares references for objects; `equals` can compare contents.

```java title="EqualityMain.java"
public class EqualityMain {
    public static void main(String[] args) {
        Point a = new Point(1, 2);
        Point b = new Point(1, 2);
        Point c = a;
        System.out.println("a == b: " + (a == b));
        System.out.println("a.equals(b): " + a.equals(b));
        System.out.println("a == c: " + (a == c));
        System.out.println("same hash: " + (a.hashCode() == b.hashCode()));
    }
}
```

```text title="Output"
a == b: false
a.equals(b): true
a == c: true
same hash: true
```

### Overriding `equals` without `hashCode`

This class compares values but keeps identity-based hashes — a broken pair.

```java title="BadPointMain.java"
class BadPoint {
    private final int x;
    private final int y;
    BadPoint(int x, int y) { this.x = x; this.y = y; }
    @Override public boolean equals(Object o) {
        if (!(o instanceof BadPoint)) return false;
        BadPoint p = (BadPoint) o;
        return x == p.x && y == p.y;
    }
    // No hashCode override: identity hash is inherited.
}
public class BadPointMain {
    public static void main(String[] args) {
        BadPoint a = new BadPoint(1, 2);
        BadPoint b = new BadPoint(1, 2);
        System.out.println("bad equals: " + a.equals(b));
        System.out.println("bad hashes equal: " + (a.hashCode() == b.hashCode()));
        System.out.println("fixed hashes equal: " + (new Point(1, 2).hashCode() == new Point(1, 2).hashCode()));
    }
}
```

```text title="Output"
bad equals: true
bad hashes equal: false
fixed hashes equal: true
```

## Gotchas

**`==` is not `equals` for objects.** `==` asks about references; text comparison
is covered in `m03-01-string`.

**Equals without hashCode breaks hash collections.** Equal objects with different
hashes can both be stored and become impossible to find.

**Equality must be symmetric.** `instanceof` is safe in a `final` class; in a
non-final class prefer `getClass()` so a subclass cannot add fields and break
symmetry.

**Mutable fields make hashes move.** Changing a field used by `hashCode` after
storage in a hash collection makes the object unreachable; prefer `final` fields
(covered in `m04-03-static-final-init`).

## Exercises

### 1. Give `Pair` a value contract

Write a `final` class `Pair` with two `int`s, a constructor, `equals`, `hashCode`
using `Objects`, and `toString()` returning `Pair[a,b]`. Print whether two
`new Pair(1, 2)` objects are equal, whether their hashes match, and one `toString()`.

```text title="Expected output"
equal: true
same hash: true
text: Pair[1,2]
```

### 2. Fix a broken `equals`

`Tag` has `String name` and `int id`; its old comparison uses only `name`. Rewrite
`equals` and `hashCode` so both fields matter. Print the old and fixed comparisons
for `new Tag("x", 1)` and `new Tag("x", 2)`.

```text title="Expected output"
broken: true
fixed: false
```

### 3. Compare nullable fields safely

Write `Label` with a possibly `null` `String text`, using `Objects.equals` and
`Objects.hashCode`. Print whether two `new Label(null)` objects are equal, and
whether one equals `new Label("x")`.

```text title="Expected output"
nulls equal: true
different: false
```

## Solutions

### 1.

```java title="PairMain.java"
import java.util.Objects;
final class Pair {
    private final int a;
    private final int b;
    Pair(int a, int b) { this.a = a; this.b = b; }
    @Override public boolean equals(Object o) {
        if (!(o instanceof Pair)) return false;
        return a == ((Pair) o).a && b == ((Pair) o).b;
    }
    @Override public int hashCode() { return Objects.hash(a, b); }
    @Override public String toString() { return "Pair[" + a + "," + b + "]"; }
}
public class PairMain {
    public static void main(String[] args) {
        Pair p = new Pair(1, 2);
        Pair q = new Pair(1, 2);
        System.out.println("equal: " + p.equals(q));
        System.out.println("same hash: " + (p.hashCode() == q.hashCode()));
        System.out.println("text: " + p);
    }
}
```

Both methods read `a` and `b`, so equal pairs share a hash code.

### 2.

```java title="TagMain.java"
import java.util.Objects;
final class Tag {
    private final String name;
    private final int id;
    Tag(String name, int id) { this.name = name; this.id = id; }
    boolean nameOnlyEquals(Object o) {
        return o instanceof Tag && name.equals(((Tag) o).name);
    }
    @Override public boolean equals(Object o) {
        if (!(o instanceof Tag)) return false;
        return id == ((Tag) o).id && Objects.equals(name, ((Tag) o).name);
    }
    @Override public int hashCode() { return Objects.hash(name, id); }
}
public class TagMain {
    public static void main(String[] args) {
        Tag a = new Tag("x", 1);
        Tag b = new Tag("x", 2);
        System.out.println("broken: " + a.nameOnlyEquals(b));
        System.out.println("fixed: " + a.equals(b));
    }
}
```

The fixed version distinguishes the tags and hashes both fields consistently.

### 3.

```java title="LabelMain.java"
import java.util.Objects;
final class Label {
    private final String text;
    Label(String text) { this.text = text; }
    @Override public boolean equals(Object o) {
        if (!(o instanceof Label)) return false;
        return Objects.equals(text, ((Label) o).text);
    }
    @Override public int hashCode() { return Objects.hashCode(text); }
}
public class LabelMain {
    public static void main(String[] args) {
        Label a = new Label(null);
        System.out.println("nulls equal: " + a.equals(new Label(null)));
        System.out.println("different: " + a.equals(new Label("x")));
    }
}
```

`Objects.equals` handles `null`; `Objects.hashCode(null)` is `0`, so both agree.

## References

- [`java.lang.Object`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html)
- [`java.util.Objects`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html)
- [JLS §8.4.8 — Overriding and Hiding Methods](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [JLS §15.21.1 — Reference Equality Operators `==` and `!=`](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
- [JLS §4.3.2 — The Class `Object`](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)

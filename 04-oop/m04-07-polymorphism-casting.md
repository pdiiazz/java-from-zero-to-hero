---
id: m04-07-polymorphism-casting
module: m04-oop
part: inheritance
order: 7
title: Polymorphism and casting
since: java-1.0
java_version: 25
prerequisites: [m04-05-inheritance-super, m04-06-method-dispatch]
minutes: 30
---

## Why it exists

**Polymorphism** means "many forms": a variable of one declared type can refer to
objects of several runtime classes, and each responds to the same call in its
own way. Dispatch (`m04-06-method-dispatch`) is the mechanism; polymorphism is
what you get from using it. One method that accepts `Shape` can process squares
and rectangles without an `if` per kind.

Sometimes you need a subtype-only method. A **cast** asks Java to look at a
reference as another type. Casting *up* is always allowed; casting *down* is
checked at runtime and can throw `ClassCastException` (covered in
`m08-01-exceptions`).

## Syntax

```text title="Reference casts"
Shape s = new Square(3);                  // upcast: implicit, always safe
Square q = (Square) s;                    // downcast: explicit, checked at runtime
boolean isSquare = s instanceof Square;  // false for null or other types
```

The examples use `abstract int area();` — a declaration with no body that
subclasses must implement (covered in `m04-08-abstract-vs-interface`). The loop
is covered in `m02-06-loops`, arrays in `m02-07-arrays`.

```java title="Shapes.java"
abstract class Shape {
    private final String name;
    Shape(String name) { this.name = name; }
    String name() { return name; }
    abstract int area();
}

class Square extends Shape {
    private final int side;
    Square(int side) { super("square"); this.side = side; }
    @Override int area() { return side * side; }
    int side() { return side; }
}

class Rectangle extends Shape {
    private final int width;
    private final int height;
    Rectangle(int w, int h) { super("rectangle"); width = w; height = h; }
    @Override int area() { return width * height; }
}

class Circle extends Shape {
    private final int radius;
    Circle(int radius) { super("circle"); this.radius = radius; }
    @Override int area() { return (int) (Math.PI * radius * radius); }
    int radius() { return radius; }
}
```

## Examples

### One loop, many shapes

The array is typed `Shape`, so the loop uses only methods declared there.

```java title="ShapeMain.java"
public class ShapeMain {
    public static void main(String[] args) {
        Shape[] shapes = { new Square(3), new Rectangle(2, 4) };
        for (Shape s : shapes) {
            System.out.println(s.name() + "=" + s.area());
        }
    }
}
```

```text title="Output"
square=9
rectangle=8
```

Adding a new shape means writing a new class; this loop does not change.

### Downcast only after checking

`radius()` is declared on `Circle`, not `Shape`, so it needs a cast.

```java title="RadiusMain.java"
public class RadiusMain {
    public static void main(String[] args) {
        Shape s = new Circle(5);
        if (s instanceof Circle) {
            Circle c = (Circle) s;
            System.out.println("radius=" + c.radius());
        } else {
            System.out.println("not a circle");
        }
        Shape t = new Square(4);
        if (t instanceof Circle) {
            System.out.println("radius=" + ((Circle) t).radius());
        } else {
            System.out.println("not a circle");
        }
    }
}
```

```text title="Output"
radius=5
not a circle
```

Java 25 also allows `if (s instanceof Circle c)`, covered in
`m04-13-pattern-matching`.

### A cast that fails

```java title="BadCastMain.java"
public class BadCastMain {
    public static void main(String[] args) {
        Shape s = new Square(2);
        try {
            Circle c = (Circle) s;
            System.out.println("cast ok: " + c.radius());
        } catch (ClassCastException e) {
            System.out.println("bad cast: not a Circle");
        }
    }
}
```

```text title="Output"
bad cast: not a Circle
```

The compiler allows the cast because a `Shape` *could* be a `Circle`; the JVM
checks the object at runtime.

## Gotchas

**A cast does not convert an object.** It changes the type Java uses to view the
same object; no fields are rewritten.

**An upcast hides subtype methods.** After `Shape s = new Circle(5);` the call
`s.radius()` does not compile. Cast after an `instanceof` check.

**`instanceof null` is `false`.** Casting `null` itself is harmless, but calling a
method on it throws `NullPointerException`.

**Reference casts are not numeric conversions.** `(int) 3.9` truncates (covered
in `m02-04-conversions`); `(Circle) s` checks an object's type.

**Repeated downcasts are a design smell.** If everyone needs `radius()`, the
supertype is missing a method; add it there and let dispatch work.

## Exercises

### 1. Process a mixed array

Create `Shape[] items = { new Square(4), new Rectangle(3, 5) };` and print each
`name + "=" + area`.

```text title="Expected output"
square=16
rectangle=15
```

### 2. Guard a downcast

Given `Shape a = new Square(4);` and `Shape b = new Rectangle(2, 6);`, check
`instanceof Square` before casting. Print `side=4` for `a`, `not a square` for
`b`.

```text title="Expected output"
side=4
not a square
```

### 3. Downcast from `Object`

Given `Object value = "42";`, check for `String` and print `text=42`. Then use
`Object n = Integer.valueOf(7);` and print `not text` when it is not a `String`.

```text title="Expected output"
text=42
not text
```

## Solutions

### 1.

```java title="MixedMain.java"
public class MixedMain {
    public static void main(String[] args) {
        Shape[] items = { new Square(4), new Rectangle(3, 5) };
        for (Shape s : items) {
            System.out.println(s.name() + "=" + s.area());
        }
    }
}
```

One loop, written against `Shape`; dispatch picks the right `area()`.

### 2.

```java title="GuardMain.java"
public class GuardMain {
    public static void main(String[] args) {
        Shape a = new Square(4);
        Shape b = new Rectangle(2, 6);
        if (a instanceof Square) {
            System.out.println("side=" + ((Square) a).side());
        }
        if (b instanceof Square) {
            System.out.println("side=" + ((Square) b).side());
        } else {
            System.out.println("not a square");
        }
    }
}
```

`instanceof` prevents the failing cast before it happens.

### 3.

```java title="ObjectMain.java"
public class ObjectMain {
    public static void main(String[] args) {
        Object value = "42";
        if (value instanceof String) {
            System.out.println("text=" + (String) value);
        }
        Object n = Integer.valueOf(7);
        if (n instanceof String) {
            System.out.println("text=" + (String) n);
        } else {
            System.out.println("not text");
        }
    }
}
```

Assigning to `Object` is an upcast; the cast back is safe only in the guard.

## References

- [JLS §5.5 — Casting Contexts and Conversions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html)
- [JLS §15.20.2 — Type Comparison Operator `instanceof`](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
- [`java.lang.ClassCastException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ClassCastException.html)
- [`java.lang.Class`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Class.html)
- [`java.lang.Object`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html)

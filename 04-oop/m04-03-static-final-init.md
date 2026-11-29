---
id: m04-03-static-final-init
module: m04-oop
part: modeling
order: 3
title: static, final and initialization order
since: java-1.0
java_version: 25
prerequisites: [m04-01-classes-constructors, m04-02-encapsulation-access]
minutes: 30
---

## Why it exists

Some values belong to the class, not each object: a shared counter, a constant,
a helper that needs no object. `static` puts one copy on the class. `final`
means "assign once", so a field must be set by its declaration or by every
constructor and never assigned again. `static final` is the usual named
constant.

The **initialization order** matters: class state is set once, instance state is
set per object before the constructor body. That explains why a constructor can
use an initialized field, and why reading too early gives `0`, `false` or `null`.

## Syntax

```java title="Limits.java"
public class Limits {
    public static final int MAX = 100;
    private static int used;

    public void claim(int amount) { used += amount; }
    public static int used() { return used; }
}
```

`Limits.used()` calls a static method; it has no `this` and cannot read an
instance field without an object. Constants conventionally use UPPER_SNAKE_CASE.
A **blank final** has no initializer but must be assigned by each constructor:

```java title="Id.java"
public class Id {
    private final int number;
    public Id(int number) { this.number = number; }
    public int number() { return number; }
}
```

`final` stops rebinding a reference, not changing the object it refers to.
Arrays are covered in `m02-07-arrays`:

```java title="FinalArray.java"
void main() {
    final int[] scores = {1, 2};
    scores[0] = 9;                       // allowed: contents change
    // scores = new int[] {3, 4};        // would not compile
    System.out.println(scores[0] + "," + scores[1]);
}
```

Output: `9,2`. The order is:

1. Static fields and static blocks, in source order, on first active use.
2. For each `new`, memory becomes `0`, `false`, `null`.
3. The parent constructor runs (covered in `m04-05-inheritance-super`).
4. Instance field initializers and `{ ... }` blocks, in source order.
5. The rest of the constructor body.

## Examples

### Class state versus object state

Each `Visitor` gets its own id; `total` is shared because it is static.

```java title="VisitorMain.java"
class Visitor {
    private static int total;
    private final int id;
    Visitor() { id = ++total; }
    int id() { return id; }
    static int total() { return total; }
}

public class VisitorMain {
    public static void main(String[] args) {
        Visitor a = new Visitor();
        Visitor b = new Visitor();
        System.out.println("a=" + a.id());
        System.out.println("b=" + b.id());
        System.out.println("total=" + Visitor.total());
    }
}
```

```text title="Output"
a=1
b=2
total=2
```

`++total` adds one and returns the new value; all objects read the same slot.

### `final` protects the binding, not the contents

```java title="Scores.java"
public class Scores {
    public static void main(String[] args) {
        final int[] scores = {4, 5};
        scores[1] = 7;
        System.out.println("first=" + scores[0]);
        System.out.println("second=" + scores[1]);
    }
}
```

```text title="Output"
first=4
second=7
```

To fix the contents too, the type must be immutable (covered in
`m04-02-encapsulation-access`).

### Watch the order

Static code runs once; instance code runs per object before the constructor
body.

```java title="OrderMain.java"
class Order {
    static String stage = "static field";
    static { stage += " + static block"; }
    String step = "field";
    { step += " + instance block"; }
    Order() { step += " + constructor"; }
    String step() { return step; }
}

public class OrderMain {
    public static void main(String[] args) {
        System.out.println(Order.stage);
        System.out.println(new Order().step());
        System.out.println(new Order().step());
    }
}
```

```text title="Output"
static field + static block
field + instance block + constructor
field + instance block + constructor
```

## Gotchas

**Static members are shared.** Two objects do not get two copies of a static
field; use one only when a single class-wide value is intended.

**A static method has no `this`.** It cannot call an instance method without an
object. `main` is static (covered in `m00-01-run-java`).

**`final` on a reference is shallow.** A `final int[]` still allows element
changes; only rebinding is forbidden.

**Blank finals must be assigned on every path.** If one constructor forgets, the
whole class fails to compile.

**Do not call overridable methods from an initializer.** Instance initialization
runs after the parent constructor but before your constructor body (covered in
`m04-05-inheritance-super`).

## Exercises

### 1. Give each object a number

Write `Item` with `private static int next = 1;` and `private final int number;`.
Its no-argument constructor assigns `number = next++`. Print two items as
`first=1` and `second=2`.

```text title="Expected output"
first=1
second=2
```

### 2. Enforce a shared limit

Write `Seats` with `static final int CAPACITY = 100;` and private `int taken`.
`boolean reserve(int)` returns `false` without changing `taken` if the limit
would be exceeded, otherwise adds and returns `true`. Add `int taken()`. Reserve
`100`, then try `1`; print both results and the final count.

```text title="Expected output"
first: true
second: false
taken: 100
```

### 3. Predict the trace

Write `Trace` with `static String log = "S";`, a static block appending `"T"`,
instance field `String path = "F";`, an instance block appending `"I"`, and a
constructor appending `"C"`. Print `Trace.log` and one object's `path`.

```text title="Expected output"
ST FIC
```

## Solutions

### 1.

```java title="ItemMain.java"
class Item {
    private static int next = 1;
    private final int number;
    Item() { number = next++; }
    int number() { return number; }
}

public class ItemMain {
    public static void main(String[] args) {
        System.out.println("first=" + new Item().number());
        System.out.println("second=" + new Item().number());
    }
}
```

`next` lives on the class; `number` is fixed per object.

### 2.

```java title="SeatsMain.java"
class Seats {
    static final int CAPACITY = 100;
    private int taken;
    boolean reserve(int count) {
        if (taken + count > CAPACITY) return false;
        taken += count;
        return true;
    }
    int taken() { return taken; }
}

public class SeatsMain {
    public static void main(String[] args) {
        Seats s = new Seats();
        System.out.println("first: " + s.reserve(100));
        System.out.println("second: " + s.reserve(1));
        System.out.println("taken: " + s.taken());
    }
}
```

The rejected reservation leaves `taken` untouched because the check comes first.

### 3.

```java title="TraceMain.java"
class Trace {
    static String log = "S";
    static { log += "T"; }
    String path = "F";
    { path += "I"; }
    Trace() { path += "C"; }
    String path() { return path; }
}

public class TraceMain {
    public static void main(String[] args) {
        System.out.println(Trace.log + " " + new Trace().path());
    }
}
```

`ST` comes from the static field and block; `FIC` from field, instance block,
constructor.

## References

- [JLS §12.4 — Initialization of Classes and Interfaces](https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html)
- [JLS §12.5 — Creation of New Class Instances](https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html)
- [JLS §8.3.1.1 — static Fields](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [JLS §8.3.1.2 — `final` Fields](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [JLS §4.12.4 — `final` Variables](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)
- [`java.lang.Class`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Class.html)

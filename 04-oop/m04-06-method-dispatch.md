---
id: m04-06-method-dispatch
module: m04-oop
part: inheritance
order: 6
title: Method dispatch
since: java-1.0
java_version: 25
prerequisites: [m04-05-inheritance-super]
minutes: 25
---

## Why it exists

A variable has a **declared type** fixed at compile time; the object it refers to
has a **runtime class**. For an instance method, Java chooses the version to run
from the object, not the variable. That is **dynamic dispatch**. It lets code
written against a parent type get subclass behavior without knowing the subclass
— exactly why `alert.render()` called `EmailAlert`'s version in
`m04-05-inheritance-super`.

Static methods are chosen from the declared type (covered in
`m04-03-static-final-init`); fields are not dispatched at all.

## Syntax

`@Override` is a compiler-checked marker (annotations are covered in
`m05-04-annotations`); it turns a signature typo into a compile error.

```java title="Base.java"
class Base {
    String label() { return "base"; }        // overridable
    final String fixed() { return "fixed"; } // cannot override
    static String kind() { return "base kind"; } // hidden, not overridden
}
```

```java title="Child.java"
class Child extends Base {
    @Override
    String label() { return "child"; }
}
```

Rules: name and parameters must match; the return type may be a subtype
(covariant returns, covered in `m04-05-inheritance-super`); visibility cannot be
reduced; `private`, `static` and `final` methods cannot be overridden;
`super.method()` calls the parent's implementation. The declared type controls
which methods you may *call*: `Base b = new Child(); b.extra();` fails to compile
even if `Child` declares `extra()`.

## Examples

### The object decides which method runs

```java title="DispatchMain.java"
class Animal { String speak() { return "..."; } }
class Dog extends Animal {
    @Override String speak() { return "woof"; }
}
class Cat extends Animal {
    @Override String speak() { return "meow"; }
}

public class DispatchMain {
    public static void main(String[] args) {
        Animal a = new Dog();
        Animal b = new Cat();
        System.out.println(a.speak());
        System.out.println(b.speak());
    }
}
```

```text title="Output"
woof
meow
```

The compiler checks `speak()` against `Animal`; the JVM picks `Dog.speak()` or
`Cat.speak()` from the object.

### An inherited method calls the override

Dispatch also happens for calls inside inherited methods.

```java title="ReportMain.java"
class Report {
    String header() { return "Report"; }
    String body() { return "body"; }
    String render() { return header() + ": " + body(); }
}

class AuditReport extends Report {
    @Override String header() { return "Audit"; }
    @Override String body() { return super.body() + " (checked)"; }
}

public class ReportMain {
    public static void main(String[] args) {
        System.out.println(new Report().render());
        System.out.println(new AuditReport().render());
    }
}
```

```text title="Output"
Report: body
Audit: body (checked)
```

`AuditReport` inherits `render()`, but its unqualified `header()` and `body()`
calls dispatch to the overrides on `this`.

### Static methods are chosen by the variable type

```java title="StaticMain.java"
public class StaticMain {
    public static void main(String[] args) {
        Base x = new Child();
        System.out.println(x.kind());
        System.out.println(Child.kind());
        System.out.println(x.fixed());
    }
}
```

```text title="Output"
base kind
base kind
fixed
```

`x` is declared `Base`, so `x.kind()` runs `Base.kind()`; only `Child.kind()`
selects the hidden version.

## Gotchas

**Overriding is not overloading.** Same name, different parameters means a new
method; `@Override` catches it.

**`private` methods are not overridden.** A subclass method with the same
signature is a different method that happens to share the name.

**Visibility cannot be reduced.** A public parent method cannot become
package-private in the subclass; widening access is allowed.

**Fields are not dispatched.** If both classes declare `tag`, `Base b = new
Child(); b.tag` reads `Base`'s field. Keep fields private (covered in
`m04-02-encapsulation-access`).

**Do not call overridable methods from a constructor.** An override can observe
subclass fields still at defaults (covered in `m04-05-inheritance-super`).

## Exercises

### 1. Extend a greeting

Write `Greeter` with `String greet()` returning `"hello"` and `LoudGreeter`
overriding it to return `super.greet() + "!"`. Print both through `Greeter`
variables.

```text title="Expected output"
hello
hello!
```

### 2. Complete the override

`Device` has `String name()` returning `"device"`. `Sensor` declares `String
nmae()` returning `"sensor"`. Add the annotation that exposes the typo, fix the
spelling, and print both names.

```text title="Expected output"
device
sensor
```

### 3. Show static hiding

Write `Tool` with `static String version()` returning `"1"` and `NewTool` with
`static String version()` returning `"2"`. Declare `Tool t = new NewTool();` and
print `t.version()` and `NewTool.version()`.

```text title="Expected output"
1
2
```

## Solutions

### 1.

```java title="GreetMain.java"
class Greeter { String greet() { return "hello"; } }
class LoudGreeter extends Greeter {
    @Override String greet() { return super.greet() + "!"; }
}

public class GreetMain {
    public static void main(String[] args) {
        Greeter a = new Greeter();
        Greeter b = new LoudGreeter();
        System.out.println(a.greet());
        System.out.println(b.greet());
    }
}
```

Both calls are typed `Greeter`, but dispatch selects the override for `b`.

### 2.

```java title="SensorMain.java"
class Device { String name() { return "device"; } }
class Sensor extends Device {
    @Override String name() { return "sensor"; }
}

public class SensorMain {
    public static void main(String[] args) {
        Device d = new Device();
        Device s = new Sensor();
        System.out.println(d.name());
        System.out.println(s.name());
    }
}
```

`@Override` on `nmae()` fails to compile; fixing the spelling makes dispatch work.

### 3.

```java title="ToolMain.java"
class Tool { static String version() { return "1"; } }
class NewTool extends Tool { static String version() { return "2"; } }

public class ToolMain {
    public static void main(String[] args) {
        Tool t = new NewTool();
        System.out.println(t.version());
        System.out.println(NewTool.version());
    }
}
```

Static methods bind to the declared type; qualifying with `NewTool` selects the
hidden version.

## References

- [JLS §8.4.8 — Overriding and Hiding Methods](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [JLS §15.12 — Method Invocation Expressions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
- [`java.lang.Override`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Override.html)
- [JLS §8.4.8.3 — Requirements in Overriding and Hiding](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [`java.lang.Object`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html)

---
id: m05-05-reflection
module: m05-type-system
order: 5
title: Reflection
since: java-1.1
java_version: 25
prerequisites: [m05-03-erasure, m05-04-annotations, m08-01-exceptions]
minutes: 30
---

## Why it exists

Ordinary code names the classes it uses at compile time. Sometimes a program
must work with a class it was not written for: a tool that lists methods, a
loader that constructs objects by name, or a reader that looks for annotations
(`m05-04-annotations`). **Reflection** is the API for asking a running program
about its own classes and using the answers.

The starting point is a `Class` token. From it you reach constructors,
methods, fields and annotations. Reflection is slower and more fragile than
ordinary calls, so use it where the type really is unknown.

## Syntax

```java title="Tokens.java"
Class<?> token = String.class;                       // class literal
Class<?> same = "hello".getClass();                 // from an object
Class<?> loaded = Class.forName("java.lang.String"); // from a name; can throw
```

`Class<?>` uses a wildcard (`m05-02-wildcards`). `Class.forName` may throw
`ClassNotFoundException`; checking or declaring that failure is covered in
`m08-01-exceptions`.

```java title="Members.java"
type.getName();                  // fully qualified name
type.getMethods();               // public methods, including inherited
type.getDeclaredMethods();       // all methods declared here only
type.getDeclaredFields();        // fields declared here, any access level

Constructor<?> ctor = type.getConstructor(String.class);
Object instance = ctor.newInstance("Ada");
Method method = type.getMethod("greet");
Object result = method.invoke(instance);   // returns Object
```

Every operation can fail: the member may not exist, arguments may be wrong,
or a module may refuse deep reflection. Java modules (`m01-05-jpms`) matter
even when a member is found: `getDeclaredField` can succeed while
`setAccessible(true)` throws `InaccessibleObjectException` because the package
is not open. A named module needs `opens p;` (or `--add-opens`) for deep
reflection into package `p`; class-path code lives in the more permissive
unnamed module.

## Examples

### Class tokens and names

```java title="TokenDemo.java"
class TokenDemo {
    public static void main(String[] args) {
        System.out.println(String.class.getName());
        System.out.println(int.class.getName());
        System.out.println(String[].class.getSimpleName());
    }
}
```

```bash title="Shell"
javac -d out TokenDemo.java
java -cp out TokenDemo
```

```text title="Expected output"
java.lang.String
int
String[]
```

A class literal exists for primitives and arrays too: it is a token for the
type, not an instance of it.

### Construct an object and invoke a method

Exception handling is abbreviated with `throws Exception`
(`m08-01-exceptions`).

```java title="ReflectDemo.java"
import java.lang.reflect.Constructor;
import java.lang.reflect.Method;

class Greeter {
    private final String name;
    public Greeter(String name) { this.name = name; }

    @Deprecated
    public String greet() { return "Hello, " + name; }
}

class ReflectDemo {
    public static void main(String[] args) throws Exception {
        Class<?> type = Greeter.class;
        Constructor<?> ctor = type.getConstructor(String.class);
        Object greeter = ctor.newInstance("Ada");

        Method method = type.getMethod("greet");
        System.out.println(method.invoke(greeter));
        System.out.println("annotated: "
                + method.isAnnotationPresent(Deprecated.class));
    }
}
```

```text title="Expected output"
Hello, Ada
annotated: true
```

`getConstructor` matches parameter types, `newInstance` supplies `"Ada"`, and
`invoke` calls the method. `@Deprecated` has runtime retention, so the reader
can see it.

## Gotchas

**Public-and-inherited versus declared-only.** `getMethod("toString")` finds
`Object.toString`; `getDeclaredMethod("toString")` does not find it on a class
that does not declare it.

**Reflection throws checked exceptions.** Missing members produce
`NoSuchMethodException`, unknown names `ClassNotFoundException`, and an
exception thrown by the invoked method is wrapped in
`InvocationTargetException` — see `m08-01-exceptions`.

**Finding a member does not grant access.** In named modules `setAccessible`
can throw `InaccessibleObjectException`; `opens p;` permits deep reflection,
while `exports p;` does not (`m01-05-jpms`).

**Type arguments are erased.** Reflection on `List<String>` shows a raw
`List`; the argument is not stored in the object (`m05-03-erasure`).

**`invoke` returns `Object`.** A cast to the expected type is usually needed,
and a wrong expectation fails at run time. Prefer ordinary calls when the type
is known.

## Exercises

### 1. Print class names

Print `String.class.getName()`, `int.class.getName()` and
`String[].class.getSimpleName()` on separate lines.

```text title="Expected output"
java.lang.String
int
String[]
```

### 2. Create and call reflectively

Write `class Point` with public `Point(int x, int y)` and public
`String label()` returning `x + "," + y`. Without writing `new Point`, use
`getConstructor(int.class, int.class)`, `newInstance(2, 3)` and
`getMethod("label").invoke(...)` to print the label.

```text title="Expected output"
2,3
```

### 3. Respect a module boundary

A named module has package `app.internal`, neither exported nor opened. Name
the exception thrown when code in another module calls `setAccessible(true)`
on a private member there, and give the `module-info.java` line that permits
deep reflection to all modules.

```text title="Expected output"
InaccessibleObjectException
opens app.internal;
```

## Solutions

### 1.

```java title="TokenSolution.java"
class TokenSolution {
    public static void main(String[] args) {
        System.out.println(String.class.getName());
        System.out.println(int.class.getName());
        System.out.println(String[].class.getSimpleName());
    }
}
```

Each literal produces a `Class` object; `getSimpleName()` omits the package.

### 2.

```java title="ReflectPoint.java"
import java.lang.reflect.Constructor;
import java.lang.reflect.Method;

class Point {
    private final int x;
    private final int y;

    public Point(int x, int y) { this.x = x; this.y = y; }
    public String label() { return x + "," + y; }
}

class ReflectPoint {
    public static void main(String[] args) throws Exception {
        Constructor<?> ctor = Point.class.getConstructor(int.class, int.class);
        Object point = ctor.newInstance(2, 3);
        Method label = Point.class.getMethod("label");
        System.out.println(label.invoke(point));
    }
}
```

The constructor is selected by parameter types and given its arguments at
`newInstance`.

### 3.

```java title="module-info.java"
module app {
    opens app.internal;
}
```

`getDeclaredField` may return a `Field` object even in an encapsulated
package, but `setAccessible(true)` throws `InaccessibleObjectException`.
`opens` grants deep reflection without ordinary compile-time access; see
`m01-05-jpms`.

## References

- [`java.lang.Class`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Class.html)
- [`java.lang.Module`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Module.html)
- [`java.lang.reflect.Field`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/Field.html)
- [`java.lang.reflect.Method`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/Method.html)
- [`java.lang.reflect.Constructor`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/Constructor.html)
- [`java.lang.reflect.Proxy`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/Proxy.html)
- [`java.lang.InaccessibleObjectException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/InaccessibleObjectException.html)
- [`java.lang.reflect.InvocationTargetException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/InvocationTargetException.html)

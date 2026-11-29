---
id: m09-04-serialization
module: m09-io-and-files
order: 4
title: Serialization
since: java-1.1
java_version: 25
prerequisites: [m09-02-streams-charsets, m04-02-encapsulation-access]
minutes: 25
---

## Why it exists

Sometimes you need to save an **object**, not just a line of text: a small game
might save its player, score, and inventory together. Java serialization writes
an object graph into a binary stream so it can be written to a file and later
rebuilt as live objects. It has been part of Java since 1.1 and requires no
extra library.

It is also an older, Java-specific format. Bytes written by serialization are
not a general data-exchange format; use JSON (covered in `m09-05-json`) when
another language or a human needs to read the data. Most importantly,
deserialization can be dangerous with untrusted bytes. This topic explains both
how the mechanism works and how to restrict what it may instantiate.

## Syntax

A class opts in by implementing `Serializable`, a **marker interface**
(covered in `m04-08-abstract-vs-interface`) with no methods:

```java title="Point.java"
import java.io.Serializable;
class Point implements Serializable {
    private static final long serialVersionUID = 1L;
    int x;
    int y;
    Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
}
```

`serialVersionUID` is a version stamp. Declare it explicitly so a later edit to
the class does not silently change the expected version.

Write an object with `ObjectOutputStream` and rebuild it with
`ObjectInputStream`. Both wrap ordinary streams from `m09-02-streams-charsets`,
so try-with-resources applies:

```java title="WriteReadShape.java"
try (ObjectOutputStream out = new ObjectOutputStream(Files.newOutputStream(path))) {
    out.writeObject(new Point(3, 4));
}
try (ObjectInputStream in = new ObjectInputStream(Files.newInputStream(path))) {
    Point restored = (Point) in.readObject();
}
```

`readObject()` returns `Object`, so the cast (covered in
`m04-07-polymorphism-casting`) is required. It declares `IOException` and
`ClassNotFoundException` (covered in `m08-01-exceptions`).

Mark a field `transient` to leave it out of the stream:

```java title="TransientField.java"
transient String cache;
```

When the object is rebuilt, a transient reference field is `null`; a transient
`int` is `0`. Static fields are not saved either, because they belong to the
class rather than to one object.

## Examples

### 1. Round-trip an object

This program writes a `Point`, then reads it back in a separate stream. The
class is a top-level class beside the `public` class so the saved form contains
only `Point` state.

```java title="RoundTrip.java"
import java.io.*;
import java.nio.file.*;
class Point implements Serializable {
    private static final long serialVersionUID = 1L;
    int x, y;
    Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
}
public class RoundTrip {
    public static void main(String[] args) throws Exception {
        Path file = Path.of("point.bin");
        try (ObjectOutputStream out = new ObjectOutputStream(Files.newOutputStream(file))) {
            out.writeObject(new Point(3, 4));
        }
        try (ObjectInputStream in = new ObjectInputStream(Files.newInputStream(file))) {
            Point restored = (Point) in.readObject();
            IO.println(restored.x + "," + restored.y);
        }
    }
}
```

```bash title="Shell"
java RoundTrip.java
```

```text title="Expected output"
3,4
```

The binary file is not meant to be read by hand; the program that reads it must
have a compatible `Point` class on its class path.

### 2. `transient` resets a field

The `cache` field is useful while the program runs but should not be saved. On
reload it is `null`, while `name` survives.

```java title="Transient.java"
import java.io.*;
import java.nio.file.*;
class User implements Serializable {
    private static final long serialVersionUID = 1L;
    String name;
    transient String cache;
    User(String name, String cache) {
        this.name = name;
        this.cache = cache;
    }
}
public class Transient {
    public static void main(String[] args) throws Exception {
        Path file = Path.of("user.bin");
        try (ObjectOutputStream out = new ObjectOutputStream(Files.newOutputStream(file))) {
            out.writeObject(new User("Ada", "temp"));
        }
        try (ObjectInputStream in = new ObjectInputStream(Files.newInputStream(file))) {
            User restored = (User) in.readObject();
            IO.println(restored.name + " cache=" + restored.cache);
        }
    }
}
```

```bash title="Shell"
java Transient.java
```

```text title="Expected output"
Ada cache=null
```

If you need the cache back, rebuild it after loading; serialization does not
remember transient values.

### 3. Restrict which classes may be created

An `ObjectInputFilter` rejects classes that are not on your allow-list. The
pattern below permits `Point` and rejects other class descriptors. Here the
stream contains a `Secret`, so the read is rejected and prints a fixed message.

```java title="Filtered.java"
import java.io.*;
import java.nio.file.*;
class Point implements Serializable {
    private static final long serialVersionUID = 1L;
    int x;
    Point(int x) { this.x = x; }
}
class Secret implements Serializable {
    private static final long serialVersionUID = 1L;
}
public class Filtered {
    public static void main(String[] args) throws Exception {
        Path file = Path.of("filtered.bin");
        try (ObjectOutputStream out = new ObjectOutputStream(Files.newOutputStream(file))) {
            out.writeObject(new Secret());
        }
        try (ObjectInputStream in = new ObjectInputStream(Files.newInputStream(file))) {
            in.setObjectInputFilter(ObjectInputFilter.Config.createFilter("Point;!*"));
            try {
                in.readObject();
                IO.println("accepted");
            } catch (InvalidClassException e) {
                IO.println("rejected");
            }
        }
    }
}
```

```bash title="Shell"
java Filtered.java
```

```text title="Expected output"
rejected
```

This is a teaching-sized allow-list. A real filter also considers depth,
references, array sizes, and byte counts, and is tested against the exact
classes the application expects.

## Gotchas

**Never deserialize untrusted bytes.** A crafted stream can ask for classes
whose construction has side effects. Use an allow-list filter at minimum, and
prefer a data format such as JSON for data from outside your program.

**`Serializable` is a marker, not magic.** It has no methods. Every field value
in the object graph must itself be serializable (primitives are fine);
otherwise `writeObject` throws `NotSerializableException`.

**`serialVersionUID` is part of compatibility.** Removing a field or changing
its type without keeping a compatible version stamp can produce
`InvalidClassException` when reading older files.

**`transient` means skip and reset.** The saved stream has no value for that
field, so the rebuilt object gets the type's default value. It does not keep the
value that was in memory when you wrote the file.

**Static fields are never saved.** They belong to the class, not the instance.
Set them in initialization code instead of expecting them to come back from a
file.

**`readObject()` returns `Object`.** Cast to the expected type before using it.
A mismatched cast throws `ClassCastException`, and a missing class throws
`ClassNotFoundException`.

## Exercises

### 1. Round-trip a task

Write `TaskRoundTrip.java` with a `Task implements Serializable` class holding
`String label` and `int priority` and a `serialVersionUID`. Write
`new Task("write", 2)` to `task.bin`, read it back, and print
`label=write, priority=2` using the restored fields.

```text title="Expected output"
label=write, priority=2
```

### 2. Skip a temporary field

Write `SkipCache.java` with a `User implements Serializable` class containing
`String name` and `transient String cache`. Save `new User("Ada", "temp")`,
load it, and print `name` and `cache` as `name=Ada cache=null`.

```text title="Expected output"
name=Ada cache=null
```

### 3. Reject an unexpected class

Write `OnlyPoint.java` containing `Point implements Serializable` and
`Secret implements Serializable`. Save a `Secret`, set a filter allowing only
`Point` with `ObjectInputFilter.Config.createFilter("Point;!*")`, then attempt
to read. Catch `InvalidClassException` and print `rejected`.

```text title="Expected output"
rejected
```

## Solutions

### 1.

```java title="TaskRoundTrip.java"
import java.io.*;
import java.nio.file.*;
class Task implements Serializable {
    private static final long serialVersionUID = 1L;
    String label;
    int priority;
    Task(String label, int priority) {
        this.label = label;
        this.priority = priority;
    }
}
public class TaskRoundTrip {
    public static void main(String[] args) throws Exception {
        Path file = Path.of("task.bin");
        try (ObjectOutputStream out = new ObjectOutputStream(Files.newOutputStream(file))) {
            out.writeObject(new Task("write", 2));
        }
        try (ObjectInputStream in = new ObjectInputStream(Files.newInputStream(file))) {
            Task restored = (Task) in.readObject();
            IO.println("label=" + restored.label + ", priority=" + restored.priority);
        }
    }
}
```

The stream preserves both fields because the whole object graph is
serializable.

### 2.

```java title="SkipCache.java"
import java.io.*;
import java.nio.file.*;
class User implements Serializable {
    private static final long serialVersionUID = 1L;
    String name;
    transient String cache;
    User(String name, String cache) {
        this.name = name;
        this.cache = cache;
    }
}
public class SkipCache {
    public static void main(String[] args) throws Exception {
        Path file = Path.of("user.bin");
        try (ObjectOutputStream out = new ObjectOutputStream(Files.newOutputStream(file))) {
            out.writeObject(new User("Ada", "temp"));
        }
        try (ObjectInputStream in = new ObjectInputStream(Files.newInputStream(file))) {
            User restored = (User) in.readObject();
            IO.println("name=" + restored.name + " cache=" + restored.cache);
        }
    }
}
```

`cache` is absent from the stream, so it becomes `null` after loading.

### 3.

```java title="OnlyPoint.java"
import java.io.*;
import java.nio.file.*;
class Point implements Serializable {
    private static final long serialVersionUID = 1L;
}
class Secret implements Serializable {
    private static final long serialVersionUID = 1L;
}
public class OnlyPoint {
    public static void main(String[] args) throws Exception {
        Path file = Path.of("only.bin");
        try (ObjectOutputStream out = new ObjectOutputStream(Files.newOutputStream(file))) {
            out.writeObject(new Secret());
        }
        try (ObjectInputStream in = new ObjectInputStream(Files.newInputStream(file))) {
            in.setObjectInputFilter(ObjectInputFilter.Config.createFilter("Point;!*"));
            try {
                in.readObject();
                IO.println("accepted");
            } catch (InvalidClassException e) {
                IO.println("rejected");
            }
        }
    }
}
```

The filter sees `Secret`, which the pattern does not allow, so the read is
rejected before an instance is created.

## References

- [`java.io.Serializable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/Serializable.html)
- [`java.io.ObjectInputStream`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputStream.html)
- [`java.io.ObjectOutputStream`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectOutputStream.html)
- [`java.io.ObjectInputFilter`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputFilter.html)
- [Java Object Serialization Specification](https://docs.oracle.com/en/java/javase/25/docs/specs/serialization/index.html)
- [JEP 290 — Filter Incoming Serialization Data](https://openjdk.org/jeps/290)

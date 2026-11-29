---
id: m08-02-try-with-resources
module: m08-errors-and-resources
order: 2
title: try-with-resources
since: java-7
java_version: 25
prerequisites: [m08-01-exceptions, m04-01-classes-constructors]
minutes: 25
---

## Why it exists

A **resource** is something that must be released when you are done: a file
handle, a stream, or a database connection. If you forget to release it, the
program can run out of file handles. If an exception jumps out of the middle of
your code, a cleanup statement written at the end of the `try` block never
runs.

You already saw `finally` in `m08-01-exceptions`; it can close a resource, but
it is verbose, and a failure in the cleanup can hide the original failure.
Try-with-resources, added in Java 7, solves both problems: you declare the
resource in parentheses after `try`, and Java closes it automatically when the
block ends, even if the body throws.

## Syntax

A resource type implements `AutoCloseable`, an interface
(covered in `m04-08-abstract-vs-interface`) with one method,
`void close()`. A simple class (covered in `m04-01-classes-constructors`) can
implement it like this:

```java title="Resource.java"
class Resource implements AutoCloseable {
    public void close() {
        IO.println("closing");
    }
}
```

The `try` statement lists one or more resources. Separate several resource
declarations with semicolons:

```java title="TryWithResourcesShape.java"
try (Resource first = new Resource(); Resource second = new Resource()) {
    // use first and second
} catch (SomeException e) {
    // handle a failure from the body or from closing
}
```

At the end of the block, Java calls `close()` on `second` and then on `first`:
**reverse declaration order**. It happens when the body finishes normally, when
a `catch` is about to run, and when an exception is escaping to the caller.

Since Java 9, an existing effectively final variable can be listed by name
instead of being declared again:

```java title="ExistingResource.java"
Resource resource = new Resource();
try (resource) {
    // use the resource
}
```

"Effectively final" means you do not assign to `resource` again after creating
it. You may still call methods that change the object's internal state.

### What happens when `close()` fails

If the body throws, that exception is the **primary** exception. A failure from
`close()` is attached to it as a **suppressed** exception instead of replacing
it. Both are available to the catch block:

```text title="Suppressed exception flow"
body throws IllegalArgumentException   -> primary exception
close() throws IllegalStateException   -> attached with addSuppressed
e.getSuppressed()                      -> array of attached exceptions
```

This ordering preserves the reason the operation failed, while still recording
that cleanup had a problem too.

## Examples

### 1. Cleanup happens before the catch

The `Door` class prints when it opens and closes. The body throws after printing
`inside`; Java still closes the door before the catch prints the message.

```java title="DoorDemo.java"
class Door implements AutoCloseable {
    private final String name;
    Door(String name) {
        this.name = name;
        IO.println("open " + name);
    }
    public void close() {
        IO.println("close " + name);
    }
}
void main() {
    try (Door door = new Door("front")) {
        IO.println("inside");
        throw new IllegalStateException("oops");
    } catch (IllegalStateException e) {
        IO.println("caught " + e.getMessage());
    }
}
```

```bash title="Shell"
java DoorDemo.java
```

```text title="Expected output"
open front
inside
close front
caught oops
```

Without try-with-resources, the `close` line would have to go into a `finally`
block to get the same ordering.

### 2. Suppressed exceptions

Two `Leaky` resources both fail during `close()`. The body failure remains the
primary exception; the two close failures appear in `getSuppressed()` in reverse
close order.

```java title="SuppressedDemo.java"
class Leaky implements AutoCloseable {
    private final String name;
    Leaky(String name) {
        this.name = name;
    }
    public void close() {
        throw new IllegalStateException("close failed: " + name);
    }
}
void main() {
    try (Leaky first = new Leaky("first"); Leaky second = new Leaky("second")) {
        throw new IllegalArgumentException("body failed");
    } catch (IllegalArgumentException e) {
        IO.println("primary: " + e.getMessage());
        for (Throwable t : e.getSuppressed()) {
            IO.println("suppressed: " + t.getMessage());
        }
    }
}
```

```bash title="Shell"
java SuppressedDemo.java
```

```text title="Expected output"
primary: body failed
suppressed: close failed: second
suppressed: close failed: first
```

`second` is closed first, so its close failure is attached first.

### 3. A real file reader

`Path` (covered in `m09-01-path-files`), `BufferedReader`
(covered in `m09-02-streams-charsets`), and the UTF-8 charset
(covered in `m09-02-streams-charsets`) are used here a little early so you can
see a realistic resource. `Files.newBufferedReader` implements
`AutoCloseable`, so it belongs in the `try` parentheses.

```java title="ReadLines.java"
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
void main() throws IOException {
    Path path = Path.of("lines.txt");
    Files.writeString(path, "alpha\nbeta\n", StandardCharsets.UTF_8);
    try (BufferedReader reader = Files.newBufferedReader(path, StandardCharsets.UTF_8)) {
        String line;
        while ((line = reader.readLine()) != null) {
            IO.println(line);
        }
    }
}
```

```bash title="Shell"
java ReadLines.java
```

```text title="Expected output"
alpha
beta
```

The `throws IOException` on `main` is allowed because the launcher can report an
uncaught exception. In a larger program, you would usually catch the exception
and show a friendly message.

## Gotchas

**Closing happens even when the body throws.** That is the main point of the
feature. If creating a later resource fails, the resources already created are
still closed.

**Close order is reverse.** With `first; second`, `second` closes first. This
matters when one resource wraps another, such as a buffered writer wrapped
around a file writer.

**Close failures become suppressed exceptions.** Check `getSuppressed()` when
diagnosing a failure; a cleanup problem can explain a locked or corrupted file
even though the primary exception has a different message.

**The resource variable is effectively final inside `try`.** Assigning to it in
the body is a compile error. The object's methods may still change its state.

**Only `AutoCloseable` types can go in the parentheses.** A class with a
`close()` method that does not implement the interface does not qualify.
`java.io.Closeable` extends `AutoCloseable`, so most JDK streams and readers
work.

**`finally` still runs after automatic closing.** It runs once the resources
have been closed. Do not close the same resource again there unless you have a
specific reason; the double close is usually harmless but confusing.

## Exercises

### 1. Observe the lifecycle

Write `Window.java` with a class `Window implements AutoCloseable` whose
constructor prints `open` and whose `close()` prints `close`. In `main`, create
one inside try-with-resources and print `use` in the body.

```text title="Expected output"
open
use
close
```

### 2. Close two resources in reverse order

Write `Pair.java` with a class `Marker implements AutoCloseable` that takes a
`String` name, prints `open name` in its constructor and `close name` in
`close()`. Create `Marker("A")` and `Marker("B")` in one `try`, with no body
statements.

```text title="Expected output"
open A
open B
close B
close A
```

### 3. Count a suppressed exception

Write `CountSuppressed.java` with a class `Leaky implements AutoCloseable`
whose `close()` throws `new IllegalStateException("close failed")`. Throw
`new IllegalArgumentException("body failed")` from the `try` body. Catch
`IllegalArgumentException` and print `primary: body failed` and then
`suppressed count: 1` using `e.getSuppressed().length`.

```text title="Expected output"
primary: body failed
suppressed count: 1
```

### 4. Read a file with a resource

Write `TwoLines.java`. Create `Path.of("two.txt")`, write `"one\ntwo\n"` to it
with `Files.writeString` using `StandardCharsets.UTF_8`, then use
`Files.newBufferedReader(path, StandardCharsets.UTF_8)` in try-with-resources
and print each line returned by `readLine()`.

```text title="Expected output"
one
two
```

## Solutions

### 1.

```java title="Window.java"
class Window implements AutoCloseable {
    Window() {
        IO.println("open");
    }
    public void close() {
        IO.println("close");
    }
}
void main() {
    try (Window window = new Window()) {
        IO.println("use");
    }
}
```

The resource is opened before the body and closed when the body ends.

### 2.

```java title="Pair.java"
class Marker implements AutoCloseable {
    private final String name;
    Marker(String name) {
        this.name = name;
        IO.println("open " + name);
    }
    public void close() {
        IO.println("close " + name);
    }
}
void main() {
    try (Marker a = new Marker("A"); Marker b = new Marker("B")) {
        // no work needed
    }
}
```

Java closes the most recently declared resource first, so `B` closes before
`A`.

### 3.

```java title="CountSuppressed.java"
class Leaky implements AutoCloseable {
    public void close() {
        throw new IllegalStateException("close failed");
    }
}
void main() {
    try (Leaky leaky = new Leaky()) {
        throw new IllegalArgumentException("body failed");
    } catch (IllegalArgumentException e) {
        IO.println("primary: " + e.getMessage());
        IO.println("suppressed count: " + e.getSuppressed().length);
    }
}
```

The body exception stays primary; the close exception is attached to it as a
suppressed exception.

### 4.

```java title="TwoLines.java"
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
void main() throws IOException {
    Path path = Path.of("two.txt");
    Files.writeString(path, "one\ntwo\n", StandardCharsets.UTF_8);
    try (BufferedReader reader = Files.newBufferedReader(path, StandardCharsets.UTF_8)) {
        String line;
        while ((line = reader.readLine()) != null) {
            IO.println(line);
        }
    }
}
```

`readLine()` returns `null` after the last line, which ends the loop. The
automatic `close()` releases the file handle.

## References

- [JLS §14.15.3 — try-with-resources Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
- [`java.lang.AutoCloseable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/AutoCloseable.html)
- [`java.io.Closeable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/Closeable.html)
- [`java.lang.Throwable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html)
- [`Throwable.getSuppressed()`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html#getSuppressed--)
- [`java.nio.file.Files`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html)

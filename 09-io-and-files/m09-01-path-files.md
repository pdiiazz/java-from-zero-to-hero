---
id: m09-01-path-files
module: m09-io-and-files
order: 1
title: Paths and files
since: java-7
java_version: 25
prerequisites: [m08-01-exceptions, m08-02-try-with-resources]
minutes: 30
---

## Why it exists

Nearly every program touches files: it reads configuration, writes reports, or
lists a directory. The modern Java answer starts with two types from
`java.nio.file`: **`Path`** identifies where something lives, and **`Files`**
performs operations on that location. `Path` is an ordered sequence of names
such as `work/reports/2026.txt`; it is not just a string with slashes in it.

The older `java.io.File` class still exists, but it is a thin wrapper around a
pathname string and many of its methods return vague `boolean` results. New
code should lead with `Path` and `Files`. When an old API insists on a `File`,
convert at the boundary with `path.toFile()` (or `file.toPath()` in the other
direction). That is the whole migration story: build and combine paths with
`Path`, act on them with `Files`, and convert only where legacy code requires
it.

File operations can fail for reasons outside your program: permissions, a full
disk, a missing directory. Almost every `Files` method declares the checked
exception `IOException` (covered in `m08-01-exceptions`), so this topic assumes
you can catch it or declare `throws IOException`. Methods that return streams
must also be closed, so try-with-resources from `m08-02-try-with-resources` is
used below.

## Syntax

Create a path with `Path.of`, which joins separate name elements using the
platform's separator:

```java title="PathSyntax.java"
import java.nio.file.Path;
Path file = Path.of("work", "reports", "2026.txt");
Path absolute = file.toAbsolutePath();
Path simple = file.normalize();
Path sibling = file.getParent().resolve("summary.txt");
```

Useful `Path` questions include `getFileName()`, `getParent()`,
`toAbsolutePath()`, `normalize()`, `resolve(other)`, and `startsWith(other)`.
`resolve` treats the path it is called on as a directory and appends the
argument, so call `getParent().resolve(...)` to name a sibling of a file.

`Files` is a class of static methods. The common ones are:

```java title="FilesSyntax.java"
Files.exists(path);                       // boolean, true if the location exists
Files.createDirectories(path);            // create a directory and its parents
Files.writeString(path, text, charset);   // create or replace a text file
Files.readString(path, charset);          // read the whole text file
Files.copy(source, target);               // copy bytes and attributes
Files.move(source, target);               // move or rename
Files.deleteIfExists(path);               // delete if present, no exception if absent
```

For directories, `Files.newDirectoryStream` gives a closeable sequence of
entries; for larger walks, `Files.list` returns a `Stream<Path>`
(covered in `m07-02-stream-pipelines`) that must also be closed. Use
`StandardCharsets.UTF_8` (covered in `m09-02-streams-charsets`) when reading or
writing text so the bytes mean the same thing on every computer.

## Examples

### 1. Take a path apart and resolve a relative name

The output below uses `/` as the separator, as on Linux and macOS. On Windows,
the same program prints `\` between names. `normalize()` removes `..` segments
after resolution.

```java title="PathParts.java"
import java.nio.file.Path;
void main() {
    Path report = Path.of("work", "reports", "2026.txt");
    IO.println("path: " + report);
    IO.println("name: " + report.getFileName());
    IO.println("parent: " + report.getParent());
    Path archive = report.getParent().resolve("../archive/old.txt").normalize();
    IO.println("archive: " + archive);
}
```

```bash title="Shell"
java PathParts.java
```

```text title="Expected output"
path: work/reports/2026.txt
name: 2026.txt
parent: work/reports
archive: work/archive/old.txt
```

`resolve` appended `../archive/old.txt` to `work/reports`, producing
`work/reports/../archive/old.txt`; `normalize()` simplified that to
`work/archive/old.txt`.

### 2. Write and read a text file

`createDirectories` is safe to call repeatedly: it does nothing when the
directory already exists. `writeString` creates the file if needed and replaces
its previous content. `IO.print` is used here because `readString` keeps the
trailing newline from the file.

```java title="WriteRead.java"
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
void main() throws IOException {
    Path dir = Path.of("demo");
    Files.createDirectories(dir);
    Path file = dir.resolve("hello.txt");
    Files.writeString(file, "Hello\nFiles!\n", StandardCharsets.UTF_8);
    IO.print(Files.readString(file, StandardCharsets.UTF_8));
}
```

```bash title="Shell"
java WriteRead.java
```

```text title="Expected output"
Hello
Files!
```

### 3. List, copy, and delete

`Files.list` returns a stream that holds an open directory handle. Placing it
in try-with-resources closes that handle. Sorting before printing makes the
output predictable.

```java title="ListCopy.java"
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;
import java.util.stream.Stream;
void main() throws IOException {
    Path dir = Path.of("demo-dir");
    Files.createDirectories(dir);
    Files.writeString(dir.resolve("a.txt"), "A");
    Files.writeString(dir.resolve("b.txt"), "B");
    try (Stream<Path> entries = Files.list(dir)) {
        for (Path entry : entries.sorted().toList()) {
            IO.println("found: " + entry.getFileName());
        }
    }
    Path copy = dir.resolve("a-copy.txt");
    Files.copy(dir.resolve("a.txt"), copy, StandardCopyOption.REPLACE_EXISTING);
    IO.println("copy exists: " + Files.exists(copy));
    Files.delete(copy);
    IO.println("copy exists: " + Files.exists(copy));
}
```

```bash title="Shell"
java ListCopy.java
```

```text title="Expected output"
found: a.txt
found: b.txt
copy exists: true
copy exists: false
```

`REPLACE_EXISTING` makes the copy succeed even if `a-copy.txt` was left over
from an earlier run.

## Gotchas

**`Path` is not a string or a `File`.** `Path.of("a", "b")` builds two name
elements; printing a path uses the platform separator. Convert with
`toFile()` only when an older API requires `java.io.File`, and prefer `Files`
for new code.

**`resolve` appends, it does not replace.** Calling `file.resolve("other")`
puts `other` *inside* the directory named by `file`. To name a sibling, start
from `file.getParent()`.

**Absolute does not mean normalized.** `toAbsolutePath()` may keep `..`
segments. Call `normalize()` when you want a tidy path, and remember that
symlinks can still make two different paths refer to the same file.

**Missing files throw `IOException`.** `Files.readString` on a missing file
does not return `null`; it throws. `Files.exists` is a useful check, but another
process could delete the file immediately after the check.

**`writeString` replaces by default.** Use `StandardOpenOption.APPEND` if you
want to add text, and `Files.createDirectories` if the parent directory may not
exist yet.

**Streams from `Files` must be closed.** `Files.list`, `Files.walk`, and
`newDirectoryStream` hold operating-system handles. Keep them in
try-with-resources, or the program may fail with "too many open files" after
many calls.

## Exercises

### 1. Inspect and resolve

Write `Parts.java` that builds `Path.of("data", "input", "notes.txt")` and
prints `path:`, `name:`, and `parent:` on separate lines. Then print
`out: ` followed by `parent.resolve("../out/copy.txt").normalize()`. Paths are
shown with `/` separators.

```text title="Expected output"
path: data/input/notes.txt
name: notes.txt
parent: data/input
out: data/out/copy.txt
```

### 2. Write, then read

Write `RoundTrip.java`. Create `Path.of("demo2")`, call
`Files.createDirectories`, write `"Hello\nFiles!\n"` to `demo2/hello.txt` as
UTF-8, then print the contents with `IO.print` after reading them as UTF-8.

```text title="Expected output"
Hello
Files!
```

### 3. Copy and delete a file

Write `CopyDelete.java`. Create `source.txt` containing `data`, copy it to
`backup.txt` with `StandardCopyOption.REPLACE_EXISTING`, print
`backup: ` plus `Files.exists(backup)`, delete `backup`, and print the same line
again.

```text title="Expected output"
backup: true
backup: false
```

### 4. List sorted names

Write `SortedList.java`. Create directory `demo3` and files `b.txt`, `a.txt`,
and `c.txt` in it. Use `Files.list` in try-with-resources and print each
`entry.getFileName()` on its own line, prefixed with `found: `, in sorted
order.

```text title="Expected output"
found: a.txt
found: b.txt
found: c.txt
```

## Solutions

### 1.

```java title="Parts.java"
import java.nio.file.Path;
void main() {
    Path notes = Path.of("data", "input", "notes.txt");
    IO.println("path: " + notes);
    IO.println("name: " + notes.getFileName());
    IO.println("parent: " + notes.getParent());
    Path out = notes.getParent().resolve("../out/copy.txt").normalize();
    IO.println("out: " + out);
}
```

`resolve` adds to `data/input`; `normalize()` then removes the `..` segment.

### 2.

```java title="RoundTrip.java"
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
void main() throws IOException {
    Path dir = Path.of("demo2");
    Files.createDirectories(dir);
    Path file = dir.resolve("hello.txt");
    Files.writeString(file, "Hello\nFiles!\n", StandardCharsets.UTF_8);
    IO.print(Files.readString(file, StandardCharsets.UTF_8));
}
```

Explicit UTF-8 keeps the bytes identical on every platform.

### 3.

```java title="CopyDelete.java"
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;
void main() throws IOException {
    Path source = Path.of("source.txt");
    Files.writeString(source, "data");
    Path backup = Path.of("backup.txt");
    Files.copy(source, backup, StandardCopyOption.REPLACE_EXISTING);
    IO.println("backup: " + Files.exists(backup));
    Files.delete(backup);
    IO.println("backup: " + Files.exists(backup));
}
```

`REPLACE_EXISTING` makes repeated runs behave the same way.

### 4.

```java title="SortedList.java"
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.stream.Stream;
void main() throws IOException {
    Path dir = Path.of("demo3");
    Files.createDirectories(dir);
    Files.writeString(dir.resolve("b.txt"), "b");
    Files.writeString(dir.resolve("a.txt"), "a");
    Files.writeString(dir.resolve("c.txt"), "c");
    try (Stream<Path> entries = Files.list(dir)) {
        for (Path entry : entries.sorted().toList()) {
            IO.println("found: " + entry.getFileName());
        }
    }
}
```

The stream is closed by try-with-resources even if printing fails.

## References

- [`java.nio.file.Path`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Path.html)
- [`java.nio.file.Files`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html)
- [`java.nio.file.WatchService`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/WatchService.html)
- [`java.nio.file.attribute.BasicFileAttributes`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/attribute/BasicFileAttributes.html)
- [`java.io.File`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/File.html)
- [`java.nio.file.DirectoryStream`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/DirectoryStream.html)
- [`java.nio.file.StandardCopyOption`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/StandardCopyOption.html)
- [`java.nio.file.StandardOpenOption`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/StandardOpenOption.html)
- [JEP 400 — UTF-8 by Default](https://openjdk.org/jeps/400)

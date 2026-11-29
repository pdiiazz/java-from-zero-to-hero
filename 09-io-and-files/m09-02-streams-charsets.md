---
id: m09-02-streams-charsets
module: m09-io-and-files
order: 2
title: Streams and charsets
since: java-1.0
java_version: 25
prerequisites: [m09-01-path-files]
minutes: 30
---

## Why it exists

`Files.readString` in `m09-01-path-files` is convenient when a whole file fits
in memory. It is the wrong tool for a multi-gigabyte log file, a live network
connection, or binary data such as an image. Streams process data **piece by
piece**, so memory use stays small and work can begin before the input ends.

Java has two families:

```text title="Stream families"
bytes:  InputStream  -> OutputStream    images, compressed data, network payloads
chars:  Reader       -> Writer          text, decoded with a Charset
```

A **charset** is the mapping between characters and bytes. `UTF-8` can encode
every Unicode character and is the charset used throughout this course. Reading
bytes as if they were characters, or guessing the charset, produces garbled
text. Naming `StandardCharsets.UTF_8` explicitly makes your files portable.

All the streams here implement `AutoCloseable`, so they belong in
try-with-resources (covered in `m08-02-try-with-resources`). Their methods throw
the checked `IOException` (covered in `m08-01-exceptions`).

## Syntax

A buffered reader/writer pair handles text line by line:

```java title="BufferedTextShape.java"
Charset utf8 = StandardCharsets.UTF_8;
try (BufferedWriter writer = Files.newBufferedWriter(path, utf8)) {
    writer.write("first");
    writer.newLine();
}
try (BufferedReader reader = Files.newBufferedReader(path, utf8)) {
    String line;
    while ((line = reader.readLine()) != null) {
        IO.println(line);
    }
}
```

`readLine()` returns `null` after the last line. `newLine()` writes the
platform's line separator instead of assuming `\n`.

For binary data, use an input and output stream. `transferTo`, added in Java 9,
copies every remaining byte without a hand-written buffer:

```java title="ByteCopyShape.java"
try (InputStream in = Files.newInputStream(source);
     OutputStream out = Files.newOutputStream(target)) {
    long bytes = in.transferTo(out);
}
```

`Scanner` turns text into tokens such as numbers. It is handy for small, simple
inputs:

```java title="ScannerShape.java"
Scanner scanner = new Scanner("12 7\n");
int total = 0;
while (scanner.hasNextInt()) {
    total += scanner.nextInt();
}
```

For a **file-scoped** scanner, put it in try-with-resources so its underlying
file handle is released. For a scanner wrapping `System.in`, do **not** close
it: closing any `Scanner` closes its underlying input, and that would close
standard input for the entire JVM. Leave the console scanner open instead:

```java title="ConsoleScanner.java"
import java.util.Scanner;
void main() {
    Scanner console = new Scanner(System.in);
    IO.print("Name? ");
    String name = console.nextLine();
    IO.println("Hello, " + name);
    // No console.close(): it would close System.in for the whole JVM.
}
```

## Examples

### 1. Write text lines, then read them back

`BufferedWriter` buffers small writes; `newLine()` chooses the correct line
separator. `BufferedReader.readLine()` gives one line at a time, without the
separator.

```java title="Lines.java"
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
void main() throws IOException {
    Path file = Path.of("lines.txt");
    try (BufferedWriter writer = Files.newBufferedWriter(file, StandardCharsets.UTF_8)) {
        writer.write("alpha");
        writer.newLine();
        writer.write("beta");
        writer.newLine();
    }
    try (BufferedReader reader = Files.newBufferedReader(file, StandardCharsets.UTF_8)) {
        String line;
        while ((line = reader.readLine()) != null) {
            IO.println(line);
        }
    }
}
```

```bash title="Shell"
java Lines.java
```

```text title="Expected output"
alpha
beta
```

### 2. Copy bytes with `transferTo`

This is a binary copy: no charset is involved because the bytes are moved
unchanged. `hello` is five bytes in UTF-8, so the count is five.

```java title="ByteCopy.java"
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
void main() throws IOException {
    Path source = Path.of("source.bin");
    Path target = Path.of("target.bin");
    Files.writeString(source, "hello", StandardCharsets.UTF_8);
    long count;
    try (InputStream in = Files.newInputStream(source);
         OutputStream out = Files.newOutputStream(target)) {
        count = in.transferTo(out);
    }
    IO.println("copied " + count + " bytes");
    IO.println(Files.readString(target, StandardCharsets.UTF_8));
}
```

```bash title="Shell"
java ByteCopy.java
```

```text title="Expected output"
copied 5 bytes
hello
```

### 3. A file-scoped `Scanner`

Unlike the console scanner in the Syntax section, this scanner reads a file we
own, so closing it is both safe and desirable. `hasNextInt()` skips whitespace
and reports whether the next token is an integer.

```java title="FileScanner.java"
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Scanner;
void main() throws Exception {
    Path path = Path.of("numbers.txt");
    Files.writeString(path, "12 7\n");
    int total = 0;
    try (Scanner scanner = new Scanner(path, StandardCharsets.UTF_8)) {
        while (scanner.hasNextInt()) {
            total += scanner.nextInt();
        }
    }
    IO.println("total: " + total);
}
```

```bash title="Shell"
java FileScanner.java
```

```text title="Expected output"
total: 19
```

## Gotchas

**Bytes are not characters.** Use `InputStream`/`OutputStream` for binary data
and `Reader`/`Writer` for text. A fixed-size byte buffer can split a multi-byte
UTF-8 character in half; decoding through a `Reader` avoids that.

**Always name the charset for file text.** Use `StandardCharsets.UTF_8` rather
than the platform default. Java 18 made UTF-8 the default charset, but an
explicit charset documents your intent and works on older runtimes too.

**Never close a `Scanner` wrapping `System.in`.** Closing the scanner closes
standard input for the whole JVM, so later code cannot read from the console.
Leave a console scanner unclosed, or use a file-scoped scanner in
try-with-resources when you do want automatic closing.

**`readLine()` removes the line separator.** If you write each line back, call
`newLine()` rather than concatenating `\n`, or you may mix separators on
Windows.

**Closing a wrapper closes what it wraps.** Closing a `BufferedWriter`
automatically closes the underlying writer. Let try-with-resources close the
outer resource once; closing both by hand adds noise and can cause errors.

**`available()` is not the file length.** It reports bytes that can be read
without blocking right now, which may be zero. Use the value returned by
`read(...)`: `-1` means end of input.

## Exercises

### 1. Write and read two lines

Write `TwoLines.java`. Using `Files.newBufferedWriter` with UTF-8, write `alpha`
and `beta` as two lines with `newLine()`. Then read them with
`Files.newBufferedReader` and `readLine()`, printing one per line.

```text title="Expected output"
alpha
beta
```

### 2. Copy bytes and report the count

Write `CopyBytes.java`. Write `hello` as UTF-8 into `from.bin`, then copy it to
`to.bin` with `InputStream.transferTo` inside try-with-resources. Print
`copied 5 bytes` using the returned count, then print the text read back from
`to.bin` as UTF-8.

```text title="Expected output"
copied 5 bytes
hello
```

### 3. Sum integers with a file-scoped `Scanner`

Write `Sum.java`. Write `"12 7\n"` into `numbers.txt`, open it with
`new Scanner(path, StandardCharsets.UTF_8)` in try-with-resources, add every
token accepted by `hasNextInt()`, and print `total: 19`.

```text title="Expected output"
total: 19
```

### 4. Round-trip non-ASCII text

Write `Accent.java`. Write `café` to `accent.txt` as UTF-8 using
`Files.writeString`, then read it with `Files.readString` as UTF-8 and print it
with `IO.println`.

```text title="Expected output"
café
```

## Solutions

### 1.

```java title="TwoLines.java"
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
void main() throws IOException {
    Path file = Path.of("lines.txt");
    try (BufferedWriter writer = Files.newBufferedWriter(file, StandardCharsets.UTF_8)) {
        writer.write("alpha");
        writer.newLine();
        writer.write("beta");
        writer.newLine();
    }
    try (BufferedReader reader = Files.newBufferedReader(file, StandardCharsets.UTF_8)) {
        String line;
        while ((line = reader.readLine()) != null) {
            IO.println(line);
        }
    }
}
```

`newLine()` writes a separator; `readLine()` strips it, so the printed lines
have no extra blank line.

### 2.

```java title="CopyBytes.java"
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
void main() throws IOException {
    Path from = Path.of("from.bin");
    Path to = Path.of("to.bin");
    Files.writeString(from, "hello", StandardCharsets.UTF_8);
    long count;
    try (InputStream in = Files.newInputStream(from);
         OutputStream out = Files.newOutputStream(to)) {
        count = in.transferTo(out);
    }
    IO.println("copied " + count + " bytes");
    IO.println(Files.readString(to, StandardCharsets.UTF_8));
}
```

`transferTo` returns the number of bytes copied, which is five for `hello` in
UTF-8.

### 3.

```java title="Sum.java"
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Scanner;
void main() throws Exception {
    Path path = Path.of("numbers.txt");
    Files.writeString(path, "12 7\n");
    int total = 0;
    try (Scanner scanner = new Scanner(path, StandardCharsets.UTF_8)) {
        while (scanner.hasNextInt()) {
            total += scanner.nextInt();
        }
    }
    IO.println("total: " + total);
}
```

This scanner owns a file, so try-with-resources is correct here. A scanner on
`System.in` would be left open instead.

### 4.

```java title="Accent.java"
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
void main() throws IOException {
    Path path = Path.of("accent.txt");
    Files.writeString(path, "café", StandardCharsets.UTF_8);
    IO.println(Files.readString(path, StandardCharsets.UTF_8));
}
```

Using the same explicit charset on both sides makes the round-trip lossless.

## References

- [`java.io.InputStream`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/InputStream.html)
- [`java.io.OutputStream`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/OutputStream.html)
- [`java.io.Reader`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/Reader.html)
- [`java.io.Writer`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/Writer.html)
- [`java.io.BufferedReader`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/BufferedReader.html)
- [`java.util.Scanner`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Scanner.html)
- [`java.nio.charset.Charset`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/charset/Charset.html)
- [`java.nio.charset.StandardCharsets`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/charset/StandardCharsets.html)
- [`java.io.BufferedWriter`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/BufferedWriter.html)
- [`InputStream.transferTo`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/InputStream.html#transferTo-java.io.OutputStream-)
- [JEP 400 — UTF-8 by Default](https://openjdk.org/jeps/400)

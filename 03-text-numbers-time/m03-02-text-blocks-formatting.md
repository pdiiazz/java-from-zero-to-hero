---
id: m03-02-text-blocks-formatting
module: m03-text-numbers-time
order: 2
title: Text blocks and formatting
since: java-15
java_version: 25
prerequisites: [m03-01-string]
minutes: 25
---

## Why it exists

A multi-line string written with `"..."` needs `\n` for every line break, escaped quotes, and several `+` operators. The result is hard to read and easy to get wrong. A **text block** lets you write the text the way you want it to look, and the compiler removes the indentation that only exists to align the source code. Text blocks became a permanent language feature in Java 15 (JEP 378), so they need no preview flag in Java 25.

A text block is still an ordinary `String`. Once you have one, the methods from `m03-01-string` work on it. The other half of this topic is **formatting**: inserting values into a pattern with `%s`, `%d` and friends, and choosing a `Locale` so that decimal separators and grouping are deliberate rather than accidental.

## Syntax

A text block starts with three double quotes, a newline, the content, and a
closing three-quote delimiter:

```java title="TextBlockShape.java"
String page = """
        <html>
          <body>Hello</body>
        </html>
        """;
```

The closing `"""` is on its own line here, so the value ends with a newline. If you place it at the end of the last content line, the value does not end with a newline. The compiler strips the common leading indentation from all content lines, including the line with the closing delimiter; the result keeps the relative indentation you wrote.

Inside a text block:

```text title="Text block escapes"
\"      a double quote (only needed when three in a row would be ambiguous)
\s      a single space, useful at the end of a line
\       line continuation: removes the newline that follows
%%      a literal percent sign when formatting
```

For formatted output, Java uses a **format string** with conversion specifiers:

```java title="Formatting shape"
String line = String.format(Locale.ROOT, "%s: %d items, %.2f EUR", "Ada", 3, 12.5);
// "Ada: 3 items, 12.50 EUR"
String padded = String.format(Locale.ROOT, "|%5s|%05d|", "x", 7);
// "|    x|00007|"
```

| Specifier | Meaning | Example input | Result |
| --------- | ------- | ------------- | ------ |
| `%s` | string | `"Ada"` | `Ada` |
| `%d` | decimal integer | `7` | `7` |
| `%.2f` | floating point, 2 decimals | `12.5` | `12.50` |
| `%n` | platform line separator | — | newline |
| `%%` | literal percent | — | `%` |

`String.formatted(args...)` is shorthand for `String.format(this, args...)`; it uses the **default locale**. For numbers that must look the same on every machine, prefer `String.format(Locale.ROOT, ...)`. `NumberFormat` handles locale-specific number and currency display when you want the reader's conventions instead.

## Examples

### 1. Write markup without escapes

```java title="Page.java"
void main() {
    String html = """
            <html>
              <body>Hello</body>
            </html>
            """;
    IO.print(html);
    IO.println("---");
}
```

```bash title="Shell"
java Page.java
```

```text title="Expected output"
<html>
  <body>Hello</body>
</html>
---
```

The source indentation is removed, but the two spaces before `<body>` are relative indentation and remain. `IO.print` does not add a newline; the text block already ends with one because the closing delimiter is on its own line.

### 2. Format with a chosen locale

```java title="Receipt.java"
import java.util.Locale;

void main() {
    String line = String.format(Locale.ROOT,
            "Order %s: %d items, %.2f EUR", "A-1", 3, 12.5);
    IO.println(line);
    IO.println(String.format(Locale.ROOT, "|%5s|%05d|", "x", 7));
}
```

```bash title="Shell"
java Receipt.java
```

```text title="Expected output"
Order A-1: 3 items, 12.50 EUR
|    x|00007|
```

`%.2f` rounds to two decimal places. `%5s` right-aligns a string in five characters; `%05d` pads an integer with leading zeroes. `Locale.ROOT` keeps the decimal point as `.` even if the computer is configured for a comma locale.

### 3. Format into a builder and display a number

```java title="Numbers.java"
import java.text.NumberFormat;
import java.util.Formatter;
import java.util.Locale;

void main() {
    StringBuilder sb = new StringBuilder();
    new Formatter(sb, Locale.ROOT).format("id=%d; name=%s", 42, "Ada");
    IO.println(sb.toString());
    IO.println(NumberFormat.getNumberInstance(Locale.US).format(1234567.5));
}
```

```bash title="Shell"
java Numbers.java
```

```text title="Expected output"
id=42; name=Ada
1,234,567.5
```

`Formatter` can write to a `StringBuilder`, which is useful when the formatted pieces are part of a larger document (the builder itself is covered in `m03-01-string`). `NumberFormat` inserts grouping separators according to the locale you pass; with `Locale.US` the separator is a comma.

## Gotchas

**The closing delimiter controls the trailing newline.** With `"""` on its own line, the content ends with `\n`. With `"""` immediately after the last word, it does not. If output has an extra blank line, move the closing delimiter.

**Indentation is stripped, relative indentation is kept.** The compiler finds the common whitespace prefix of the content lines and the closing delimiter and removes it. Adding spaces to only one content line changes that line's output; aligning the closing delimiter differently can remove more than you expected.

**`formatted` uses the default locale.** `"%.2f".formatted(12.5)` prints `12,50` on a German-configured machine and `12.50` on a US one. Use `String.format(Locale.ROOT, ...)` for stable machine output, and pass an explicit locale for human-facing text.

**A literal percent sign is `%%`.** A single `%` starts a conversion, so `"50%".formatted()` is a format error. Write `"50%%".formatted()` to get `50%`.

**Backslash at a line end joins lines.** A `\` immediately before the newline inside a text block removes that newline. It is handy for long commands, but surprising if you intended a line break.

**`NumberFormat` is not for exact money.** It formats a `double` for display; it does not fix binary floating-point rounding. Use `BigDecimal` from `m03-03-bigdecimal-biginteger` for amounts, then format its string form.

## Exercises

### 1. Write a two-line card

Write `Card.java` with a text block containing exactly:

```text title="Expected output"
Name: Ada
Role: Reader
```

Print it with `IO.print` so no extra newline is added.

### 2. Format a receipt line

Write `Price.java` that uses `String.format(Locale.ROOT, ...)` to print one line with a name, an integer count and a price to two decimals:

```text title="Expected output"
Ada: 3 items at 2.50 EUR
```

### 3. Escape inside a text block

Write `Quote.java` with a text block that prints a line containing a double quote and ends that line with one trailing space. Wrap the printed value in square brackets so the space is visible.

```text title="Expected output"
[she said "hi" ]
```

### 4. Format numbers for a reader

Write `Grouping.java` that formats `1234567.5` with `NumberFormat.getNumberInstance(Locale.US)` and prints the result.

```text title="Expected output"
1,234,567.5
```

## Solutions

### 1.

```java title="Card.java"
void main() {
    String card = """
            Name: Ada
            Role: Reader
            """;
    IO.print(card);
}
```

The closing delimiter is on its own line, so the value ends with a newline; `IO.print` adds nothing.

### 2.

```java title="Price.java"
import java.util.Locale;

void main() {
    IO.println(String.format(Locale.ROOT,
            "%s: %d items at %.2f EUR", "Ada", 3, 2.5));
}
```

`Locale.ROOT` guarantees the decimal point, and `%.2f` supplies the second decimal digit.

### 3.

```java title="Quote.java"
void main() {
    String line = """
            she said "hi"\s""";
    IO.println("[" + line + "]");
}
```

`\s` supplies the trailing space. The closing delimiter is on the same line, so the value has no final newline; the doubled quotes would only need escaping
if three appeared in a row.

### 4.

```java title="Grouping.java"
import java.text.NumberFormat;
import java.util.Locale;

void main() {
    IO.println(NumberFormat.getNumberInstance(Locale.US).format(1234567.5));
}
```

`Locale.US` chooses comma grouping and a dot decimal separator; another locale would produce different punctuation.

## References

- [JEP 378 — Text Blocks](https://openjdk.org/jeps/378)
- [`java.lang.String`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html)
- [`java.util.Formatter`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Formatter.html)
- [`java.util.Locale`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Locale.html)
- [`java.text.NumberFormat`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/NumberFormat.html)
- [JLS §3.10.6 — Escape Sequences](https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html)

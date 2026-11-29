---
id: m03-01-string
module: m03-text-numbers-time
order: 1
title: Strings
since: java-1.0
java_version: 25
prerequisites: [m02-01-primitives, m02-02-variables-scope]
minutes: 30
---

## Why it exists

Almost every program reads, cleans, compares or prints text. Java represents text with `String`, an object from `java.lang` that holds a sequence of UTF-16 code units. A **string literal** such as `"hello"` creates a `String` object; you do not need `new` for ordinary text.

The most important fact for a beginner is that `String` is **immutable**. Once created, its contents never change. Methods such as `strip()`, `toUpperCase(...)` and `replace(...)` return a *new* `String`; they never edit the one you called them on. That makes strings safe to share between threads and simple to reason about, but it also means you must keep the returned value.

Strings are also the bridge between human text and the rest of the program: numbers become strings for display (`String.valueOf(42)`), and strings become numbers when parsed (`Integer.parseInt("42")`, covered in `m02-03-numbers`). This topic covers the everyday String API, how Java counts Unicode characters, and when to use `StringBuilder` instead of repeated `+`.

## Syntax

```java title="Common String operations"
String a = "  Ada  ";
String b = a.strip();                    // "Ada" — new object
int n = b.length();                      // 3
char first = b.charAt(0);                // 'A' — a UTF-16 code unit
String tail = b.substring(1);            // "da" — end index is exclusive
boolean hit = b.contains("d");           // true
String loud = b.toUpperCase(Locale.ROOT); // "ADA" — locale matters
String pair = b + " " + "Lovelace";      // concatenation
```

The useful methods fall into small groups:

| Group | Methods | What they answer |
| ----- | ------- | ---------------- |
| Inspect | `length()`, `isEmpty()`, `isBlank()`, `charAt(i)` | How big? Is it empty or only whitespace? What is at an index? |
| Search | `indexOf(x)`, `contains(x)`, `startsWith(x)`, `endsWith(x)` | Where is a piece of text? |
| Transform | `strip()`, `toLowerCase(locale)`, `toUpperCase(locale)`, `replace(a,b)`, `repeat(n)` | Give me a changed copy. |
| Slice | `substring(from)`, `substring(from,to)` | Give me a part; `to` is **exclusive**. |
| Split | `split(regex)`, `lines()` | Break into pieces. `split` takes a regular expression (`m03-04-regex`). |
| Convert | `valueOf(x)`, `parseInt`, `toCharArray()` | Move between text and other types. |

`strip()` removes leading and trailing whitespace; unlike the older `trim()`, it understands Unicode whitespace. `isBlank()` is true for `""` and for `"   "`, while `isEmpty()` is true only for `""`.

For Unicode beyond the Basic Multilingual Plane, such as emoji, use code
points rather than `char` indexes:

```java title="Code points"
String s = "A😀B";
int units = s.length();                 // 4: the emoji takes two char slots
int points = (int) s.codePoints().count(); // 3: A, emoji, B
int emoji = s.codePointAt(1);           // 128512, the emoji's code point
```

`codePoints()` returns a stream (covered in `m07-02-stream-pipelines`); the cast to `int` is safe here because a string has a finite length.

When you append many pieces, use `StringBuilder`:

```java title="StringBuilder shape"
StringBuilder sb = new StringBuilder();
sb.append("order ");
sb.append(42);
IO.println(sb.toString());    // order 42
```

`append` accepts any type and returns the same builder, so calls can be chained. `toString()` makes the finished `String`.

## Examples

### 1. Methods return new values

```java title="Immutable.java"
import java.util.Locale;

void main() {
    String raw = "  Ada  ";
    String clean = raw.strip();
    String loud = clean.toUpperCase(Locale.ROOT);

    IO.println("[" + raw + "] [" + clean + "]");
    IO.println(loud);
}
```

```bash title="Shell"
java Immutable.java
```

```text title="Expected output"
[  Ada  ] [Ada]
ADA
```

`raw` never changes: `strip()` creates `clean`, and `toUpperCase` creates `loud`. If you ignore the return value, the original text stays as it was.

### 2. Count characters the way Unicode does

```java title="Unicode.java"
void main() {
    String s = "A😀B";
    IO.println("units=" + s.length());
    IO.println("points=" + s.codePoints().count());
    IO.println("emoji=" + s.codePointAt(1));
}
```

```bash title="Shell"
java Unicode.java
```

```text title="Expected output"
units=4
points=3
emoji=128512
```

The emoji is one visible character but two UTF-16 code units. `length()` counts units; `codePoints().count()` counts characters as people usually think of them. Use code-point methods when indexes must match displayed characters.

### 3. Build a list without repeated concatenation

```java title="BuildLine.java"
void main() {
    StringBuilder sb = new StringBuilder();
    for (int i = 1; i <= 4; i++) {          // loop covered in m02-06-loops
        if (i > 1) {
            sb.append("|");
        }
        sb.append(i);
    }
    IO.println(sb.toString());
}
```

```bash title="Shell"
java BuildLine.java
```

```text title="Expected output"
1|2|3|4
```

The builder is changed in place, so appending inside the loop does not create a fresh string on every step. The conditional separator avoids a trailing `|`.

## Gotchas

**`==` compares references, not text.** Two separately built strings with the same letters can be different objects. Use `s.equals(t)` for equality, and `s.equalsIgnoreCase(t)` when case must be ignored. Literals are *interned* (the JVM reuses one object for the same literal), which makes `==` appear to work until a string comes from input or a builder.

**Ignoring a return value loses the change.** `raw.strip();` on its own line does nothing useful. Every transformation returns a new string that you must assign or print. This is the same immutability rule that makes `String` safe to share.

**`length()` is not a character count for emoji.** `charAt(i)` returns a UTF-16 code unit, so an emoji occupies two indexes. Printing `s.charAt(1)` for an emoji shows only half of the pair. Use `codePointAt`, `codePoints()` and `offsetByCodePoints` when supplementary characters are possible.

**`split` takes a regular expression.** `"one.two".split(".")` returns an empty array because `.` means "any character" in a regex. To split on a literal dot, write `"one.two".split("\\.")`; see `m03-04-regex`.

**Case conversion needs a locale.** `"i".toUpperCase()` returns `I` in most places but `İ` in Turkish locale. For file names, identifiers and machine output, pass `Locale.ROOT` explicitly. For text shown to a person, choose the person's locale on purpose.

**`+` inside a loop is wasteful.** Each concatenation can copy both operands. `StringBuilder` keeps one buffer and appends to it; use it whenever the number of pieces is not known before the loop starts.

## Exercises

### 1. Normalize a name

Write `Normalize.java` that takes `"  ada  "`, strips the whitespace and converts the result to upper case with `Locale.ROOT`. Print `NORMALIZED=` followed by the result.

Expected output after `java Normalize.java`:

```text title="Expected output"
NORMALIZED=ADA
```

### 2. Count units and code points

Write `Count.java` that defines `String s = "A😀";` and prints the number of UTF-16 units and the number of code points, using the exact labels shown.

```text title="Expected output"
units=3
points=2
```

### 3. Join numbers with a builder

Write `Join.java` that uses `StringBuilder` and a loop to append the numbers 1, 2 and 3 separated by `-`, with no trailing separator. Print the result.

```text title="Expected output"
1-2-3
```

## Solutions

### 1.

```java title="Normalize.java"
import java.util.Locale;

void main() {
    String name = "  ada  ".strip().toUpperCase(Locale.ROOT);
    IO.println("NORMALIZED=" + name);
}
```

Both calls return new strings, so chaining them works: `strip()` produces `"ada"`, then `toUpperCase` produces `"ADA"`.

### 2.

```java title="Count.java"
void main() {
    String s = "A😀";
    IO.println("units=" + s.length());
    IO.println("points=" + s.codePoints().count());
}
```

`length()` counts two units for the emoji plus the `A`; `codePoints()` counts the emoji once.

### 3.

```java title="Join.java"
void main() {
    StringBuilder sb = new StringBuilder();
    for (int i = 1; i <= 3; i++) {
        if (i > 1) {
            sb.append("-");
        }
        sb.append(i);
    }
    IO.println(sb.toString());
}
```

The separator is added only before the second and later numbers, so there is no trailing `-`.

## References

- [`java.lang.String`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html)
- [`java.lang.StringBuilder`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html)
- [`java.lang.CharSequence`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/CharSequence.html)
- [`java.lang.Character`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Character.html)
- [JLS §3.10.5 — String Literals](https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html)
- [JLS §3.10.6 — Escape Sequences](https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html)
- [`java.util.Locale`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Locale.html)

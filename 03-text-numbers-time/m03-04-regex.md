---
id: m03-04-regex
module: m03-text-numbers-time
order: 4
title: Regular expressions
since: java-1.4
java_version: 25
prerequisites: [m03-01-string]
minutes: 30
---

## Why it exists

Checking whether a string is a date, pulling the year out of a file name, or replacing every number with a mask are all **pattern** problems. Writing them with `indexOf` and `substring` produces long, fragile code. A **regular expression** (regex) is a small language for describing text patterns; Java's `java.util.regex` package compiles a pattern once and then applies it to many strings.

A regex is not a general parser, and it is not readable by magic. Its value is in short, well-bounded jobs: validation, extraction and simple replacement. This topic teaches the pieces you will actually use, how `Pattern` and `Matcher` work together, and why `String.split` is a regex operation even when you only want a literal dot.

## Syntax

The two main classes are `Pattern` (a compiled regex) and `Matcher` (one search
against one string):

```java title="Pattern and Matcher"
import java.util.regex.Pattern;
import java.util.regex.Matcher;

Pattern date = Pattern.compile("\\d{4}-\\d{2}-\\d{2}");
Matcher m = date.matcher("issued 2026-11-29");
boolean found = m.find();        // true: a match exists somewhere
String whole = m.group();        // "2026-11-29"
```

Because Java string literals process backslashes first, a regex `\d` must be written `"\\d"` in Java source. This double escaping is the most common beginner error in regex code.

| Piece | Meaning | Example |
| ----- | ------- | ------- |
| `d` (written `\d`) | one digit | `\\d` |
| `w`, `s` | word character, whitespace | `\\w+`, `\\s*` |
| `.` | any character except a line terminator | `a.b` |
| `[abc]`, `[^abc]` | one of these, or not one of these | `[0-9]` |
| `+`, `*`, `?` | one or more, zero or more, zero or one | `\\d+` |
| `{n}`, `{n,m}` | exactly n, or between n and m | `\\d{4}` |
| `^`, `$` | start and end of input | `^\\d{5}$` |
| `( ... )` | capture group | `(\\d{4})` |
| `(?<name> ... )` | named capture group | `(?<year>\\d{4})` |
| `|` | alternation | `cat|dog` |

Testing methods differ in strictness:

```text title="Matcher methods"
matches()   entire input must match the pattern
find()      searches for the next match anywhere in the input
lookingAt() the input must start with a match
```

Groups let you reuse parts of a match. Use `m.group(1)` for the first parenthesized group, or `m.group("year")` for a named group. Flags such as `Pattern.CASE_INSENSITIVE` and `Pattern.MULTILINE` are passed as the second argument to `Pattern.compile`.

`String` also has regex-powered convenience methods: `replaceAll(regex, replacement)`, `replaceFirst(...)`, `split(regex)` and `matches(regex)`. They compile the pattern each time, so keep a `Pattern` when you use the same regex in a loop.

## Examples

### 1. Extract named groups from a sentence

```java title="Dates.java"
import java.util.regex.Matcher;
import java.util.regex.Pattern;

void main() {
    Pattern date = Pattern.compile(
            "(?<year>\\d{4})-(?<month>\\d{2})-(?<day>\\d{2})");
    Matcher m = date.matcher("issued 2026-11-29 by ops");

    IO.println("find=" + m.find());
    IO.println("whole=" + m.group());
    IO.println("year=" + m.group("year"));
    IO.println("month=" + m.group("month"));
    IO.println("matches=" + date.matcher("2026-11-29").matches());
}
```

```bash title="Shell"
java Dates.java
```

```text title="Expected output"
find=true
whole=2026-11-29
year=2026
month=11
matches=true
```

`find()` locates the date inside a longer sentence; `matches()` on a separate matcher succeeds because that input is the whole date. Named groups make the code self-documenting: `group("year")` is clearer than `group(1)`.

### 2. Split on a literal dot

```java title="SplitDots.java"
import java.util.Arrays;

void main() {
    String version = "1.2.25";
    IO.println("wrong=" + Arrays.toString(version.split(".")));
    IO.println("right=" + Arrays.toString(version.split("\\.")));
}
```

```bash title="Shell"
java SplitDots.java
```

```text title="Expected output"
wrong=[]
right=[1, 2, 25]
```

`String.split` takes a **regular expression**. In a regex, `.` means "any character", so every character is a separator and only empty strings remain; Java then drops trailing empty strings, leaving an empty array. To match a literal dot, escape it as `\\.` in Java source. For a longer literal string, `Pattern.quote(text)` escapes every regex metacharacter for you.

### 3. Replace every match

```java title="Mask.java"
import java.util.regex.Pattern;

void main() {
    Pattern digits = Pattern.compile("\\d+");
    IO.println(digits.matcher("order 42, item 7").replaceAll("#"));
    IO.println("quoted=" + Pattern.quote("a+b"));
}
```

```bash title="Shell"
java Mask.java
```

```text title="Expected output"
order #, item #
quoted=\Qa+b\E
```

`\\d+` matches one or more consecutive digits, so `42` and `7` are each replaced once. `Pattern.quote("a+b")` produces a regex that matches the literal text `a+b`, including the plus sign.

## Gotchas

**Java escapes and regex escapes stack.** The regex for a digit is `\d`, but the Java literal is `"\\d"`. Four backslashes in source (`"\\\\"`) mean one literal backslash in the text being matched. When a pattern does not match, print the regex and check the backslashes first.

**`matches()` is not `find()`.** `matches()` requires the whole input to fit, so a pattern for a date will reject `"issued 2026-11-29"`. Use `find()` when the pattern may appear inside a larger string, and anchor with `^` and `$` when you mean the entire input.

**`split` takes a regular expression, so escape a literal dot.** Calling `"one.two".split(".")` uses `.` as "any character" and returns an empty array. Write `"one.two".split("\\.")`, or use `Pattern.quote(".")` if the separator is built at run time.

**Greedy quantifiers take more than you expect.** `.*` consumes as much as it can, so `<(.+)>` on `<a><b>` captures `a><b`, not `a`. Prefer a narrower class such as `[^>]+` when you mean "up to the next `>`".

**Nested quantifiers can backtrack catastrophically.** A pattern such as `(a+)+b` makes the engine try exponentially many ways to split a long run of `a`s when `b` is missing. Keep patterns linear where possible; never build a regex from untrusted input without bounding its length.

**Regex is not an HTML or JSON parser.** It cannot reliably handle nesting, alternate valid formats and escaped delimiters. Use a real parser for those formats; `m09-05-json` covers JSON in this course.

**Replacement text has its own escapes.** In `replaceAll`, `$1` means group 1 and `\` escapes the next character. If the replacement comes from user input, wrap it with `Matcher.quoteReplacement(text)` so a `$` is treated literally.

## Exercises

### 1. Validate a postcode

Write `Postcode.java` that uses `matches()` with `^\\d{5}$` to test the string `"28001"` and prints `valid=` followed by the boolean result.

```text title="Expected output"
valid=true
```

### 2. Extract named fields

Write `Invoice.java` that applies `(?<year>\\d{4})-(?<seq>\\d{4})` to `invoice-2026-0042` with `find()`, then prints `year=` and `seq=` on separate lines using named groups.

```text title="Expected output"
year=2026
seq=0042
```

### 3. Split a version string correctly

Write `Version.java` that splits `"1.2.25"` on a literal dot and prints the result with `Arrays.toString`.

```text title="Expected output"
[1, 2, 25]
```

### 4. Mask digits

Write `Hide.java` that uses `Pattern.compile("\\d+")` and `replaceAll("#")` on `call 555-0134`, then prints the result.

```text title="Expected output"
call ###-####
```

## Solutions

### 1.

```java title="Postcode.java"
void main() {
    IO.println("valid=" + "28001".matches("^\\d{5}$"));
}
```

`^` and `$` anchor the pattern to the whole string; `\\d{5}` requires exactly five digits.

### 2.

```java title="Invoice.java"
import java.util.regex.Matcher;
import java.util.regex.Pattern;

void main() {
    Pattern p = Pattern.compile("(?<year>\\d{4})-(?<seq>\\d{4})");
    Matcher m = p.matcher("invoice-2026-0042");
    if (m.find()) {
        IO.println("year=" + m.group("year"));
        IO.println("seq=" + m.group("seq"));
    }
}
```

`find()` skips the `invoice-` prefix; the two named groups capture the parts after it.

### 3.

```java title="Version.java"
import java.util.Arrays;

void main() {
    IO.println(Arrays.toString("1.2.25".split("\\.")));
}
```

The backslash turns the regex metacharacter `.` into a literal dot. Using `split(".")` would return an empty array.

### 4.

```java title="Hide.java"
import java.util.regex.Pattern;

void main() {
    Pattern digits = Pattern.compile("\\d+");
    IO.println(digits.matcher("call 555-0134").replaceAll("#"));
}
```

`\\d+` matches each run of digits, so `555` and `0134` are replaced separately while the hyphen stays.

## References

- [`java.util.regex.Pattern`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/Pattern.html)
- [`java.util.regex.Matcher`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/Matcher.html)
- [`java.util.regex.PatternSyntaxException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/PatternSyntaxException.html)
- [`java.lang.String`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html)
- [JLS §3.10.6 — Escape Sequences](https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html)

---
id: m12-01-feature-map
module: m12-language-evolution
order: 1
title: Java feature map
since: java-25
java_version: 25
prerequisites: [m01-04-releases, m11-05-virtual-threads]
minutes: 25
---

## Why it exists

By the time you reach this point you have seen language syntax, libraries, the
platform and concurrency. A new feature can be introduced in more than one
place: a JEP announces it, the API docs describe it, and this course teaches it
in one particular topic. This topic is a **map**, not another feature list. It
answers one question: *where do I learn this?*

The map has two jobs. First, it avoids repetition: `java.time` is taught once in
`m03-05-datetime`, not again in every topic that uses a date. Second, it makes
migration easier: when you meet code written for Java 8 or Java 21, you can see
which topic explains the modern replacement. Java 25 LTS is the baseline;
preview and incubating features are deliberately kept in
`appendix-preview-features`.

## Syntax

A map row has three parts: a need or feature, the topic id that introduces it,
and a short description of what that topic covers.

```text title="Map row format"
need or feature -> topic id -> what you learn there
```

```bash title="Look up a topic in this repo"
grep -R "title: Virtual threads" -l .      # find the file by its title
grep -R "virtual threads" -l .              # find every place that mentions it
```

Use the **id** as the stable reference. Titles can be reworded; a topic id such
as `m11-05-virtual-threads` does not change.

### Platform and fundamentals

| Need | Topic id |
| ---- | -------- |
| Run Java, JShell, compact source files, `IO` | `m00-01-run-java` |
| Design goals, SE vs editions | `m01-01-design-goals` |
| Bytecode and the JVM | `m01-02-jvm-bytecode` |
| Memory and garbage collection | `m01-03-memory-and-gc` |
| Releases, LTS, preview lifecycle, reading JEPs | `m01-04-releases` |
| Modules and module import declarations | `m01-05-jpms` |
| Gradle snippets (no build project) | `m01-06-gradle` |
| Primitives, variables, operators, conversions | `m02-01-primitives`, `m02-02-variables-scope`, `m02-03-numbers`, `m02-04-conversions` |
| Conditionals, switch, loops, arrays | `m02-05-conditionals`, `m02-06-loops`, `m02-07-arrays` |

### Text, objects and types

| Need | Topic id |
| ---- | -------- |
| Strings, text blocks, formatting | `m03-01-string`, `m03-02-text-blocks-formatting` |
| Exact numbers, regex, dates and zones | `m03-03-bigdecimal-biginteger`, `m03-04-regex`, `m03-05-datetime` |
| Classes, access, `static`, object contract | `m04-01-classes-constructors`, `m04-02-encapsulation-access`, `m04-03-static-final-init`, `m04-04-object-contract` |
| Inheritance, dispatch, polymorphism | `m04-05-inheritance-super`, `m04-06-method-dispatch`, `m04-07-polymorphism-casting` |
| Interfaces, nested types, sealed types | `m04-08-abstract-vs-interface`, `m04-09-nested-inner-anonymous`, `m04-10-sealed` |
| Records, enums, pattern matching | `m04-11-records`, `m04-12-enums`, `m04-13-pattern-matching` |
| Generics, wildcards, erasure, annotations, reflection | `m05-01-generics`, `m05-02-wildcards`, `m05-03-erasure`, `m05-04-annotations`, `m05-05-reflection` |

### Libraries and runtime

| Need | Topic id |
| ---- | -------- |
| Collection contracts, implementations, ordering, iteration, `Optional` | `m06-01-collection-contracts` through `m06-05-optional` |
| Lambdas, streams, collectors, parallelism | `m07-01-lambdas` through `m07-04-stream-parallelism` |
| Exceptions, try-with-resources | `m08-01-exceptions`, `m08-02-try-with-resources` |
| Paths, streams, NIO, serialization, JSON, HTTP | `m09-01-path-files` through `m09-06-http` |
| JDBC | `m10-01-jdbc` |
| Threads, memory model, synchronization, executors | `m11-01-threads`, `m11-02-memory-model`, `m11-03-synchronization`, `m11-04-executors` |
| Virtual threads, scoped values | `m11-05-virtual-threads`, `m11-06-scoped-values` |
| SOLID, patterns, logging and diagnostics, testing | `m13-01-solid`, `m13-02-design-patterns`, `m13-03-logging-diagnostics`, `m13-04-testing` |
| Preview and incubating features | `appendix-preview-features` |

### Release anchors

These are landmarks for reading older code, not a complete changelog. Read
`m01-04-releases` for how to confirm a feature's real status.

| Release | Landmark | Topic id |
| ------- | -------- | -------- |
| Java 8 | lambdas, streams, `java.time` | `m07-01-lambdas`, `m07-02-stream-pipelines`, `m03-05-datetime` |
| Java 9 | module system | `m01-05-jpms` |
| Java 11 | HTTP client, `String.strip` and `lines` | `m09-06-http`, `m03-01-string` |
| Java 15 | text blocks | `m03-02-text-blocks-formatting` |
| Java 16/17 | records, sealed classes | `m04-11-records`, `m04-10-sealed` |
| Java 21 | virtual threads | `m11-05-virtual-threads` |
| Java 25 | compact source files, instance `main`, `IO`, module imports, flexible constructor bodies | `m00-01-run-java`, `m01-05-jpms`, `m04-01-classes-constructors` |

## Examples

### 1. Find the home of a constructor feature

```bash title="Shell"
grep -R "title: try-with-resources" -l .
```

```text title="Expected output"
./08-errors-and-resources/m08-02-try-with-resources.md
```

The file stem is the topic id: `m08-02-try-with-resources`. Code that uses
`try (...)` should send a beginner to that topic, not to a short aside inside
another one.

### 2. Follow a modern feature to its topic

```bash title="Shell"
grep -R "title: Virtual threads" -l .
```

```text title="Expected output"
./11-concurrency/m11-05-virtual-threads.md
```

This is also why `m12-01-feature-map` lists `m11-05-virtual-threads` as a
prerequisite: the map makes more sense once you have seen the feature it points
to.

### 3. Classify a feature by track

```text title="Lookup"
structured concurrency -> preview API -> appendix-preview-features
```

```text title="Expected output"
appendix-preview-features
```

A feature can be real, documented and still not belong on the main track.
`m01-04-releases` explains the flags; the appendix explains what is worth
tracking.

## Gotchas

**A JEP number is not a release number.** JEP 512 is a feature delivered in
Java 25; the number identifies a proposal, not a version. Check `Status` and
`Release` on the JEP page before saying "this arrived in Java N".

**The map points to the introduction, not every use.** `record` is introduced
in `m04-11-records` and used again in later topics. Search results may list
many files; the map names the one that teaches the construct.

**Preview and incubating features live in the appendix.** They are disabled by
default or kept outside Java SE. The main track stays on Java 25 final
features; see `appendix-preview-features`.

**`since` is an API fact, not a teaching order.** `m13-04-testing` has
`since: java-8` because of the Java `assert` statement, but the topic is taught
last because good design comes before testing.

**Older examples still appear in the wild.** `Date`, `Calendar` and
`SimpleDateFormat` are legacy; the modern home for those questions is
`m03-05-datetime`. Likewise, old `Thread` examples point to
`m11-01-threads`, while new code usually starts at `m11-05-virtual-threads`.

**A build tool is not a feature of the language.** Gradle is documented as
snippets in `m01-06-gradle`; this course does not create a build project. Use
the map to find the explanation, then consult the tool's own docs for a real
build.

## Exercises

### 1. Locate exact arithmetic

Which topic introduces `BigDecimal`? Give the id only.

```text title="Expected output"
m03-03-bigdecimal-biginteger
```

### 2. Locate sealed types

Which topic introduces `sealed` classes and interfaces? Give the id only.

```text title="Expected output"
m04-10-sealed
```

### 3. Choose the right track

Where does this course discuss the preview API for structured concurrency?

```text title="Expected output"
appendix-preview-features
```

### 4. Trace a Java 8 library

Which topic teaches the `java.time` library that arrived in Java 8?

```text title="Expected output"
m03-05-datetime
```

## Solutions

### 1.

```bash title="Shell"
grep -R "title: BigDecimal and BigInteger" -l .
```

The matching file is `03-text-numbers-time/m03-03-bigdecimal-biginteger.md`,
so the stable id is `m03-03-bigdecimal-biginteger`. Exact decimal arithmetic is
taught there, not in `m02-03-numbers`.

### 2.

```bash title="Shell"
grep -R "title: Sealed classes and interfaces" -l .
```

The file stem is `m04-10-sealed`. Sealed hierarchies are an OOP topic because
they restrict which subclasses may exist.

### 3.

Look at the "Preview and incubating features" row of the map. It points to
`appendix-preview-features`; no main-track topic teaches that API.

### 4.

The release anchor table associates Java 8 with `java.time` and points to
`m03-05-datetime`. That topic introduces `Instant`, `LocalDate`,
`ZonedDateTime` and their formatters in one place.

## References

- [JEP index](https://openjdk.org/jeps/0)
- [Java Language Specification, Java SE 25 Edition](https://docs.oracle.com/javase/specs/jls/se25/html/index.html)
- [Java SE 25 API specification](https://docs.oracle.com/en/java/javase/25/docs/api/)
- [JEP 12 — Preview Features](https://openjdk.org/jeps/12)
- [JEP 3 — JDK Release Process](https://openjdk.org/jeps/3)

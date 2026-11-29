---
id: appendix-preview-features
module: m12-language-evolution
order: 2
title: Preview features worth tracking
since: java-25
java_version: 25
prerequisites: [m12-01-feature-map]
minutes: 25
---

## Why it exists

Some JDK changes are real, documented and still not safe to treat as permanent.
A **preview feature** is fully specified but ships disabled; it may change or
disappear in the next release. An **incubating API** lives in a module whose
name starts with `jdk.incubator` and is explicitly outside Java SE for now.
`m01-04-releases` explains the lifecycle and the JEP header; this appendix is
where those features are tracked so they never leak into the main track.

The Java 25 baseline of this course uses final features only. That includes JEP
511 (module import declarations), JEP 512 (compact source files and instance
`main`) and JEP 513 (flexible constructor bodies): all three are delivered in
Java 25 and need no preview flag. The items below are different — they require
opt-in and are listed here for awareness, not for daily use.

## Syntax

The two opt-in mechanisms are not interchangeable:

```bash title="Preview and incubator flags"
javac --release 25 --enable-preview Demo.java   # preview language/API
java --enable-preview Demo                      # same release, same flag
java --add-modules jdk.incubator.vector Demo    # incubating API, not preview
```

| Feature | Java 25 JEP | Status | Stable neighbour |
| ------- | ----------- | ------ | ---------------- |
| Primitive types in patterns, `instanceof` and `switch` | [JEP 507](https://openjdk.org/jeps/507) | third preview | `m04-13-pattern-matching`, `m02-05-conditionals` |
| Structured concurrency (`StructuredTaskScope`) | [JEP 505](https://openjdk.org/jeps/505) | fifth preview | `m11-04-executors`, `m11-05-virtual-threads` |
| Stable values | [JEP 502](https://openjdk.org/jeps/502) | preview | `m04-03-static-final-init` |
| Vector API | [JEP 508](https://openjdk.org/jeps/508) | tenth incubator | `m02-03-numbers`, `m02-07-arrays` |
| Foreign Function & Memory API | [JEP 454](https://openjdk.org/jeps/454) | final since Java 22 | advanced boundary, not on the main track |
| Class-File API | [JEP 484](https://openjdk.org/jeps/484) | final since Java 24 | `m01-02-jvm-bytecode` |

The last two rows are kept because they show up in discussions of preview
features: earlier rounds were preview or incubating. Their Java 25 status is
**final**, so do not describe them as preview today.

## Examples

### 1. Read the status before calling something preview

```text title="JEP 502 header (abridged)"
JEP 502: Stable Values (Preview)
Type: Feature
Scope: SE
Status: Closed / Delivered
Release: 25
Summary: Introduce an API for stable values ... This is a preview API.
```

```text title="Interpretation"
Delivered in Java 25, but the Summary says preview API:
opt in with --enable-preview; not on the main track.
```

`Closed / Delivered` means the JEP was implemented in the stated release. It
does **not** mean permanent. The word "preview" in the title or summary is the
signal that matters.

### 2. Use the right opt-in

```bash title="Shell pattern (no preview source in this course)"
javac --release 25 --enable-preview StableValueDemo.java
java --enable-preview StableValueDemo
javac --add-modules jdk.incubator.vector VectorDemo.java
```

```text title="Expected outcome"
preview code needs --enable-preview at compile time and run time
incubator code needs --add-modules jdk.incubator.vector
```

The flags must be present on the same JDK release. A class file compiled with
preview on Java 25 is not meant to run on Java 21 or a later feature release.
This course contains no preview source to compile; the commands show the
pattern only.

### 3. Map a preview feature back to stable knowledge

```text title="Lookup"
JEP 505 Structured Concurrency -> what should I learn first?
```

```text title="Expected output"
m11-04-executors -> m11-05-virtual-threads -> appendix-preview-features
```

`StructuredTaskScope` builds on tasks and threads you already know from those
topics. Learning the stable model first makes later preview changes easier to
understand.

## Gotchas

**Preview is not "experimental VM option".** `--enable-preview` is a language
and API contract; `-XX:+UnlockExperimentalVMOptions` is a HotSpot flag with a
completely different meaning. See `m01-04-releases` for the distinction.

**Incubator modules use `--add-modules`.** The Vector API lives in
`jdk.incubator.vector`. `--enable-preview` does not add that module, and
`--add-modules` does not enable a preview language feature.

**JEP numbers do not indicate stability.** JEP 511, 512 and 513 are final in
Java 25; JEP 502 and 505 are preview in Java 25; JEP 508 is incubating in Java
25. Read the title, `Status`, `Release` and `Summary` rather than guessing from
the number.

**Preview code can change between releases.** A JEP may be re-previewed with a
new number and small API changes. Recompile when you move to a new JDK, and
read the "History" section of the JEP.

**Do not ship preview class files as a library.** Preview class files carry a
special minor version; a later JDK can reject them. Keep preview experiments
in separate, disposable code.

**The stable neighbour is not the preview feature.** Reading
`m11-05-virtual-threads` does not teach `StructuredTaskScope`; it teaches the
foundation that makes the preview API meaningful. The appendix never replaces
the main-track topic.

## Exercises

### 1. Classify JEP 502

Is the API in JEP 502 final, preview or incubating in Java 25? Answer with one
word.

```text title="Expected output"
preview
```

### 2. Pick the Vector API flag

Which single flag adds the incubating Vector API module at compile time? Give
the flag and module name.

```text title="Expected output"
--add-modules jdk.incubator.vector
```

### 3. Choose a track

Where does this course discuss primitive types in patterns (JEP 507)? Give the
topic id.

```text title="Expected output"
appendix-preview-features
```

### 4. Recognize a final feature

JEP 512 delivered compact source files and instance `main` in Java 25. Which
main-track topic teaches them?

```text title="Expected output"
m00-01-run-java
```

## Solutions

### 1.

The JEP title is "Stable Values (Preview)" and its summary says "This is a
preview API". `Status: Closed / Delivered` only tells you it shipped in Java
25.

### 2.

```bash title="Shell"
javac --add-modules jdk.incubator.vector VectorDemo.java
```

Incubating APIs live in named modules; they are not enabled by
`--enable-preview`.

### 3.

`appendix-preview-features`. The stable pattern-matching material is in
`m04-13-pattern-matching`, but JEP 507 itself is preview and stays here.

### 4.

`m00-01-run-java`. JEP 512 is final in Java 25, so it belongs on the main track
and runs without preview flags.

## References

- [JEP 507 — Primitive Types in Patterns, instanceof, and switch](https://openjdk.org/jeps/507)
- [JEP 505 — Structured Concurrency](https://openjdk.org/jeps/505)
- [JEP 502 — Stable Values](https://openjdk.org/jeps/502)
- [JEP 508 — Vector API](https://openjdk.org/jeps/508)
- [JEP 454 — Foreign Function and Memory API](https://openjdk.org/jeps/454)
- [JEP 484 — Class-File API](https://openjdk.org/jeps/484)
- [JEP 12 — Preview Features](https://openjdk.org/jeps/12)
- [JEP 511 — Module Import Declarations](https://openjdk.org/jeps/511)
- [JEP 512 — Compact Source Files and Instance Main Methods](https://openjdk.org/jeps/512)
- [JEP 513 — Flexible Constructor Bodies](https://openjdk.org/jeps/513)

---
id: m01-04-releases
module: m01-the-platform
order: 4
title: Releases and LTS
since: java-25
java_version: 25
prerequisites: [m01-01-design-goals]
minutes: 25
---

## Why it exists

"Java 25" can mean three different things: a version of the *Java SE Platform
Specification*, a feature release of a *JDK*, or a particular vendor's build.
The specification (JLS, JVMS, and the API specification) defines what a
conforming implementation must do. OpenJDK is the open-source implementation and
the reference implementation of that platform. Vendors such as Oracle build JDK
distributions from the same OpenJDK code; they may differ in packaging,
licensing, support commitments, and bundled tooling, but a conforming build
implements the same Java SE 25 language and libraries. `java --version` reports
the implementation you are running, not the specification you are coding to.

Platform editions sit above that distinction. **Java SE** is the standard
platform this course teaches. **Java EE**, now **Jakarta EE**, is a family of
enterprise specifications built on Java SE; it is not a different Java language
or a required JDK. Older material may also mention Java ME for constrained
devices. Most job postings saying "Java" mean Java SE plus libraries or a
framework, not a separate edition.

Releases follow a time-based model. JEP 3 starts a new JDK feature release every
six months. JEP 322 defines a version string whose update counter advances
quarterly, so a feature line receives periodic bug and security fixes. Some
feature releases are designated **LTS** (long-term support): Oracle's roadmap
lists 8, 11, 17, 21 and 25 as LTS, with future LTS releases every two years (the
next planned one is Java 29 in September 2027). This course targets Java 25 LTS.

Two kinds of change need extra care. A **preview feature** is fully specified
and implemented but not yet permanent; it ships disabled and may change or
disappear in the next release. An **incubating API** lives outside Java SE in a
`jdk.incubator` module. Neither belongs on this course's main track. JEPs
(JDK Enhancement Proposals) are the public record of proposed and delivered
changes; reading one correctly tells you whether a feature is final, what
problem it solves, and what it deliberately does not do.

## Syntax

Inspect the toolchain you actually have:

```bash title="Commands"
java --version             # implementation, version string, VM details
javac -version             # compiler version
java --enable-preview ...  # run code compiled with preview features
```

The four numeric elements of a version string come from JEP 322:

```text title="Version string format (JEP 322)"
$FEATURE.$INTERIM.$UPDATE.$PATCH(-$PRE)?+$BUILD(-$OPT)?
```

| Element | Meaning | Example `25.0.2+13-LTS` |
| --- | --- | --- |
| `$FEATURE` | Feature-release counter; incremented every six months | 25 |
| `$INTERIM` | Compatible interim release; always 0 in the six-month model | 0 |
| `$UPDATE` | Update release with fixes, every three months | 2 |
| `$PATCH` | Small patch release, without waiting for the next update | 0 |
| `$BUILD` | Implementor's build number | 13 |
| `$OPT` | Optional information; "LTS" marks a long-term-support series | LTS |

`java.lang.Runtime.Version` is a standard-library type: a type is a named
category of values and an object is a value created from a class
(`m04-01-classes-constructors`). It parses and compares these numbers element by
element; never compare version strings as decimal numbers (`25.0.10` sorts after
`25.0.2`, not before it).

### Preview opt-in

A preview feature is disabled by default in every conforming implementation. You
must opt in **twice** — once to `javac`, once to the launcher — with the same JDK
version. The compiler records the dependency by giving the class file a
`minor_version` of 65535; the launcher refuses such a class file without the
flag.

```bash title="Preview commands (pattern only)"
javac --release 25 --enable-preview PreviewDemo.java
java --enable-preview PreviewDemo
```

These commands illustrate the flag pattern; this course has no preview example
to compile. Preview is *not* the same as `-XX:+UnlockExperimentalVMOptions`
(HotSpot experiments) or `--add-modules` for an incubator module. Do not ship
preview class files as a library: a later JDK may reject them outright.

### Reading a JEP

Every JEP has a header and a body. The header answers "what kind of proposal is
this, and is it shipped?":

```text title="JEP 512 header (abridged)"
JEP 512: Compact Source Files and Instance Main Methods
Type: Feature
Scope: SE
Status: Closed / Delivered
Release: 25
Component: specification / language
```

`Type` distinguishes Feature, Informational, Process, and Infrastructure JEPs;
`Scope: SE` means the proposal changes the platform specification, while `JDK`
or `Implementation` does not. `Status: Draft` is a proposal, not a guarantee;
`Closed / Delivered` and a `Release` field mean it actually shipped. Java 25's
delivered language features include JEP 511 (module import declarations), JEP
512 (compact source files and instance main methods), and JEP 513 (flexible
constructor bodies).

The body follows a fixed template (JEP 2). Read it in this order:

| Section | Question it answers |
| --- | --- |
| Summary | What is the change, in one or two sentences? |
| Goals | What does success look like? |
| Non-Goals | What is explicitly out of scope? |
| Success Metrics | How will success be measured, if numerically? |
| Motivation | Why is the change needed now? |
| Description | How does it actually work? |
| Alternatives | What else was considered, and why was it rejected? |
| Testing | What needs testing beyond the usual unit tests? |
| Risks and Assumptions | What could go wrong or be relied upon? |
| Dependencies | What does it rely on, and what relies on it? |

A JEP's `History` or `Relates to` lines often show the preview chain: a feature
may appear as JEP 495 (fourth preview, JDK 24) before arriving as JEP 512 (final,
JDK 25). Compare the two before assuming that old code still compiles.

## Examples

### Decode a version string

`Runtime.Version.parse` interprets a string using JEP 322's rules, so the result
does not depend on which JDK runs this program.

```java title="VersionCard.java"
import java.lang.Runtime.Version;

void main() {
    Version v = Version.parse("25.0.2+13-LTS");
    IO.println("feature " + v.feature());
    IO.println("interim " + v.interim());
    IO.println("update " + v.update());
    IO.println("patch " + v.patch());
    IO.println("LTS " + v.toString().contains("-LTS"));
}
```

```bash title="Shell"
java VersionCard.java
```

```text title="Expected output"
feature 25
interim 0
update 2
patch 0
LTS true
```

### Read a JEP header

The header of JEP 512 above says: this is a feature, it changes the Java SE
specification, it is delivered, and it shipped in release 25. Its Summary says
beginners should write their first programs without large-program constructs.
Its History shows four rounds of preview before finalization. Read the
Non-Goals before claiming that a JEP "does everything": a delivered JEP may
still have a narrow, deliberately bounded scope.

```text title="What the header tells you"
Feature + SE + Closed/Delivered + 25
=> final language change, part of Java SE 25, safe on the main track
```

### A Java 25 feature needs no preview flag

Compact source files and `IO.println` are final in Java 25 (JEP 512). The
command runs them without `--enable-preview`; their preview ancestors required
the flag and would not have compiled unchanged on every JDK.

```java title="Plain.java"
String greet(String name) { return "Hello, " + name + "!"; }

void main() {
    IO.println(greet("Ana"));
}
```

```bash title="Shell"
java Plain.java
```

```text title="Expected output"
Hello, Ana!
```

## Gotchas

**Spec, implementation, distribution.** Java SE 25 is the specification; your
JDK is one implementation of it. A vendor's support policy changes what fixes
you receive, not the meaning of `int` or `String`.

**`--version` output is not portable.** The first line and build identifiers are
chosen by the implementor. Write code against `Runtime.Version` accessors, not
against a string prefix.

**Interim is always zero today.** The six-month model has no interim releases;
the slot is reserved for future models. A version like `25.1` does not mean
"Java 25 point one" in current JDKs.

**Version numbers are sequences, not decimals.** `Runtime.Version` compares
elements numerically: `10.0.2` is less than `10.0.2.1`, and `25.0.10` is greater
than `25.0.2`. String comparison gives the wrong answer.

**Preview requires two opt-ins and the same release.** `javac --release 25
--enable-preview` plus `java --enable-preview` on JDK 25 works; compiling with
preview on one release and running on another does not. Class files produced
with preview enabled carry `minor_version` 65535.

**Preview is not "experimental" or "incubating".** Preview features are part of
the Java SE specification, disabled by default. Incubating APIs live in
`jdk.incubator` modules and need `--add-modules`; experimental HotSpot options
need `-XX:+UnlockExperimentalVMOptions`. The mechanisms are different.

**A draft JEP is not a shipped feature.** Check `Status` and `Release`, then read
the History for preview rounds. JEP numbers are identifiers, not release
numbers or stability levels.

**LTS does not mean a different language.** Non-LTS feature releases are
conforming Java SE releases too. LTS is a support and update commitment from a
vendor, which is why this course pins `java_version: 25` in every topic.

**Read Non-Goals before summarizing a JEP.** A feature can be delivered and
still exclude the use case you assumed it covers; that is what the Non-Goals and
Risks sections are for.

## Exercises

### 1. Decode an older LTS version

Write a compact source file `OldLts.java` that parses `"21.0.3+9-LTS"` and
prints the four numeric elements plus an `LTS` line.

Expected output after `java OldLts.java`:

```text title="Expected output"
feature 21
interim 0
update 3
patch 0
LTS true
```

### 2. Sort versions correctly

Write `Order.java` that parses `"25.0.2"` and `"25.0.10"`, compares them with
`Version.compareTo`, and prints `earlier 25.0.2`. Use `Runtime.Version`, not
string comparison.

Expected output after `java Order.java`:

```text title="Expected output"
earlier 25.0.2
```

### 3. Trace a preview chain

Write `JepTrail.java` that prints the two most recent entries in the history of
compact source files — the fourth preview and the final feature — oldest first,
using this exact wording:

```text title="Expected output"
JEP 495 (preview, JDK 24)
JEP 512 (final, JDK 25)
```

## Solutions

### 1.

```java title="OldLts.java"
import java.lang.Runtime.Version;

void main() {
    Version v = Version.parse("21.0.3+9-LTS");
    IO.println("feature " + v.feature());
    IO.println("interim " + v.interim());
    IO.println("update " + v.update());
    IO.println("patch " + v.patch());
    IO.println("LTS " + v.toString().contains("-LTS"));
}
```

The version string contains three numeric elements; missing trailing elements
are zero, which is why `patch` prints 0.

### 2.

```java title="Order.java"
import java.lang.Runtime.Version;

void main() {
    Version a = Version.parse("25.0.2");
    Version b = Version.parse("25.0.10");
    IO.println("earlier " + (a.compareTo(b) < 0 ? a : b));
}
```

`Version` compares element by element, so update 10 sorts after update 2. A
`String` comparison would put `"25.0.10"` first.

### 3.

```java title="JepTrail.java"
void main() {
    IO.println("JEP 495 (preview, JDK 24)");
    IO.println("JEP 512 (final, JDK 25)");
}
```

JEP 495 was the fourth preview; JEP 512 finalized the feature in JDK 25 with
minor changes, including the rename to compact source files and `IO` moving to
`java.lang`. Final status, not an unchanged design, is why the main track can use
compact source files without a preview flag.

## References

- [JEP index](https://openjdk.org/jeps/0)
- [JEP 1 — The JEP Process](https://openjdk.org/jeps/1)
- [JEP 322 — Time-Based Release Versioning](https://openjdk.org/jeps/322)
- [Java SE 25 documentation](https://docs.oracle.com/en/java/javase/25/)
- [JEP 2 — JEP Template](https://openjdk.org/jeps/2)
- [JEP 3 — JDK Release Process](https://openjdk.org/jeps/3)
- [JEP 12 — Preview Features](https://openjdk.org/jeps/12)
- [JEP 511 — Module Import Declarations](https://openjdk.org/jeps/511)
- [JEP 512 — Compact Source Files and Instance Main Methods](https://openjdk.org/jeps/512)
- [JEP 513 — Flexible Constructor Bodies](https://openjdk.org/jeps/513)
- [Java SE 25 Platform JSR 400](https://openjdk.org/projects/jdk/25/spec)
- [Oracle Java SE Support Roadmap](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)
- [`java` tool specification](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
- [`javac` tool specification](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html)
- [`java.lang.Runtime.Version`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Runtime.Version.html)

---
id: m01-05-jpms
module: m01-the-platform
order: 5
title: JPMS modules
since: java-9
java_version: 25
prerequisites: [m01-01-design-goals, m01-04-releases]
minutes: 25
---

## Why it exists

Before Java 9, a classpath was a list of places to look for class files. Any
class on it could read any other, and two JARs could quietly contain the same
package. The **Java Platform Module System (JPMS)** added a level above packages:
a named module declares what it needs and what it exposes. That gives **reliable
configuration** (missing dependencies and split packages fail at startup) and
**strong encapsulation** (internal packages stay hidden even from code on the
module path).

Every Java 25 program already participates. Classpath code lives in the
**unnamed module**; code with a `module-info.java` lives in a named module. The
distinction explains why reflection — code that inspects classes at run time
(`m05-05-reflection`) — that works on the classpath can fail in a module, and why
`import module java.sql;` (JEP 511, permanent in Java 25) does not
replace `requires java.sql;`. Only JDK tools are used here.

## Syntax

A module descriptor has no `package` declaration and sits at the source root.
A **class** is a named container for fields and methods
(`m04-01-classes-constructors`), and `public static void main(String[] args)` is
the classic program entry point from `m00-01-run-java`; an **interface** is a
contract of methods (`m04-08-abstract-vs-interface`):

```java title="module-info.java"
module com.example.app {
    requires java.sql;
    requires transitive com.example.api;   // our API exposes its types
    requires static com.example.annotations; // compile time; optional at run time

    exports com.example.app;
    exports com.example.app.spi to com.example.plugin;
    opens com.example.app.internal to com.example.tools;

    uses com.example.app.spi.Greeter;
    provides com.example.app.spi.Greeter
        with com.example.app.internal.EnglishGreeter;
}
```

`requires` declares dependencies, `exports`/`opens` declare visibility, and
`uses`/`provides` declare services; every module implicitly reads `java.base`.
Compile into an exploded module directory and put its *parent* on the module path:

```bash title="Shell"
javac --module-path libs -d mods/com.example.app \
      src/com.example.app/module-info.java src/com.example.app/com/example/app/Main.java
java --module-path mods:libs -m com.example.app/com.example.app.Main Ada
```

The **module path** (`-p`) holds modular JARs or exploded modules; the **class
path** (`-cp`) holds ordinary code that ends up in the unnamed module. A JAR's
location decides which rules apply. Two migration cases matter: a JAR without a
descriptor on the module path is an **automatic module** (name derived from the
file name, all packages exported, reads every module); a JAR on the class path
belongs to the unnamed module, which cannot be named in `requires`.

Java 25 adds `import module M;` — for example `import module java.sql;`, with a
more specific `import java.sql.Date;` available to shadow an ambiguous name. It
imports public top-level types from `M`'s exported packages and from transitive
exports of modules it reads. It is an import, not a dependency: an explicit
module still needs `requires M;`.

## Examples

### A named module with a public package

```java title="src/com.example.greet/module-info.java"
module com.example.greet {
    exports com.example.greet;
}
```

```java title="src/com.example.greet/com/example/greet/Main.java"
package com.example.greet;

public class Main {
    public static void main(String[] args) {
        System.out.println("greetings from " + args[0]);
    }
}
```

```bash title="Shell"
javac -d mods/com.example.greet src/com.example.greet/module-info.java \
      src/com.example.greet/com/example/greet/Main.java
java --module-path mods -m com.example.greet/com.example.greet.Main Java
```

```text title="Output"
greetings from Java
```

`module-info.class` sits at the root of `mods/com.example.greet`; the module
path points at `mods`, not at that directory. Without `exports`, a named
consumer cannot compile against the package.

### Service lookup with `ServiceLoader`

The API module exports the service interface:

```java title="lib.greet module (two files)"
// module-info.java
module lib.greet { exports lib.greet; }

// lib/greet/Greet.java
package lib.greet;
public interface Greet { String message(String name); }
```

The provider requires the API and advertises an implementation:

```java title="provider.friendly module (two files)"
// module-info.java
module provider.friendly {
    requires lib.greet;
    provides lib.greet.Greet with provider.friendly.Friendly;
}

// provider/friendly/Friendly.java
package provider.friendly;
public final class Friendly implements lib.greet.Greet {
    public String message(String name) { return "Hello, " + name; }
}
```

The consumer requires only the API, declares `uses`, and iterates over providers:

```java title="app module (two files)"
// module-info.java
module app {
    requires lib.greet;
    uses lib.greet.Greet;
}

// app/Main.java
package app;
public class Main {
    public static void main(String[] args) {
        for (lib.greet.Greet g : java.util.ServiceLoader.load(lib.greet.Greet.class))
            System.out.println(g.message("Ada"));
    }
}
```

```bash title="Shell"
javac -d mods/lib.greet src/lib.greet/module-info.java src/lib.greet/lib/greet/Greet.java
javac --module-path mods -d mods/provider.friendly src/provider.friendly/module-info.java \
      src/provider.friendly/provider/friendly/Friendly.java
javac --module-path mods -d mods/app src/app/module-info.java src/app/app/Main.java
java --module-path mods --add-modules provider.friendly -m app/app.Main
```

```text title="Output"
Hello, Ada
```

The provider is on the module path but never named in `requires`. A provider module
must still be resolved, so `--add-modules provider.friendly` makes it a root here;
do not depend on provider order.

### Module imports and the ambiguity trap

Importing two modules can make one simple name refer to two types:

```java title="Ambiguous.java"
import module java.base;   // exports java.util, which contains Date
import module java.sql;    // exports java.sql, which contains Date

void main() { IO.println(Date.valueOf("2026-11-22")); }
```

```text title="Compiler diagnostic (abridged)"
Ambiguous.java:4: error: reference to Date is ambiguous
  both class java.sql.Date in java.sql and class java.util.Date in java.util match
```

A single-type import is more specific and wins in `Dates.java`:

```java title="Dates.java"
import module java.base;
import module java.sql;
import java.sql.Date;      // shadows both module-imported Date types

void main() { IO.println("date: " + Date.valueOf("2026-11-22")); }
```

```bash title="Shell"
java Dates.java
```

```text title="Output"
date: 2026-11-22
```

In an explicit module, the source file also needs the dependence:

```java title="module-info.java"
module com.example.dates {
    requires java.sql;    // import module java.sql; is not a substitute
}
```

## Gotchas

**The module path is not the class path.** `--module-path mods` finds modules;
`--class-path mods` finds loose classes and treats every JAR as unnamed code.
The same JAR can be encapsulated in one launch and completely open in another.

**`requires` and `import` do different jobs.** `requires java.sql;` makes the
module readable; `import module java.sql;` only saves typing import lines. A
missing `requires` is a compile-time error even with the module import.

**`exports` is not inherited through a normal `requires`.** If a public method
returns a type from module `B`, consumers need `requires transitive B;`, or the
type is inaccessible. Use it only when the type really is part of your API.

**Reflection can find a member and still be unable to use it.**
`getDeclaredMethod` works on a non-exported package, but `setAccessible(true)`
fails with an `InaccessibleObjectException`; catching failures with `try`/`catch`
is covered in `m08-01-exceptions`. `opens p;` permits deep reflection;
`--add-opens` is a workaround, not a design. `opens` is not `exports`: it does
not grant ordinary compile-time access, and `exports` does not expose non-public
members.

**Automatic modules are a bridge, not an API contract.** Their names come from
file names and they export all packages; a real descriptor can change both. Two
modules may not export the same package, and `requires unnamed;` is impossible.

## Exercises

### 1. Export one package from a named module

Write `src/com.example.demo/module-info.java` and
`src/com.example.demo/com/example/demo/Main.java`. Export `com.example.demo` and
print `module ok` from a classic `main`.

Expected output after:

```bash title="Shell"
javac -d mods/com.example.demo src/com.example.demo/module-info.java \
      src/com.example.demo/com/example/demo/Main.java
java --module-path mods -m com.example.demo/com.example.demo.Main
```

```text title="Expected output"
module ok
```

### 2. Add a service provider

The API module `lib.greet` exports `lib.greet.Greet` with a `message(String)`
method. The app module requires `lib.greet`, declares `uses lib.greet.Greet;`,
and prints the first provider's `message("Ada")`. Write provider module
`provider.friendly`: require `lib.greet`, provide `lib.greet.Greet` with
`provider.friendly.Friendly`, and return `"hi: " + name`.

Expected output after compiling the three modules into `mods/` and running
`java --module-path mods --add-modules provider.friendly -m app/app.Main`:

```text title="Expected output"
hi: Ada
```

### 3. Fix an ambiguous module import

This classpath source file does not compile:

```java title="Ambiguous.java"
import module java.base;
import module java.sql;

void main() { IO.println(Date.valueOf("2026-11-22")); }
```

Keep both module imports, add one more import, and make it print the date.
Expected output after `java Ambiguous.java`:

```text title="Expected output"
2026-11-22
```

## Solutions

### 1.

```java title="src/com.example.demo/module-info.java"
module com.example.demo {
    exports com.example.demo;
}
```

```java title="src/com.example.demo/com/example/demo/Main.java"
package com.example.demo;
public class Main {
    public static void main(String[] args) { System.out.println("module ok"); }
}
```

### 2.

```java title="src/provider.friendly/module-info.java"
module provider.friendly {
    requires lib.greet;
    provides lib.greet.Greet with provider.friendly.Friendly;
}
```

```java title="src/provider.friendly/provider/friendly/Friendly.java"
package provider.friendly;
public final class Friendly implements lib.greet.Greet {
    public String message(String name) { return "hi: " + name; }
}
```

Compile the provider with `--module-path mods`; the app never names it in
`requires`, because service lookup finds it at run time.

### 3.

```java title="Ambiguous.java"
import module java.base;
import module java.sql;
import java.sql.Date;      // most specific import wins

void main() { IO.println(Date.valueOf("2026-11-22")); }
```

`Date` denoted both `java.util.Date` and `java.sql.Date`; a single-type import
shadows both. The fully qualified name works too.

## References

- [JLS §7.7 — Modules](https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html)
- [`java.lang.module.ModuleDescriptor`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/module/ModuleDescriptor.html)
- [`java.util.ServiceLoader`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ServiceLoader.html)
- [JEP 511 — Module Import Declarations](https://openjdk.org/jeps/511)
- [JEP 261 — Module System](https://openjdk.org/jeps/261)
- [JLS §7.5.5 — Single-Module-Import Declarations](https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html)
- [Java SE 25: Module Import Declarations](https://docs.oracle.com/en/java/javase/25/language/module-import-declarations.html)
- [`java` tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
- [`javac` tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html)
- [`java.lang.Module`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Module.html)
- [`InaccessibleObjectException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/InaccessibleObjectException.html)

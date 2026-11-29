---
id: m00-01-run-java
module: m00-getting-started
order: 1
title: Run Java
since: java-1.0
java_version: 25
prerequisites: []
minutes: 30
---

## Why it exists

The **JDK (Java Development Kit)** is what you install to develop Java: it
contains the JVM, the standard library, and tools such as `javac`, `java` and
`jshell`. Java source text is not a program until a tool turns it into bytecode
for the JVM. Learning that short loop — write source, compile (or let the
launcher compile it), run — removes the mystery from every later topic and
gives you the fastest feedback available while learning the language.

Java 25 lowers the entry ramp further. A **compact source file** can hold
methods and fields without a class declaration, `main` may be an instance
method with no parameters, and `java.lang.IO` provides `println` and `readln`.
You can start with three lines and grow the same code into an ordinary class
later without rewriting it. JShell sits between the two: a REPL for trying a
snippet before it becomes a file.

This topic uses only JDK command-line tools. Build tooling is taught in
`m01-06-gradle`; no build project appears here.

## Syntax

```bash title="Commands"
javac [-d out] File.java...      # source -> .class files
java [-cp out] ClassName [args]  # run compiled bytecode
java File.java [args]            # source-file mode: compile in memory, then run
jshell [-q]                      # interactive snippets; /exit leaves
```

The classic entry point still works everywhere, from Java 1.0 onward:

```java title="Hello.java"
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

A **class** is a named container for code; you will write your own in
`m04-01-classes-constructors`. Here `static` means the method belongs to the class
rather than to one object (`m04-03-static-final-init`), and `String[]` is an array
of text values (`m02-07-arrays`).

A `public` class must live in a file with the same name when you compile with
`javac`. `javac -d out Hello.java` writes `out/Hello.class`; `java -cp out Hello`
runs it. Without `-d`, the class file lands next to the source. `java Hello`
never compiles anything: the `.java` suffix is what selects source-file mode.

Source-file mode compiles in memory and executes the **first** top-level class
in the file. `--source N` also selects it, for example for a script whose name
does not end in `.java`. The launched file is exempt from the filename rule, so
`java Wrong.java` can run `public class Other`. Nothing is written to disk, and
arguments after the file name become `args`:

```bash title="Shell"
java Hello.java
```

Since Java 25 (JEP 512), the class declaration itself is optional:

```java title="CompactHello.java"
String greeting() { return "Hello, World!"; }

void main() {
    IO.println(greeting());
}
```

```bash title="Shell"
java CompactHello.java
```

The compiler implicitly declares a `final` top-level class in the unnamed
package, with a no-argument constructor and the file's fields and methods as
its members. It must contain a **launchable** `main`, and every public type in a
package exported by `java.base` is available as if imported on demand — `List`,
`Path` and `BigDecimal` need no `import`. That generated class has no name you
can write in source, so you cannot instantiate it with `new`.

`main` may also be an instance method in an ordinary class:

```java title="Greeter.java"
class Greeter {
    private final String name = "Ada";

    Greeter() {}

    void main() {
        IO.println("Hello, " + name);
    }
}
```

The launcher chooses the entry point in this order:

1. A declared or inherited candidate `main(String[])` wins. A candidate returns
   `void` and has `public`, `protected` or package access — never `private`;
   `String...` counts as `String[]`.
2. Otherwise, a declared or inherited candidate no-argument `main()` is used.
3. A `static` winner is invoked directly. An instance winner needs a non-private
   no-argument constructor: the launcher creates the object, then calls `main`.
4. If neither exists, the launcher reports an error.

`IO` lives in `java.lang`, so `IO.println`, `IO.print` and `IO.readln(prompt)`
work in every Java 25 program, not just compact source files.

In JShell, each line is a snippet. Declarations and values persist for the
session; `/help`, `/list` and `/reset` manage the state, and `-q` starts with
quiet feedback.

## Examples

### Compile once, run with arguments

The `for` loop repeats its body once for each argument (`m02-06-loops`).

```java title="Echo.java"
public class Echo {
    public static void main(String[] args) {
        for (String arg : args) {
            System.out.println(arg);
        }
    }
}
```

```bash title="Shell"
javac -d out Echo.java
java -cp out Echo alpha beta
```

```text title="Output"
alpha
beta
```

The two commands are independent: compile once, then run as many times as you
like with different arguments.

### Source-file mode with a helper method

```java title="Greeting.java"
String greet(String name) { return "Hello, " + name + "!"; }

void main(String[] args) {
    IO.println(greet(args.length == 0 ? "world" : args[0]));
}
```

```bash title="Shell"
java Greeting.java Ana
java Greeting.java
```

```text title="Output"
Hello, Ana!
Hello, world!
```

The file is a compact source file: `greet` and `main` become members of the
implicit class. The file name need not match a class name because no class is
declared.

### Try a snippet in JShell

```bash title="Shell"
jshell
```

```text title="JShell session (welcome banner omitted)"
jshell> int n = 6 * 7;
n ==> 42

jshell> IO.println("answer: " + n);
answer: 42

jshell> /exit
|  Goodbye
```

The `n ==> 42` line is JShell's feedback for the value of an expression or
assignment; it is not printed by the program. `IO.println` produces the only
program output.

## Gotchas

**`java Hello` is not `java Hello.java`.** The first looks for compiled
bytecode on the class path; the `.java` suffix (or `--source N`) switches to
source-file mode. A typo in the suffix is the most common "could not find or
load main class" cause here.

**`-cp` names a root, not a file.** With `javac -d out`, the class path is
`out`, even if the class lives in `out/pkg/Hello.class`. Pointing at the
`.class` file itself fails.

**An old `main(String[])` shadows your new one.** The launcher prefers a
candidate `main(String[])` even if the no-argument `main()` is `public` and the
other one is only package-access. A `private` `main(String[])` is not a
candidate, so it is skipped. When a class behaves unexpectedly on launch, check
for a leftover `public static void main(String[] args)`.

**An instance main needs a constructor.** `void main()` in a class whose only
constructor is `Greeter(String name)` produces
`error: can't find no argument constructor in class: Greeter`. Add a non-private
no-argument constructor, or make `main` static.

**The implicit class has no usable name.** It is generated with an
implementation-specific name in the unnamed package. Do not reference it, do
not try `new` on it, and do not add a `package` declaration to a compact source
file. The automatic imports cover `java.base` only; types from other modules
still need explicit imports and a dependency.

**Java 21 and earlier cannot run this code.** Compact source files, instance
`main` and `java.lang.IO` arrived in Java 25. On an older JDK, write the classic
`public static void main(String[] args)` form and `System.out.println`. Check
with `java -version` before assuming a compact file will run.

**JShell state is not a file.** Redeclaring a variable replaces the old one,
and snippets from earlier lines can affect later ones. `/reset` clears the
state; `/save` writes snippets to a file, not a program you can launch.

## Exercises

### 1. Compile and run with arguments

Write `Repeat.java` with a classic `public static void main(String[] args)` that
prints each argument on its own line, prefixed with `> `.

Expected output after:

```bash title="Shell"
javac -d out Repeat.java
java -cp out Repeat one two
```

```text title="Expected output"
> one
> two
```

### 2. Write a compact source file

Write `Total.java` as a compact source file with an `int total(int... values)`
method and a no-argument `void main()` that calls it with `2, 3, 4` and prints
`total: 9`. Use `IO.println`.

Expected output after `java Total.java`:

```text title="Expected output"
total: 9
```

### 3. Give an instance main a constructor

Write `Ready.java` with an instance `void main()` that prints the value of a
`final` field set by a no-argument constructor. The launcher must be able to
create the object.

Expected output after `java Ready.java`:

```text title="Expected output"
state: ready
```

## Solutions

### 1.

```java title="Repeat.java"
public class Repeat {
    public static void main(String[] args) {
        for (String arg : args) {
            System.out.println("> " + arg);
        }
    }
}
```

The file name matches the `public` class, so `javac -d out Repeat.java` works
and `java -cp out Repeat one two` passes two strings in `args`.

### 2.

```java title="Total.java"
int total(int... values) {
    int sum = 0;
    for (int value : values) {
        sum += value;
    }
    return sum;
}

void main() {
    IO.println("total: " + total(2, 3, 4));
}
```

Both declarations are unenclosed, so the compiler puts them in the implicit
class, and `java Total.java` launches it directly.

### 3.

```java title="Ready.java"
class Ready {
    private final String state;

    Ready() {
        state = "ready";
    }

    void main() {
        IO.println("state: " + state);
    }
}
```

The launcher sees no `main(String[])`, chooses `void main()`, constructs a
`Ready` with the no-argument constructor, and then invokes `main` on it. A
constructor that only took a `String` would make the launch fail.

## References

- [`javac` tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html)
- [`java` tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
- [`jshell` tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jshell.html)
- [JLS §7.6 — Compilation Units](https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html)
- [JLS §12.1.4 — Invoke a `main` Method](https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html)
- [JEP 512 — Compact Source Files and Instance Main Methods](https://openjdk.org/jeps/512)
- [`java.lang.IO`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/IO.html)

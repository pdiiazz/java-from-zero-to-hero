---
id: m01-02-jvm-bytecode
module: m01-the-platform
order: 2
title: The JVM and bytecode
since: java-1.0
java_version: 25
prerequisites: [m01-01-design-goals]
minutes: 20
---

## Why it exists

`javac` does not produce machine code for your CPU. It produces a **class file**:
a precisely defined binary structure containing a constant pool, fields,
methods, and bytecode for each method's `Code` attribute. The **JVM (Java
Virtual Machine)** is the abstract machine that reads those class files and
executes them. That extra layer is what makes the portability promise from
`m01-01` concrete, and it is also what keeps Java dynamic: classes can be
loaded, linked and replaced while a program runs.

The JVMS specifies behaviour, not implementation. HotSpot, the JVM shipped in
the JDK, starts by interpreting bytecode, profiles what the program actually
does, and compiles hot methods to native code with its just-in-time (JIT)
compilers. Another JVM may choose a different strategy as long as the observable
result is the same.

Before a class can be used, the JVM performs three operations defined by JVMS
§5:

- **Loading** finds the binary representation with a given name and creates a
  class or interface from it, using a class loader.
- **Linking** combines that class into the run-time state. It verifies the
  bytecode, prepares static fields with default values, and resolves symbolic
  references from the constant pool. Resolution may be lazy, so a missing type
  can surface on first use rather than at load time.
- **Initialization** executes the class or interface initialization method
  `<clinit>`: static field initializers and static blocks. It happens only after
  linking, and only once per class per defining loader.

A **field** is a value stored in a class or object
(`m04-01-classes-constructors`), and `static` means one copy shared by every
object of that class (`m04-03-static-final-init`). An **interface** is a named
contract of methods (`m04-08-abstract-vs-interface`), and a **cast** asks the
compiler to treat a value as another type (`m04-07-polymorphism-casting`).

Class loaders organise that work. The built-in loaders are the **bootstrap**
loader (JVM-internal, represented as `null`), the **platform** loader (Java SE
API and JDK run-time classes), and the **system** or **application** loader
(class path and module path). A loader normally asks its parent first and only
defines a class itself when the parent cannot. Because a class is identified by
both its binary name and its defining loader, the same class file loaded by two
loaders yields two distinct run-time types.

Since JDK 24, JEP 483 ("Ahead-of-Time Class Loading & Linking") has let HotSpot
record the classes an application loads and store their loaded and linked forms
in an **AOT cache**. JDK 25 adds two verified enhancements on the same workflow:
JEP 514 ("Ahead-of-Time Command-Line Ergonomics") reduces cache creation to one
command, and JEP 515 ("Ahead-of-Time Method Profiling") stores JIT method
profiles in the cache so warmup is shorter. The JIT still runs; the cache is not
a whole-program native compilation.

## Syntax

The platform adds commands rather than language syntax. The build loop from
`m00-01` gains two inspection and deployment tools:

```bash title="Commands"
javac -d out Adder.java                       # source -> class files
java -cp out Adder                            # execute bytecode
javap -classpath out -c Adder                 # disassemble methods to bytecode
javap -classpath out -v Adder                 # constant pool, flags, attributes
```

The class-file pipeline can be summarised as:

```text title="Class-file pipeline"
.java --javac--> .class --load--> verify --> prepare --> resolve --> initialize --> execute
```

The JDK 25 AOT-cache workflow uses one command to train and create the cache,
then one to consume it (JEP 514; JEP 515 reuses the commands):

```bash title="AOT cache commands"
java -XX:AOTCacheOutput=app.aot -cp app.jar com.example.App  # training + cache creation
java -XX:AOTCache=app.aot -cp app.jar com.example.App        # production
```

## Examples

### Inspect bytecode with `javap`

```java title="Adder.java"
public class Adder {
    public static int add(int a, int b) {
        return a + b;
    }
}
```

```bash title="Commands"
javac -d out Adder.java
javap -classpath out -c Adder
```

```text title="Illustrative javap output (abridged)"
Compiled from "Adder.java"
public class Adder {
  public Adder();
    Code:
       0: aload_0
       1: invokespecial #1   // Method java/lang/Object."<init>":()V
       4: return

  public static int add(int, int);
    Code:
       0: iload_0
       1: iload_1
       2: iadd
       3: ireturn
}
```

`iload_0` and `iload_1` push the parameters, `iadd` adds two `int` values, and
`ireturn` returns an `int`. The compiler also generated a no-argument
constructor whose bytecode calls `Object.<init>`. Constant-pool indices such as
`#1` can differ; the opcodes are the point. `javap -v` additionally shows the
class-file version, constant pool and attributes such as `ConstantValue`.

### Watch initialization happen at first use

```java title="Stages.java"
class Stages {
    static int answer = 6 * 7;
    static { IO.println("initialized: " + answer); }

    void main() {
        IO.println("running: " + answer);
    }
}
```

```bash title="Command"
java Stages.java
```

```text title="Expected output"
initialized: 42
running: 42
```

Preparation gave `answer` its default value `0` without running code.
Initialization then executed `6 * 7` and the static block, in source order,
before `main` was invoked.

### Create and then use an AOT cache

```bash title="Commands"
java -XX:AOTCacheOutput=app.aot -cp app.jar com.example.App
java -XX:AOTCache=app.aot -cp app.jar com.example.App
```

```text title="Expected output from the application (both runs)"
sum: 55
```

The first invocation runs the application as a training workload and writes
`app.aot`. The second runs normally but starts with classes already loaded and
linked (JEP 483) and with method profiles available to the JIT (JEP 515), so
startup and warmup are shorter. No application source change is required.

## Gotchas

**Loading order is not initialization order.** Verification and preparation can
happen early; resolution can be lazy; initialization waits until first active
use. A missing referenced class may therefore fail at the instruction that
needs it, not when the referring class is loaded.

**The verifier checks structure, not intentions.** It rejects malformed or
type-unsafe bytecode with `VerifyError`, but it cannot tell whether your
algorithm is correct. Running untrusted class files still needs a security
boundary.

**`javap` shows bytecode, not source.** Local variable names, comments and most
operator spelling are gone. `-c` disassembles method bodies; `-v` adds class
metadata. Remember that generated constructors and synthetic members appear
too.

**Defining loader is part of a type's identity.** Two loaders that define a
class named `Plugin` produce unrelated types; casting between them throws
`ClassCastException` even though the names match. Parent-first delegation is
the default for ordinary loaders, not an absolute law.

**The JIT is not required by the JVMS.** Tiered compilation, profiling and
deoptimisation describe HotSpot. Treat performance as an implementation detail
and write portable code first.

**An AOT cache is not a native image.** In Java 25 it stores loaded and linked
classes plus profiles, not fully compiled native code, and it does not remove
the JIT. Its file format is unspecified and may change between JDK releases, so
regenerate the cache for the JDK you deploy.

**The one-step AOT command is a convenience.** JEP 514's explicit two-step
workflow with `AOTMode=record` and `AOTMode=create` still exists for cases where
training and cache creation need different environments. The one-step form uses
two sequential JVM invocations internally.

## Exercises

### 1. Identify the class-loading stages

Write `Stages.java` with a static field `n = 21 * 2`, a static block that prints
`initialized: ` followed by `n`, and an instance `void main()` that prints
`running: ` followed by `n`. Which stage assigns the default `0`, and which
stage runs the static block?

Expected output after `java Stages.java`:

```text title="Expected output"
initialized: 42
running: 42
```

### 2. Disassemble a method

Write `Adder.java` with `public static int add(int a, int b) { return a + b; }`.
Compile it with `javac -d out Adder.java`, then inspect it with
`javap -classpath out -c Adder`.

Expected output for `add` (abridged):

```text title="Expected output"
public static int add(int, int);
    Code:
       0: iload_0
       1: iload_1
       2: iadd
       3: ireturn
```

### 3. Observe the built-in class loaders

Write `LoaderNames.java` whose `main` prints the loader of `String`, then the
names returned by `ClassLoader.getSystemClassLoader().getName()` and
`ClassLoader.getPlatformClassLoader().getName()`, each on its own line.

Expected output on a default JDK 25 launcher:

```text title="Expected output"
string loader: null
system loader: app
platform loader: platform
```

## Solutions

### 1.

```java title="Stages.java"
class Stages {
    static int n = 21 * 2;
    static { IO.println("initialized: " + n); }

    void main() {
        IO.println("running: " + n);
    }
}
```

Preparation creates `n` with the default value `0`. Initialization executes
`21 * 2` and then the static block, so `initialized: 42` appears before
`running: 42`. See JVMS §5.4.2 and §5.5.

### 2.

```java title="Adder.java"
public class Adder {
    public static int add(int a, int b) {
        return a + b;
    }
}
```

```bash title="Commands"
javac -d out Adder.java
javap -classpath out -c Adder
```

The two `iload` instructions push the parameters onto the operand stack,
`iadd` consumes them, and `ireturn` returns the result. A generated constructor
also appears in the full output.

### 3.

```java title="LoaderNames.java"
public class LoaderNames {
    public static void main(String[] args) {
        IO.println("string loader: " + String.class.getClassLoader());
        IO.println("system loader: " + ClassLoader.getSystemClassLoader().getName());
        IO.println("platform loader: " + ClassLoader.getPlatformClassLoader().getName());
    }
}
```

`String` is loaded by the bootstrap loader, represented as `null`. The names
`app` and `platform` are documented implementation notes for the built-in
loaders; a custom system loader can change the second line.

## References

- [Java Virtual Machine Specification, Java SE 25 Edition](https://docs.oracle.com/javase/specs/jvms/se25/html/index.html)
- [`java.lang.Class`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Class.html)
- [`java.lang.ClassLoader`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ClassLoader.html)
- [`javap` tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javap.html)
- [JVMS §4.1 — The ClassFile Structure](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html)
- [JVMS §5 — Loading, Linking, and Initializing](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-5.html)
- [JEP 483 — Ahead-of-Time Class Loading & Linking](https://openjdk.org/jeps/483)
- [JEP 514 — Ahead-of-Time Command-Line Ergonomics](https://openjdk.org/jeps/514)
- [JEP 515 — Ahead-of-Time Method Profiling](https://openjdk.org/jeps/515)

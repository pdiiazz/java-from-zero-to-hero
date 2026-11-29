---
id: m01-01-design-goals
module: m01-the-platform
order: 1
title: Java design goals
since: java-1.0
java_version: 25
prerequisites: [m00-01-run-java]
minutes: 25
---

## Why it exists

Java was designed for programs that move between machines and outlive the people
who wrote them. Its promises are therefore about the *contract* a program can
rely on, not about any one implementation. Keeping those promises separate from
stylistic habit is the point of this topic: a compiler enforces the former,
while the latter only makes code easier to read.

**Portability.** The JLS describes compilation as translation into a
machine-independent byte code representation, and fixes the primitive types to
the same sizes on all machines. An `int` is 32 bits whether the host is a laptop
or a server. A class file produced on one operating system can run on any
conforming JVM that supports its class-file version; the Java 25 JVMS accepts
major versions 45 through 69. Portability of the program does not imply
identical speed on every JVM.

**Strong, static typing.** The JLS calls Java "strongly and statically typed":
compile time detects the errors it must detect, and run time handles the rest.
A variable of type `int` cannot hold a `String`, and a reference cast is checked
again at run time. The type of a variable is declared or inferred, never changed
by treating storage as raw memory.

**No pointer arithmetic and no explicit free.** Java has references, not
address arithmetic: there is no `++p`, no cast from an integer to a pointer, and
no `free` or `delete`. Array accesses, null dereferences and casts are checked
by the verifier and the runtime instead. The JLS explicitly excludes unsafe
constructs such as array accesses without index checking. These checks prevent
whole classes of memory-corruption bugs; they do not make logic correct or code
secure.

**Automatic storage management.** Storage is reclaimed by a garbage collector,
so the program never frees an object explicitly. The JLS names automatic
storage management as the way Java avoids the safety problems of explicit
deallocation. When collection happens is not specified, so do not build
programs that depend on it.

**Backwards compatibility.** Compatibility has layers: source compatibility
(old source still compiles), binary compatibility (old class files still link),
and behavioral compatibility (old code still behaves the same). JLS §13 defines
binary compatibility and the evolution rules that preserve it. Java 25 still
loads class files back to major version 45. Compatibility is a strong default,
not a promise of eternity: APIs can be deprecated and removed, new APIs need a
new JDK, and preview class files require the matching `--enable-preview` flag.

**Conventions are not guarantees.** The JLS recommends naming conventions in a
note in §6.1, but `final` plus a constant-expression initializer makes a variable
a constant (§4.12.4) — spelling it `MAX_RETRIES` does not. `private` and `static`
are scope choices, not part of that definition. This course follows the common
conventions; your team's existing code may legitimately follow others.

## Syntax

There is no new grammar in this topic. These declarations simply make the
distinction between enforced rules and spelling conventions visible. A **class**
groups fields and methods; a **field** stores a value and a **method** is a named
block of code (`m04-01-classes-constructors`). `private` limits access
(`m04-02-encapsulation-access`), while `static` and `final` are covered in
`m04-03-static-final-init`:

```java title="Contract.java"
public final class Contract {                       // type: UpperCamelCase
    private static final int MAX_RETRIES = 3;       // constant: UPPER_SNAKE_CASE
    private int attempts;                           // field: lowerCamelCase

    public int attempts() { return attempts; }      // method: lowerCamelCase
}
```

`final` on the class, field or method is checked by the compiler and encoded in
the class file. The capitalisation is a recommendation from JLS §6.1, not a rule
the compiler can check. The usual build loop stays the one from `m00-01`:

```bash title="Commands"
javac --release 25 -d out Contract.java   # checks the enforced rules
javap -classpath out -p Contract          # final fields are encoded in the class file
```

## Examples

### One class file, many platforms

```java title="Widths.java"
public class Widths {
    public static void main(String[] args) {
        System.out.println("int: " + Integer.SIZE + " bits");
        System.out.println("long: " + Long.SIZE + " bits");
    }
}
```

```bash title="Commands"
javac -d out Widths.java
java -cp out Widths
```

```text title="Expected output"
int: 32 bits
long: 64 bits
```

The same `Widths.class` is the input on every host; the JVM, not the source
file, adapts it to the machine. The widths are language guarantees.

### Strong typing moves errors earlier

```java title="Typing.java"
public class Typing {
    public static void main(String[] args) {
        int count = 10;
        // count = "ten";          // would not compile: incompatible types
        Object value = "ten";
        String text = (String) value;   // cast checked again at run time
        System.out.println(text.toUpperCase());
    }
}
```

```text title="Expected output"
TEN
```

Uncommenting the second line produces a compile-time error, not a silent
reinterpretation of bits. The cast succeeds here because the object really is a
`String`; if it were not, the JVM would throw `ClassCastException`.

### Checks and GC instead of manual memory management

An `int[]` is a fixed-length array (`m02-07-arrays`). A `try` block runs code
that may fail; `catch (ArrayIndexOutOfBoundsException e)` runs only when that
specific failure occurs (`m08-01-exceptions`).

```java title="Safety.java"
public class Safety {
    public static void main(String[] args) {
        int[] values = new int[3];
        values[0] = 7;
        try {
            System.out.println(values[3]);
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("index 3 rejected by the runtime");
        }
        String temporary = new String("discarded");
        temporary = null;               // eligible for collection, not freed here
        System.out.println("no explicit free needed");
    }
}
```

```text title="Expected output"
index 3 rejected by the runtime
no explicit free needed
```

The array access is checked rather than reading neighbouring memory. Dropping
the last reference makes the string eligible for collection; the program never
asks the JVM when that will happen.

## Gotchas

**Portability is not uniformity.** The class file is portable; performance,
default locale, file separators and available memory are not. Write code that
does not assume one host.

**Static typing does not eliminate run-time errors.** `ClassCastException`,
`NullPointerException` and `ArrayIndexOutOfBoundsException` are all normal
run-time outcomes. The type system rules out some mistakes, not all of them.

**"No pointers" does not mean "no memory leaks".** An object stays alive while
a reachable reference points to it. Keeping a reference in a long-lived
collection is the usual way to retain memory accidentally; GC only reclaims
unreachable objects.

**GC timing is unspecified.** `System.gc()` is a request, not a command. Do not
use finalizers or timing assumptions to decide when storage is reclaimed;
`Cleaner` and try-with-resources are covered later in the course.

**Backwards compatibility has edges.** A class file newer than the JVM's
supported major version is rejected, and a preview class file needs the exact
matching JDK and `--enable-preview`. Old APIs may still be removed after
deprecation.

**Conventions are social, not technical.** `upperCamelCase` for a class name is
a readable habit. Renaming a method does not change what the JVM executes, but
it can break source or binary clients, so treat public names as part of the
contract.

## Exercises

### 1. Demonstrate a fixed-width guarantee

Write `Primitives.java` with a classic `main` that prints the sizes of `int`,
`long` and `double` using the wrapper classes' `SIZE` fields, one per line.

Expected output:

```text title="Expected output"
int: 32
long: 64
double: 64
```

### 2. Show that a bad index is checked

Write `Checked.java` that creates a two-element `int` array, tries to read
`array[2]` inside a `try`, and catches `ArrayIndexOutOfBoundsException`. Print
exactly the line below from the `catch` block.

Expected output:

```text title="Expected output"
bad index caught safely
```

### 3. Apply the naming conventions

Write `Naming.java` with a class named `InvoiceTotal`, a `private static final`
field named `TAX_RATE`, a method named `totalWithTax`, and a local variable
named `subtotal`. Let `main` print `TAX_RATE` followed by the method's result
for `subtotal = 100`, with a single space between the two values.

Expected output:

```text title="Expected output"
10 110
```

## Solutions

### 1.

```java title="Primitives.java"
public class Primitives {
    public static void main(String[] args) {
        System.out.println("int: " + Integer.SIZE);
        System.out.println("long: " + Long.SIZE);
        System.out.println("double: " + Double.SIZE);
    }
}
```

`Integer.SIZE`, `Long.SIZE` and `Double.SIZE` are compile-time constants with
the values fixed by the JLS; no platform query is involved.

### 2.

```java title="Checked.java"
public class Checked {
    public static void main(String[] args) {
        int[] array = {1, 2};
        try {
            System.out.println(array[2]);
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("bad index caught safely");
        }
    }
}
```

Index `2` is outside a two-element array, so the JVM throws before any memory
outside the array is read. There is no `free` call to forget.

### 3.

```java title="Naming.java"
public class InvoiceTotal {
    private static final int TAX_RATE = 10;   // percent

    static int totalWithTax(int subtotal) {
        return subtotal + subtotal * TAX_RATE / 100;
    }

    public static void main(String[] args) {
        int subtotal = 100;
        System.out.println(TAX_RATE + " " + totalWithTax(subtotal));
    }
}
```

The names follow the recommendations in JLS §6.1. `final` plus a constant-expression
initializer makes `TAX_RATE` a constant variable (§4.12.4); `private` and `static`
are scope choices, and the uppercase spelling is a convention.

## References

- [JLS §1 — Introduction](https://docs.oracle.com/javase/specs/jls/se25/html/jls-1.html)
- [JLS §4 — Types, Values, and Variables](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)
- [Java SE 25 API specification](https://docs.oracle.com/en/java/javase/25/docs/api/)
- [JLS §6.1 — Names (naming conventions note)](https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html)
- [JLS §13 — Binary Compatibility](https://docs.oracle.com/javase/specs/jls/se25/html/jls-13.html)
- [JVMS §4.1 — The ClassFile Structure](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html)

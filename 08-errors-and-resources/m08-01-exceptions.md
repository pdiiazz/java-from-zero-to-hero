---
id: m08-01-exceptions
module: m08-errors-and-resources
order: 1
title: Exceptions
since: java-1.0
java_version: 25
prerequisites: [m02-07-arrays]
minutes: 35
---

## Why it exists

A method cannot always return a useful answer. A parser may receive letters
instead of digits, a file may be missing, and a divisor may be zero. Returning
`-1` or `null` mixes failure with valid results and is easy to ignore.

An **exception** is an object that means "this operation could not finish."
Creating and throwing it transfers control to the nearest caller prepared to
handle it. That lets you separate normal results from failures, carry a message
and stack trace, and decide higher up what to do.

This is the course's first failure-handling lesson. It introduces all five
keywords: `try`, `catch`, `finally`, `throw`, and `throws`. File and network APIs
later in the course report failures this way, so this topic is authoritative for
them.

## Syntax

A `try` block holds code that may fail; a `catch` block handles a matching
exception type and gives it a local name:

```java title="TryCatchShape.java"
try {
    // code that might throw
} catch (SomeException e) {
    // handle SomeException or a subtype
}
```

Several catches and one optional `finally` may follow:

```java title="CatchOrderShape.java"
try {
    // work
} catch (SpecificException e) {
    // first matching catch wins
} catch (GeneralException e) {
    // reached only if the first did not match
} finally {
    // runs on success, on a caught failure, and while an exception escapes
}
```

Catches are checked **top to bottom**. The first matching catch runs and the
rest are skipped. Since a subtype also matches its supertype, put specific
catches first: `catch (Exception e)` before `catch (IllegalArgumentException e)`
is a compile error. A multi-catch (Java 7+) handles unrelated types together:

```java title="MultiCatchShape.java"
catch (NumberFormatException | ArrayIndexOutOfBoundsException e) {
    // handle either type the same way
}
```

The alternatives may not be subtypes of each other;
`catch (Exception | RuntimeException e)` is illegal.

`throw` is a statement that throws **one exception object**. `throws` is a
method declaration clause naming checked exceptions the method may let escape:

```java title="ThrowShape.java"
void checkAge(int age) {
    if (age < 0) {
        throw new IllegalArgumentException("age must be >= 0: " + age);
    }
}
```

```java title="ThrowsShape.java"
void reserve(int seats) throws SoldOutException {
    if (seats > 5) {
        throw new SoldOutException("only 5 seats available");
    }
}
```

`new IllegalArgumentException(...)` builds the object; `throw` sends it. The
`throws` clause warns callers to handle it or declare it too.

### Hierarchy and checked vs unchecked

```text title="Exception hierarchy"
Throwable
├── Error                    unchecked; usually do not catch
└── Exception
    ├── RuntimeException      unchecked
    │   ├── IllegalArgumentException
    │   │   └── NumberFormatException
    │   ├── ArithmeticException
    │   └── ArrayIndexOutOfBoundsException
    └── checked exceptions
        ├── IOException
        └── SQLException
```

- **Unchecked:** `RuntimeException` and its subtypes, plus `Error`. The compiler
  demands no catch and no `throws`. They usually signal programming mistakes.
- **Checked:** the remaining `Exception` subtypes. The compiler requires a catch
  or a `throws` clause. They signal conditions such as a missing file or a
  failed connection.

`IOException` is a checked exception for failed input/output
(covered in `m09-02-streams-charsets`); `SQLException` is used by database code
(covered in `m10-01-jdbc`).

## Examples

### 1. Catch an arithmetic failure

An array (covered in `m02-07-arrays`) and a loop
(covered in `m02-06-loops`) try several divisors. Only the failing iteration
enters the catch.

```java title="SafeDivide.java"
void main() {
    int[] values = {2, 0, 4};
    for (int v : values) {
        try { IO.println("8 / " + v + " = " + (8 / v)); }
        catch (ArithmeticException e) { IO.println("cannot divide 8 by " + v); }
    }
}
```

```bash title="Shell"
java SafeDivide.java
```

```text title="Expected output"
8 / 2 = 4
cannot divide 8 by 0
8 / 4 = 2
```

### 2. Multi-catch, ordering, and `finally`

Bad numbers and missing elements share one message; zero division gets another.
`finally` prints `done` on every call.

```java title="CatchOrder.java"
void report(String[] w) {
    try {
        int a = Integer.parseInt(w[0]), b = Integer.parseInt(w[1]);
        IO.println("ratio: " + (a / b));
    } catch (NumberFormatException | ArrayIndexOutOfBoundsException e) {
        IO.println("bad input");
    } catch (ArithmeticException e) { IO.println("cannot divide by zero"); }
    finally { IO.println("done"); }
}
void main() {
    report(new String[]{"12", "3"});
    report(new String[]{"12", "0"});
    report(new String[]{"oops", "3"});
}
```

```bash title="Shell"
java CatchOrder.java
```

```text title="Expected output"
ratio: 4
done
cannot divide by zero
done
bad input
done
```

### 3. Throw a checked exception

A class (covered in `m04-01-classes-constructors`) can extend `Exception`
(extension is covered in `m04-05-inheritance-super`) to define a new checked
type. `super(message)` passes the text to the parent constructor.

```java title="Reserve.java"
class SoldOutException extends Exception {
    SoldOutException(String message) { super(message); }
}
void reserve(int seats) throws SoldOutException {
    if (seats > 5) throw new SoldOutException("only 5 seats available");
    IO.println("reserved " + seats);
}
void main() {
    try { reserve(3); reserve(9); }
    catch (SoldOutException e) { IO.println(e.getMessage()); }
}
```

```bash title="Shell"
java Reserve.java
```

```text title="Expected output"
reserved 3
only 5 seats available
```

`reserve(9)` throws, so its own print never runs. Because the exception is
checked, both `throws` and the catch are required.

## Gotchas

**Catch the most specific type first.** A broad `catch (Exception e)` before a
specific one makes the latter unreachable and the program will not compile.

**A catch must be able to match the thrown type.** Catching a checked exception
the `try` block cannot throw is a compile error. Unchecked types may always be
caught.

**`finally` runs almost always.** It also runs when `try` returns, and it does
not run if the JVM is stopped abruptly. Never `return` from `finally`: that
silently overrides the earlier result.

**`throw` and `throws` are different.** `throw` is a statement followed by one
object; `throws` follows a method's parameter list and names types.

**An empty catch hides the bug.** `catch (Exception e) { }` makes failure
invisible. Print useful context or rethrow a clearer exception.

**Exception objects carry a stack trace.** Use `e.printStackTrace()` while
debugging, but show users a short friendly message instead.

## Exercises

### 1. Catch division by zero

Write `SafeDivide.java` with `int[] values = {2, 0, 4}`. For each value, print
`8 / value = result`, or catch `ArithmeticException` and print
`cannot divide 8 by value`.

```text title="Expected output"
8 / 2 = 4
cannot divide 8 by 0
8 / 4 = 2
```

### 2. Use multi-catch and `finally`

Write `CatchOrder.java` with `void report(String[] words)` that parses two
integers and prints `ratio: first / second`. Catch
`NumberFormatException | ArrayIndexOutOfBoundsException` with `bad input`, catch
`ArithmeticException` with `cannot divide by zero`, and print `done` in
`finally`. Call it with `{"12","3"}`, `{"12","0"}`, `{"oops","3"}`.

```text title="Expected output"
ratio: 4
done
cannot divide by zero
done
bad input
done
```

### 3. Throw an unchecked exception

Write `CheckAge.java`. `void checkAge(int age)` throws
`IllegalArgumentException` for a negative age and otherwise prints
`age accepted: age`. Call it with `20` then `-1` in a `try` and print
`e.getMessage()` in the catch.

```text title="Expected output"
age accepted: 20
age must be >= 0: -1
```

### 4. Declare and handle a checked exception

Write `Reserve.java` with `SoldOutException extends Exception` (a `String`
constructor calls `super`). `void reserve(int seats) throws SoldOutException`
throws with message `only 5 seats available` when `seats > 5`. Call `3` then
`9` in a `try` and print the caught message.

```text title="Expected output"
reserved 3
only 5 seats available
```

## Solutions

### 1.

```java title="SafeDivide.java"
void main() {
    for (int v : new int[]{2, 0, 4}) {
        try { IO.println("8 / " + v + " = " + (8 / v)); }
        catch (ArithmeticException e) { IO.println("cannot divide 8 by " + v); }
    }
}
```

A separate `try` per iteration lets the loop continue after a failure.

### 2.

```java title="CatchOrder.java"
void report(String[] w) {
    try {
        int a = Integer.parseInt(w[0]), b = Integer.parseInt(w[1]);
        IO.println("ratio: " + (a / b));
    } catch (NumberFormatException | ArrayIndexOutOfBoundsException e) {
        IO.println("bad input");
    } catch (ArithmeticException e) { IO.println("cannot divide by zero"); }
    finally { IO.println("done"); }
}
void main() {
    report(new String[]{"12", "3"});
    report(new String[]{"12", "0"});
    report(new String[]{"oops", "3"});
}
```

The multi-catch groups two unrelated input mistakes; `finally` runs once per
call.

### 3.

```java title="CheckAge.java"
void checkAge(int age) {
    if (age < 0) throw new IllegalArgumentException("age must be >= 0: " + age);
    IO.println("age accepted: " + age);
}
void main() {
    try { checkAge(20); checkAge(-1); }
    catch (IllegalArgumentException e) { IO.println(e.getMessage()); }
}
```

`IllegalArgumentException` is unchecked, so no `throws` clause is needed.

### 4.

```java title="Reserve.java"
class SoldOutException extends Exception {
    SoldOutException(String message) { super(message); }
}
void reserve(int seats) throws SoldOutException {
    if (seats > 5) throw new SoldOutException("only 5 seats available");
    IO.println("reserved " + seats);
}
void main() {
    try { reserve(3); reserve(9); }
    catch (SoldOutException e) { IO.println(e.getMessage()); }
}
```

The checked type forces `throws` on `reserve` and a catch (or another
`throws`) in `main`.

## References

- [JLS §11 — Exceptions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html)
- [`java.lang.Throwable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html)
- [`java.lang.Exception`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Exception.html)
- [`java.lang.RuntimeException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/RuntimeException.html)
- [`java.lang.Error`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Error.html)
- [JLS §14.20 — The try Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
- [JLS §14.18 — The throw Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)

---
id: m02-02-variables-scope
module: m02-language-fundamentals
order: 2
title: Variables and scope
since: java-1.0
java_version: 25
prerequisites: [m02-01-primitives]
minutes: 30
---

## Why it exists

A program needs names for the values it works with. A **variable** is a named
storage location. Instead of repeating a value like `42` everywhere, you give it
a name like `answer` and use that name. If the value changes, you update it in
one place.

Variables also have **scope**: the part of the program where a name is visible.
Scope keeps code understandable. A variable created inside one block should not
accidentally leak into unrelated code. Learning scope early prevents a common
beginner frustration: "Why can't Java find my variable?"

This topic introduces local variables, assignment, `final`, and `var`. It uses
the primitive types from `m02-01-primitives` and stays inside simple `main`
methods so you can focus on names and visibility.

## Syntax

```java title="Variable declarations"
int count = 0;          // type, name, initial value
count = 1;              // assignment: change the value
final int limit = 10;   // final: cannot be assigned again
var message = "Hello";  // local variable type inference (Java 10+)
```

A local variable declaration has four common pieces:

- a type, such as `int`;
- a name, such as `count`;
- an optional initial value;
- a semicolon at the end.

```java title="Blocks and scope"
void main() {
    int outer = 1;
    if (outer > 0) {
        int inner = 2;
        IO.println(outer + inner);
    }
    // inner is not visible here
}
```

A **block** is code inside `{ ... }`. A local variable declared in a block is
visible from its declaration to the end of that block. Inner blocks can see
variables from outer blocks, but outer blocks cannot see variables declared
inside inner blocks.

`var` lets Java infer the type of a local variable from the value on the right
side. It has been available since Java 10. `var` does not mean "no type"; the
variable still has a specific type, decided at compile time.

## Examples

### Declare, assign, and read variables

This example shows the basic lifecycle of a variable: declare it, use it, then
assign a new value.

```java title="Counter.java"
void main() {
    int count = 1;
    IO.println("start: " + count);

    count = count + 1;
    IO.println("after add: " + count);

    count = 10;
    IO.println("reset: " + count);
}
```

```text title="Output"
start: 1
after add: 2
reset: 10
```

The first line creates `count` and gives it the value `1`. The `=` operator
assigns a value. In `count = count + 1`, Java first reads the current value of
`count`, adds 1, and then stores the result back into the same variable.

### Use `final` and `var`

`final` protects a variable from being reassigned. `var` reduces repetition when
the type is obvious from the initializer.

```java title="FinalAndVar.java"
void main() {
    final int maxSeats = 5;
    var occupied = 3;
    var remaining = maxSeats - occupied;

    IO.println("max: " + maxSeats);
    IO.println("occupied: " + occupied);
    IO.println("remaining: " + remaining);
}
```

```text title="Output"
max: 5
occupied: 3
remaining: 2
```

`maxSeats` cannot be assigned again after its initial value. That is useful for
values that should stay constant. `occupied` and `remaining` are inferred as
`int` because the expressions on the right produce `int` values.

### Understand block scope

Variables live only inside the block where they are declared.

```java title="ScopeDemo.java"
void main() {
    var outside = "visible outside";

    if (true) {
        var inside = "visible inside";
        IO.println(outside);
        IO.println(inside);
    }

    IO.println(outside);
}
```

```text title="Output"
visible outside
visible inside
visible outside
```

The `if` block can read `outside` because it was declared in the outer block.
The `inside` variable exists only inside the `if` block. Trying to print
`inside` after the block ends would be a compile-time error because the name is
out of scope.

## Gotchas

**A variable must be declared before use.** Java reads code in order. You cannot
use a local variable name before its declaration, even if you assign it later.

**Local variables must be initialized before reading.** If you declare
`int total;` and try to print it before assigning a value, the compiler rejects
the code. Java wants to avoid reading an undefined local value.

**`final` means "cannot be reassigned".** It does not mean "can never change in
any way". For primitive values, this is simple: you cannot assign a new value.
For objects, which you will learn later, `final` means the variable cannot point
to a different object.

**`var` still needs enough information.** You cannot write `var x;` because Java
has no value to infer the type from. You also cannot use `var` for fields or
method parameters in this beginner context; use it for local variables with an
initializer.

**Scope ends at the block.** A variable declared inside `{ ... }` disappears at
the closing brace. If you need the value later, declare it in the outer block.

**Names matter.** Java is case-sensitive: `total` and `Total` are different
names. Use clear names that describe the value, such as `maxSeats` or
`remaining`, instead of short names like `x` unless the meaning is obvious.

## Exercises

### 1. Track a score

Create `Score.java`. Declare an `int` variable named `score` with value `10`,
print it, add `5`, and print it again.

```text title="Expected output"
score: 10
score: 15
```

### 2. Use a final limit

Create `TicketLimit.java`. Declare a `final int` named `limit` with value `4`
and a regular `int` named `sold` with value `1`. Increase `sold` by 2 and print
both values.

```text title="Expected output"
limit: 4
sold: 3
```

### 3. Infer types with var

Create `VarDemo.java`. Use `var` to create a variable named `city` with value
`"Oslo"` and a variable named `year` with value `2026`. Print both values.

```text title="Expected output"
city: Oslo
year: 2026
```

### 4. Compute inside a block

Create `BlockTotal.java`. Declare `int base = 100;` in `main`. Inside an `if`
block that always runs, declare `int bonus = 25;`, compute a total, and print
`total: 125`. Do not declare `bonus` outside the block.

```text title="Expected output"
total: 125
```

## Solutions

### 1. Track a score

```java title="Score.java"
void main() {
    int score = 10;
    IO.println("score: " + score);

    score = score + 5;
    IO.println("score: " + score);
}
```

The variable is declared once. The second assignment changes the value stored in
the same variable.

### 2. Use a final limit

```java title="TicketLimit.java"
void main() {
    final int limit = 4;
    int sold = 1;
    sold = sold + 2;

    IO.println("limit: " + limit);
    IO.println("sold: " + sold);
}
```

`limit` is `final`, so it cannot be reassigned. `sold` is a normal variable and
can change as tickets are sold.

### 3. Infer types with var

```java title="VarDemo.java"
void main() {
    var city = "Oslo";
    var year = 2026;

    IO.println("city: " + city);
    IO.println("year: " + year);
}
```

Java infers `city` as a String and `year` as an `int` from the initializers.
The variables still have normal static types.

### 4. Compute inside a block

```java title="BlockTotal.java"
void main() {
    int base = 100;

    if (true) {
        int bonus = 25;
        int total = base + bonus;
        IO.println("total: " + total);
    }
}
```

`bonus` and `total` are scoped to the `if` block. They can read `base` from the
outer block, but they are not visible after the block ends.

## References

- [JLS §4.12 — Variables](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)
- [JLS §6.3 — Scope of a Declaration](https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html)
- [JLS §14.4 — Local Variable Declaration Statements](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
- [JLS §14.4.1 — Local Variable Declarators and Types](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.4.1)

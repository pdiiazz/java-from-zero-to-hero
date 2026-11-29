---
id: m02-04-conversions
module: m02-language-fundamentals
order: 4
title: Conversions and casts
since: java-1.0
java_version: 25
prerequisites: [m02-01-primitives, m02-02-variables-scope]
minutes: 30
---

## Why it exists

Real programs rarely keep every value in the same type forever. You may read a
`double` measurement, need an `int` count, or combine an `int` with a `double`
in one calculation. Java needs clear rules for when a value can change type
automatically and when you must ask for the conversion explicitly.

These rules protect you from accidental data loss. Converting an `int` to a
`double` is safe because a `double` can represent that whole-number value as a
decimal number. Converting a `double` to an `int` is different: the fractional
part cannot be kept in an `int`. Java makes you write a **cast** so the loss is
visible in the code.

This topic builds on primitive types from `m02-01-primitives` and variables from
`m02-02-variables-scope`. It also connects to numeric behavior from
`m02-03-numbers`, where integer division and overflow already showed that number
types matter.

## Syntax

```java title="Widening and narrowing"
int count = 7;
double asDouble = count;      // widening: automatic

double price = 19.99;
int wholePrice = (int) price; // narrowing: explicit cast
```

A **widening conversion** moves to a type that can represent the value without
losing that kind of information. Java performs it automatically. A **narrowing
conversion** may lose information or change the value, so Java requires an
explicit cast: `(targetType) value`.

```java title="Numeric promotion in expressions"
int items = 3;
double pricePerItem = 2.5;
double total = items * pricePerItem; // items promoted to double

int a = 7;
int b = 2;
double result = (double) a / b; // 3.5
```

When operators combine different numeric types, Java promotes values to a common
type before computing. If you want floating-point division from integer
variables, cast one operand before the division happens.

## Examples

### Widen values safely

Widening conversions are common and usually invisible.

```java title="Widening.java"
void main() {
    int seats = 42;
    long seatsLong = seats;
    double seatsDouble = seatsLong;

    IO.println("int: " + seats);
    IO.println("long: " + seatsLong);
    IO.println("double: " + seatsDouble);
}
```

```text title="Output"
int: 42
long: 42
double: 42.0
```

The value moves from `int` to `long` to `double` without a cast. Each target
type can represent the original whole number. Notice that the `double` prints as
`42.0`, showing that it is now a decimal type.

### Cast when information may be lost

A narrowing cast tells Java, "I know this may lose information; do it anyway."

```java title="Narrowing.java"
void main() {
    double price = 19.99;
    int whole = (int) price;
    long big = 3_000_000_000L;
    int narrowed = (int) big;

    IO.println("price: " + price);
    IO.println("whole: " + whole);
    IO.println("big: " + big);
    IO.println("narrowed: " + narrowed);
}
```

```text title="Output"
price: 19.99
whole: 19
big: 3000000000
narrowed: -1294967296
```

Casting `19.99` to `int` truncates the fractional part; it does not round.
Casting the large `long` to `int` produces an overflowed value because the
number is outside the `int` range. The cast makes the conversion explicit, but it
does not make it safe.

### Control promotion in calculations

Casts are often used to control how an expression is evaluated.

```java title="Promotion.java"
void main() {
    int points = 7;
    int games = 2;
    double averageWrong = points / games;
    double averageRight = (double) points / games;

    IO.println("wrong: " + averageWrong);
    IO.println("right: " + averageRight);
}
```

```text title="Output"
wrong: 3.0
right: 3.5
```

In the first calculation, `points / games` is integer division, so it produces
`3`. That `int` is then widened to `double`. In the second calculation, casting
`points` to `double` causes floating-point division, preserving the fractional
part.

## Gotchas

**Casting does not round.** `(int) 19.99` becomes `19`, not `20`. If you need
rounding, use `Math.round` and be aware of the return type.

**A cast cannot fix an impossible value.** Narrowing a `long` outside the `int`
range produces an overflowed `int`. Always check whether the target type can
represent the value.

**Promotion happens before assignment.** In `double result = 7 / 2;`, the
division happens as integer division first. The widening to `double` happens too
late to recover the lost fraction.

**`char` is numeric underneath.** A `char` stores a UTF-16 code unit and can be
widened to `int`. That can be useful, but it can also surprise you if you expect
characters to behave only like text.

**Casts make intent visible, not correct.** The compiler accepts a narrowing cast
because you asked for it. You are responsible for deciding whether losing the
fraction or narrowing the range is acceptable.

**Avoid unnecessary casts.** If Java can widen safely, let it. Extra casts make
code noisier and can hide the real type you meant to use.

## Exercises

### 1. Convert an int to double

Create `IntToDouble.java`. Store `12` in an `int`, assign it to a `double`, and
print both values.

```text title="Expected output"
int: 12
double: 12.0
```

### 2. Truncate a price

Create `TruncatePrice.java`. Store `49.95` in a `double`, cast it to `int`, and
print both values.

```text title="Expected output"
double: 49.95
int: 49
```

### 3. Fix the average

Create `AverageFix.java`. Store `5` correct answers out of `2` attempts as
integers just for this exercise's arithmetic, then print the integer result and
the corrected `double` result by casting before division.

```text title="Expected output"
integer: 2
double: 2.5
```

### 4. Widen through a calculation

Create `MixedMath.java`. Multiply an `int` value `3` by a `double` value `1.5`
and print the result.

```text title="Expected output"
result: 4.5
```

## Solutions

### 1. Convert an int to double

```java title="IntToDouble.java"
void main() {
    int count = 12;
    double asDouble = count;

    IO.println("int: " + count);
    IO.println("double: " + asDouble);
}
```

This is a widening conversion. Java can do it automatically because every `int`
value can be represented as a `double` value.

### 2. Truncate a price

```java title="TruncatePrice.java"
void main() {
    double price = 49.95;
    int whole = (int) price;

    IO.println("double: " + price);
    IO.println("int: " + whole);
}
```

The cast is required because converting `double` to `int` may lose the fractional
part. The value is truncated toward zero.

### 3. Fix the average

```java title="AverageFix.java"
void main() {
    int correct = 5;
    int attempts = 2;
    int integerResult = correct / attempts;
    double doubleResult = (double) correct / attempts;

    IO.println("integer: " + integerResult);
    IO.println("double: " + doubleResult);
}
```

The cast changes the type of `correct` before division, so Java uses
floating-point division. Without the cast, the fraction is lost first.

### 4. Widen through a calculation

```java title="MixedMath.java"
void main() {
    int count = 3;
    double factor = 1.5;
    double result = count * factor;

    IO.println("result: " + result);
}
```

Java promotes `count` to `double` before multiplying. The result is a `double`,
so storing it in a `double` variable is natural.

## References

- [JLS §5 — Conversions and Promotions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html)
- [`java.lang.Number`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Number.html)
- [`java.lang.Double`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Double.html)
- [JLS §5.1.2 — Widening Primitive Conversion](https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.2)
- [JLS §5.1.3 — Narrowing Primitive Conversion](https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.1.3)

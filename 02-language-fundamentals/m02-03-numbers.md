---
id: m02-03-numbers
module: m02-language-fundamentals
order: 3
title: Operators and numbers
since: java-1.0
java_version: 25
prerequisites: [m02-01-primitives, m02-02-variables-scope]
minutes: 35
---

## Why it exists

Programs do more than store values. They calculate totals, compare results,
decide whether a number is within a range, and update counters. Java provides
**operators** for these jobs: symbols like `+`, `*`, `<`, and `==` that tell
the program how to combine or compare values.

Numbers also have edge cases. Integer division drops the fractional part,
division by zero behaves differently for integers and floating-point numbers,
and very large integer calculations can overflow. These are not obscure details;
they show up in everyday code. Learning them now gives you a reliable mental
model before you write conditionals, loops, and arrays.

This topic builds on primitive types from `m02-01-primitives` and variable
declarations from `m02-02-variables-scope`.

## Syntax

```java title="Common operators"
int sum = 3 + 4;        // addition
int diff = 9 - 2;       // subtraction
int product = 6 * 7;    // multiplication
int quotient = 7 / 2;   // integer division: 3
int remainder = 7 % 2;  // remainder: 1

boolean same = sum == 7;
boolean bigger = sum > 5;
boolean ready = same && bigger;
```

Arithmetic operators work on numeric types. Comparison operators such as `==`,
`!=`, `<`, `<=`, `>`, and `>=` produce a `boolean` result. Logical operators
combine boolean values: `&&` means "and", `||` means "or", and `!` means "not".

```java title="Update operators"
int count = 0;
count++;      // add 1
count += 5;   // add 5
count *= 2;   // multiply by 2
```

```java title="Math helpers"
double root = Math.sqrt(81);      // 9.0
int biggerValue = Math.max(3, 9); // 9
long rounded = Math.round(3.7);   // 4
```

`Math` is a class in `java.lang` with useful numeric methods. You call them
with the class name, like `Math.max(...)`. Operator precedence matters:
multiplication and division happen before addition and subtraction unless you
use parentheses.

When you need random numbers in new code, prefer `RandomGenerator`
(Java 17+) over `Math.random()`. `RandomGenerator` gives you a clear method
name for the kind of value you want, such as `nextInt(...)`, and it makes the
source of randomness explicit in your code.

```java title="Random numbers"
RandomGenerator random = RandomGenerator.getDefault();
int die = random.nextInt(1, 7); // 1 through 6
IO.println("die: " + die);
```

This example picks a random integer from 1 up to, but not including, 7. Because
the result is random, you would not write a fixed expected-output test for it
the same way you do for deterministic calculations.

## Examples

### Do arithmetic and compare values

This example combines arithmetic, comparison, and logical operators.

```java title="Calculator.java"
void main() {
    int apples = 4;
    int oranges = 6;
    int totalFruit = apples + oranges;
    int points = 7 * 3;
    boolean enoughFruit = totalFruit >= 10;
    boolean exactPoints = points == 21;
    boolean canProceed = enoughFruit && exactPoints;

    IO.println("total fruit: " + totalFruit);
    IO.println("points: " + points);
    IO.println("enough fruit: " + enoughFruit);
    IO.println("exact points: " + exactPoints);
    IO.println("can proceed: " + canProceed);
}
```

```text title="Output"
total fruit: 10
points: 21
enough fruit: true
exact points: true
can proceed: true
```

The comparisons produce `boolean` values. The `&&` operator returns `true` only
when both sides are `true`. Parentheses are not needed here, but when an
expression gets complicated, parentheses make the order clear.

### Watch integer division and remainder

Integer division is one of the most common beginner surprises.

```java title="DivisionDemo.java"
void main() {
    int whole = 7 / 2;
    int remainder = 7 % 2;
    double exact = 7.0 / 2;
    int minutes = 135;
    int hours = minutes / 60;
    int leftoverMinutes = minutes % 60;

    IO.println("whole: " + whole);
    IO.println("remainder: " + remainder);
    IO.println("exact: " + exact);
    IO.println("hours: " + hours);
    IO.println("leftover: " + leftoverMinutes);
}
```

```text title="Output"
whole: 3
remainder: 1
exact: 3.5
hours: 2
leftover: 15
```

When both sides of `/` are integers, Java performs integer division and discards
the fractional part. It does not round. The `%` operator gives the remainder.
When one side is a `double`, Java performs floating-point division.

### See numeric edge cases

Some numeric behavior is defined by Java's rules, even when it looks strange.

```java title="NumberEdges.java"
void main() {
    int max = Integer.MAX_VALUE;
    int overflow = max + 1;
    double positiveInfinity = 1.0 / 0.0;
    double notANumber = 0.0 / 0.0;

    IO.println("max: " + max);
    IO.println("overflow: " + overflow);
    IO.println("infinity: " + positiveInfinity);
    IO.println("nan: " + notANumber);
    IO.println("sqrt: " + Math.sqrt(81));
}
```

```text title="Output"
max: 2147483647
overflow: -2147483648
infinity: Infinity
nan: NaN
sqrt: 9.0
```

`Integer.MAX_VALUE + 1` overflows because `int` cannot represent a larger value.
Floating-point division by zero produces `Infinity` or `NaN` instead of crashing
the program. Integer division by zero is different: it fails at runtime.

## Gotchas

**Integer division truncates.** `7 / 2` is `3`, not `3.5` and not `4`. If you
need the fractional part, make at least one operand a `double`, such as
`7.0 / 2`.

**Integer division by zero crashes.** An expression like `1 / 0` using integers
fails at runtime with an `ArithmeticException`. Floating-point `1.0 / 0.0`
produces `Infinity`, which can be even more confusing if you do not expect it.

**Overflow is silent for integers.** Going past `Integer.MAX_VALUE` wraps around.
Java does not automatically promote the result to `long`. If the range matters,
use `long` or checked arithmetic methods such as `Math.addExact`.

**Operator precedence can surprise you.** `1 + 2 * 3` is `7`, not `9`, because
multiplication happens before addition. Use parentheses when they make the intent
clear: `(1 + 2) * 3`.

**`==` compares primitive values, not object contents.** For primitives like
`int` and `boolean`, `==` does what you expect. Later, when you compare objects,
`==` checks identity and `.equals()` checks content. Keep that distinction in
mind.

**Floating-point numbers are approximations.** Values like `double` and `float`
are great for many calculations, but they cannot represent every decimal exactly.
For money or exact decimal rules, Java has `BigDecimal` (covered much later).
For now, use `double` for simple decimal examples and expect small representation
details.

## Exercises

### 1. Calculate a total

Create `TotalPrice.java`. A notebook costs `3` units and you buy `4` notebooks.
Compute the total and print it.

```text title="Expected output"
total: 12
```

### 2. Split minutes into hours

Create `TimeSplit.java`. Given `130` minutes, compute the number of whole hours
and remaining minutes.

```text title="Expected output"
hours: 2
minutes: 10
```

### 3. Compare two scores

Create `ScoreCheck.java`. Store `scoreA = 18` and `scoreB = 21`. Print whether
`scoreB` is greater than `scoreA`, and whether both scores are at least `10`.

```text title="Expected output"
b higher: true
both at least 10: true
```

### 4. Use Math.max

Create `MaxValue.java`. Store `7` and `12`, use `Math.max` to find the larger
value, and print it.

```text title="Expected output"
max: 12
```

## Solutions

### 1. Calculate a total

```java title="TotalPrice.java"
void main() {
    int price = 3;
    int quantity = 4;
    int total = price * quantity;

    IO.println("total: " + total);
}
```

The `*` operator multiplies two `int` values. Storing the result in `total`
makes the code easier to read than printing the expression directly.

### 2. Split minutes into hours

```java title="TimeSplit.java"
void main() {
    int totalMinutes = 130;
    int hours = totalMinutes / 60;
    int minutes = totalMinutes % 60;

    IO.println("hours: " + hours);
    IO.println("minutes: " + minutes);
}
```

Integer division gives the whole hours, and `%` gives the remaining minutes.
This pattern is common whenever you split a total into groups and leftovers.

### 3. Compare two scores

```java title="ScoreCheck.java"
void main() {
    int scoreA = 18;
    int scoreB = 21;
    boolean bHigher = scoreB > scoreA;
    boolean bothAtLeast10 = scoreA >= 10 && scoreB >= 10;

    IO.println("b higher: " + bHigher);
    IO.println("both at least 10: " + bothAtLeast10);
}
```

Comparison operators produce `boolean` values. The `&&` operator checks that
both comparisons are true.

### 4. Use Math.max

```java title="MaxValue.java"
void main() {
    int left = 7;
    int right = 12;
    int max = Math.max(left, right);

    IO.println("max: " + max);
}
```

`Math.max` returns the larger of two values. It is clearer than writing the
comparison logic by hand when you only need the maximum.

## References

- [`java.lang.Math`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html)
- [`java.lang.StrictMath`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StrictMath.html)
- [`java.util.random.RandomGenerator`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/random/RandomGenerator.html)
- [JEP 356 — Enhanced Pseudo-Random Number Generators](https://openjdk.org/jeps/356)
- [`java.lang.Integer`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html)
- [JLS §15.17 — Multiplicative Operators](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17)
- [JLS §15.18 — Additive Operators](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.18)

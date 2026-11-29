---
id: m03-03-bigdecimal-biginteger
module: m03-text-numbers-time
order: 3
title: BigDecimal and BigInteger
since: java-1.1
java_version: 25
prerequisites: [m02-03-numbers, m03-01-string]
minutes: 25
---

## Why it exists

The primitive types from `m02-03-numbers` are fast, but they have two limits. `double` stores numbers in binary, so a decimal such as `0.1` cannot be represented exactly; `long` has a fixed range and silently wraps around on overflow. For prices, interest rates and exact integer arithmetic, that is not good enough.

`BigDecimal` stores a decimal value and a **scale** (the number of digits after the decimal point), so `19.99` means exactly what it says. `BigInteger` stores a signed integer with as many digits as memory allows. Both are immutable objects from `java.math`: every operation returns a new value, and neither throws an arithmetic exception just because a primitive type would have overflowed.

Use them when exactness matters more than raw speed. A game loop or a physical measurement is usually fine with `int` or `double`; an invoice is not.

## Syntax

```java title="Construction and arithmetic"
import java.math.BigDecimal;
import java.math.BigInteger;
import java.math.RoundingMode;

BigDecimal price = new BigDecimal("19.99");  // from text: exact
BigDecimal fromDouble = BigDecimal.valueOf(0.1); // via Double.toString: safe
BigInteger big = BigInteger.valueOf(42L);

BigDecimal sum = price.add(new BigDecimal("0.01")); // 20.00
BigInteger bigger = big.multiply(BigInteger.TEN);   // 420
```

Never write `new BigDecimal(0.1)`: that constructor takes the binary `double` and records its long decimal expansion. `BigDecimal.valueOf(0.1)` uses the short decimal text `"0.1"` instead.

| Need | BigDecimal | BigInteger |
| ---- | ---------- | ---------- |
| Build | `new BigDecimal("1.25")`, `valueOf(1.25)` | `valueOf(42L)`, `new BigInteger("123...")` |
| Arithmetic | `add`, `subtract`, `multiply`, `divide` | `add`, `subtract`, `multiply`, `divide`, `mod` |
| Compare | `compareTo` (numeric), `equals` (also scale) | `compareTo`, `equals` |
| Inspect | `scale()`, `precision()`, `stripTrailingZeros()` | `bitLength()`, `signum()` |
| Special | `setScale(n, RoundingMode.X)` | `pow(n)`, `gcd(x)`, `isProbablePrime(n)` |

**Scale** is the number of digits to the right of the decimal point. `new BigDecimal("1.00")` has scale 2, precision 3 and the same numeric value as `new BigDecimal("1")`, whose scale is 0.

Rounding is explicit. Common `RoundingMode` values are `HALF_UP` (the school rule: 5 rounds away from zero), `HALF_EVEN` (banker's rounding, the default for many BigDecimal operations), `DOWN` (toward zero) and `CEILING` (toward positive infinity).

```java title="Dividing exactly"
BigDecimal one = BigDecimal.ONE;
BigDecimal three = new BigDecimal("3");
BigDecimal approximate = one.divide(three, 4, RoundingMode.HALF_UP); // 0.3333
```

Without a scale and rounding mode, `divide` throws `ArithmeticException` when the quotient does not terminate. `MathContext` is the alternative when you want a fixed number of significant digits instead of a fixed scale.

## Examples

### 1. Decimal arithmetic versus binary floating point

```java title="Decimal.java"
import java.math.BigDecimal;

void main() {
    double d = 0.1 + 0.2;
    BigDecimal a = new BigDecimal("0.1");
    BigDecimal b = new BigDecimal("0.2");
    IO.println("double=" + d);
    IO.println("big=" + a.add(b));
}
```

```bash title="Shell"
java Decimal.java
```

```text title="Expected output"
double=0.30000000000000004
big=0.3
```

The `double` result is the nearest binary value to the sum, printed with the shortest decimal that identifies it. `BigDecimal` adds decimal values, so the answer is exactly `0.3`.

### 2. Round money and divide with a chosen scale

```java title="Money.java"
import java.math.BigDecimal;
import java.math.MathContext;
import java.math.RoundingMode;

void main() {
    BigDecimal price = new BigDecimal("19.995");
    IO.println("rounded=" + price.setScale(2, RoundingMode.HALF_UP));
    IO.println("divide=" + BigDecimal.ONE.divide(
            new BigDecimal("3"), 4, RoundingMode.HALF_UP));
    IO.println("digits=" + BigDecimal.ONE.divide(
            new BigDecimal("3"), new MathContext(5)));
}
```

```bash title="Shell"
java Money.java
```

```text title="Expected output"
rounded=20.00
divide=0.3333
digits=0.33333
```

`setScale` keeps two decimal places, including trailing zeroes. `divide(x, 4, mode)` fixes the scale; `divide(x, MathContext)` fixes significant digits instead.

### 3. Integers larger than `long`

```java title="Huge.java"
import java.math.BigInteger;

void main() {
    BigInteger n = new BigInteger("9007199254740993");
    IO.println("next=" + n.add(BigInteger.ONE));
    IO.println("pow=" + BigInteger.TWO.pow(10));
    IO.println("mod=" + new BigInteger("17").mod(BigInteger.valueOf(5)));
}
```

```bash title="Shell"
java Huge.java
```

```text title="Expected output"
next=9007199254740994
pow=1024
mod=2
```

`add` returns a new object; `n` itself is unchanged. `mod` gives the positive remainder, which is what hash and clock calculations usually want.

## Gotchas

**`new BigDecimal(double)` preserves the binary error.** It produces `0.1000000000000000055511151231257827021181583404541015625` for `0.1`. Build from a string or use `BigDecimal.valueOf(double)`; both take the short decimal form you expect.

**`equals` also compares scale.** `new BigDecimal("1.0").equals(new BigDecimal("1.00"))` is `false`, while `compareTo(...) == 0` is `true`. For numeric equality use `compareTo`; use `equals` only when the exact scale matters too.

**`divide` can throw for repeating decimals.** `BigDecimal.ONE.divide(new BigDecimal("3"))` has no exact finite decimal result and throws `ArithmeticException`. Supply a scale and a `RoundingMode`, or a `MathContext`.

**Scale is not precision.** `new BigDecimal("0.001")` has scale 3 but precision 1. `stripTrailingZeros()` can reveal the numeric value without the padding, and `setScale` changes padding without changing the number.

**BigInteger is slower than `long`.** It is exact, not free: each operation allocates an object and works digit by digit. Use it for large identifiers, cryptography exercises and combinatorics, not for an ordinary loop counter.

**Immutability means you must keep the result.** `price.setScale(2, RoundingMode.HALF_UP);` as a standalone statement changes nothing. Assign the
returned value or print it directly.

## Exercises

### 1. Add two prices exactly

Write `AddMoney.java` that adds `new BigDecimal("2.35")` and `new BigDecimal("4.65")` and prints the sum.

```text title="Expected output"
6.00
```

### 2. Round with the school rule

Write `Round.java` that rounds `new BigDecimal("7.845")` to two decimal places with `RoundingMode.HALF_UP` and prints the result.

```text title="Expected output"
7.85
```

### 3. Divide to four decimal places

Write `Fraction.java` that divides `1` by `8` with scale 4 and `RoundingMode.HALF_UP`. Keep the trailing zero.

```text title="Expected output"
0.1250
```

### 4. Compute a very large power

Write `Power.java` that prints `2` raised to the 64th power as a `BigInteger`.

```text title="Expected output"
18446744073709551616
```

## Solutions

### 1.

```java title="AddMoney.java"
import java.math.BigDecimal;

void main() {
    BigDecimal sum = new BigDecimal("2.35").add(new BigDecimal("4.65"));
    IO.println(sum);
}
```

String construction keeps the decimal values exact. The result has scale 2
because both operands have scale 2.

### 2.

```java title="Round.java"
import java.math.BigDecimal;
import java.math.RoundingMode;

void main() {
    IO.println(new BigDecimal("7.845").setScale(2, RoundingMode.HALF_UP));
}
```

`HALF_UP` rounds the third decimal `5` away from zero, giving `7.85`. The default rounding mode for some BigDecimal operations is `HALF_EVEN`, so state the mode you want.

### 3.

```java title="Fraction.java"
import java.math.BigDecimal;
import java.math.RoundingMode;

void main() {
    IO.println(BigDecimal.ONE.divide(
            new BigDecimal("8"), 4, RoundingMode.HALF_UP));
}
```

The quotient terminates, but asking for scale 4 pads it with a zero.

### 4.

```java title="Power.java"
import java.math.BigInteger;

void main() {
    IO.println(BigInteger.TWO.pow(64));
}
```

`2^64` exceeds the range of `long`; `BigInteger` grows to hold every digit.

## References

- [`java.math.BigDecimal`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html)
- [`java.math.BigInteger`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigInteger.html)
- [`java.math.RoundingMode`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/RoundingMode.html)
- [`java.math.MathContext`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/MathContext.html)
- [JLS §4.2.4 — Floating-Point Types, Formats, and Values](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)

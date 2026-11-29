---
id: m02-01-primitives
module: m02-language-fundamentals
order: 1
title: Primitives and wrappers
since: java-1.0
java_version: 25
prerequisites: []
minutes: 30
---

## Why it exists

Every program works with data: numbers, true/false answers, single characters,
and larger pieces of text. Java gives you a small set of built-in **primitive
types** for the simplest values. A primitive holds the value itself, not an
object. That makes primitives fast, predictable, and easy to reason about when
you are starting out.

Java also provides **wrapper types** such as `Integer` and `Boolean`. A wrapper
is an object that contains a primitive value. You will meet wrappers more often
later when you store values in collections
(covered in `m06-01-collection-contracts`), but it
helps to know they exist now because Java can convert between a primitive and
its wrapper automatically in many situations. This automatic conversion is called
**autoboxing** (primitive to wrapper) and **unboxing** (wrapper to primitive).

For now, focus on the eight primitive types. They are the foundation for
variables, calculations, conditions, and arrays in the next topics.

## Syntax

```java title="Primitive declarations"
int count = 3;
double price = 19.99;
boolean ready = true;
char grade = 'A';
long population = 8_000_000_000L;
float ratio = 0.5f;
byte small = 120;
short year = 2026;
```

The eight primitive types are:

| Type | What it holds | Typical example |
|------|---------------|-----------------|
| `byte` | small whole number | `120` |
| `short` | small whole number | `2026` |
| `int` | whole number | `42` |
| `long` | large whole number | `8_000_000_000L` |
| `float` | decimal number | `0.5f` |
| `double` | decimal number | `19.99` |
| `boolean` | true or false | `true` |
| `char` | one UTF-16 code unit | `'A'` |

```java title="Wrappers and literals"
Integer boxed = 42;      // autoboxing: int -> Integer
int unboxed = boxed;     // unboxing: Integer -> int

int million = 1_000_000; // underscores make numbers easier to read
char newline = '\n';     // escape sequence
```

`int` and `double` are the defaults you will use most. Use `long` when an
integer may be larger than `int` can hold, and add `L` to the literal. Use
`float` only when you have a specific reason; float literals need an `f` suffix.
`char` uses single quotes; text strings use double quotes and are covered later
with objects.

## Examples

### Choose the right primitive

This example stores different kinds of information in the types that fit them.

```java title="Kinds.java"
void main() {
    int apples = 6;
    double pricePerApple = 0.75;
    boolean onSale = true;
    char size = 'M';

    IO.println("apples: " + apples);
    IO.println("price: " + pricePerApple);
    IO.println("on sale: " + onSale);
    IO.println("size: " + size);
}
```

```text title="Output"
apples: 6
price: 0.75
on sale: true
size: M
```

Each variable has a type and a name. The type tells Java what kind of value is
allowed. `int` stores whole numbers, `double` stores decimal numbers, `boolean`
stores `true` or `false`, and `char` stores exactly one character in single
quotes.

### Use wrappers for conversions

Wrappers include useful helper methods. Here, `Integer.parseInt` turns text
into an `int`, and `Character.toUpperCase` converts a character.

```java title="WrapperHelpers.java"
void main() {
    int parsed = Integer.parseInt("42");
    char upper = Character.toUpperCase('j');

    IO.println("parsed: " + parsed);
    IO.println("upper: " + upper);
    IO.println("max int: " + Integer.MAX_VALUE);
}
```

```text title="Output"
parsed: 42
upper: J
max int: 2147483647
```

The text `"42"` is not a number you can calculate with until it is parsed.
`Integer.MAX_VALUE` is a constant that tells you the largest value an `int` can
store. These helpers live on wrapper classes, even when you are working with
primitive values.

### See autoboxing and unboxing

Java can move between `int` and `Integer` automatically. This is convenient, but
it is still a real conversion.

```java title="Boxing.java"
void main() {
    Integer boxed = 10;      // autoboxing
    int unboxed = boxed;     // unboxing
    Integer sum = boxed + 5; // unbox, add, box again

    IO.println("boxed: " + boxed);
    IO.println("unboxed: " + unboxed);
    IO.println("sum: " + sum);
}
```

```text title="Output"
boxed: 10
unboxed: 10
sum: 15
```

The arithmetic works because Java unboxes `boxed` to an `int`, performs the
addition, and then boxes the result back into an `Integer`. You do not need to
write the conversion yourself, but you should know it is happening.

## Gotchas

**`int` has limits.** An `int` can hold values from -2,147,483,648 to
2,147,483,647. A calculation that goes past that range does not automatically
become a larger type; it overflows. Use `long` when the values can be large.

**`long` literals need `L`.** Writing `8000000000` without `L` is treated as an
`int` literal, and it is too big for `int`. Write `8_000_000_000L` so Java knows
it is a `long`.

**`float` literals need `f`.** A decimal literal like `0.5` is a `double` by
default. If you want a `float`, write `0.5f`. For most beginner code, prefer
`double`.

**`char` is not the same as a String.** A `char` uses single quotes and holds
one UTF-16 code unit, such as `'A'`. Text in double quotes, such as `"A"`, is a
String, which is a different kind of value.

**Unboxing a null wrapper fails.** If an `Integer` variable contains `null` and
Java tries to unbox it to `int`, the program fails with a
`NullPointerException`. Until you learn object references in detail, avoid
unnecessary boxing.

**Wrappers are not just "fancy primitives".** `Integer` values are objects.
Comparing wrappers with `==` checks object identity, not numeric value in the
way beginners usually expect. For numbers, compare primitive values or use
`equals` when working with objects.

## Exercises

### 1. Describe a book

Create a compact source file named `BookInfo.java`. Declare an `int` named
`pages` with value `320`, a `double` named `price` with value `24.99`, and a
`boolean` named `available` with value `true`. Print them as shown.

```text title="Expected output"
pages: 320
price: 24.99
available: true
```

### 2. Parse and add

Create a compact source file named `ParseAdd.java`. Parse the strings `"15"` and
`"27"` into `int` values, add them, and print the sum.

```text title="Expected output"
sum: 42
```

### 3. Inspect limits

Create a compact source file named `Limits.java`. Print the smallest and largest
`int` values using constants from `Integer`.

```text title="Expected output"
min: -2147483648
max: 2147483647
```

### 4. Convert a character

Create a compact source file named `UpperChar.java`. Store the character `'m'`
in a `char` variable, convert it to upper case with `Character.toUpperCase`, and
print the result.

```text title="Expected output"
upper: M
```

## Solutions

### 1. Describe a book

```java title="BookInfo.java"
void main() {
    int pages = 320;
    double price = 24.99;
    boolean available = true;

    IO.println("pages: " + pages);
    IO.println("price: " + price);
    IO.println("available: " + available);
}
```

The three variables use primitive types that match the data: a whole number, a
decimal number, and a true/false value.

### 2. Parse and add

```java title="ParseAdd.java"
void main() {
    int first = Integer.parseInt("15");
    int second = Integer.parseInt("27");
    int sum = first + second;

    IO.println("sum: " + sum);
}
```

`Integer.parseInt` converts text containing digits into an `int`. After parsing,
the values behave like normal numbers and can be added with `+`.

### 3. Inspect limits

```java title="Limits.java"
void main() {
    IO.println("min: " + Integer.MIN_VALUE);
    IO.println("max: " + Integer.MAX_VALUE);
}
```

`Integer.MIN_VALUE` and `Integer.MAX_VALUE` are constants on the `Integer`
wrapper class. They describe the range of the primitive `int` type.

### 4. Convert a character

```java title="UpperChar.java"
void main() {
    char letter = 'm';
    char upper = Character.toUpperCase(letter);

    IO.println("upper: " + upper);
}
```

`Character.toUpperCase` is a helper method on the `Character` wrapper class. It
takes a `char` and returns the upper-case form when one exists.

## References

- [JLS §4.2 — Primitive Types and Values](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)
- [`java.lang.Integer`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html)
- [`java.lang.Boolean`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Boolean.html)
- [`java.lang.Character`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Character.html)
- [`java.lang.Double`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Double.html)

---
id: m02-05-conditionals
module: m02-language-fundamentals
order: 5
title: Conditionals and switch
since: java-1.0
java_version: 25
prerequisites: [m02-01-primitives, m02-02-variables-scope]
minutes: 30
---

## Why it exists

Programs often need to make decisions. A login screen accepts or rejects a
password, a game gives a different message when the score is high, and a shop
applies a discount only when a condition is met. Without conditionals, code
would run the same way every time.

Java gives you two main tools for decisions: `if`/`else` statements and `switch`.
An `if` statement checks a boolean condition and runs code only when that
condition is `true`. A `switch` chooses one path from several possible values.
Together, they let your program react to data instead of always following one
straight line.

This topic uses boolean expressions from `m02-03-numbers` and variables from
`m02-02-variables-scope`. You do not need loops yet; those come next in
`m02-06-loops`.

## Syntax

```java title="if, else if, and else"
int score = 85;

if (score >= 90) {
    IO.println("A");
} else if (score >= 80) {
    IO.println("B");
} else {
    IO.println("Keep going");
}
```

The condition inside `if (...)` must be a `boolean` expression: something that
evaluates to `true` or `false`. Java checks conditions from top to bottom. As
soon as one condition is true, its block runs and the remaining branches are
skipped.

```java title="Ternary operator"
int age = 20;
String label = age >= 18 ? "adult" : "minor";
```

The conditional operator `? :` is a compact form for choosing between two
values. Use it when the expression is short and easy to read. If it becomes hard
to read, prefer an `if`/`else`.

```java title="Switch statement and switch expression"
int day = 3;

switch (day) {
    case 1 -> IO.println("Monday");
    case 2 -> IO.println("Tuesday");
    case 3 -> IO.println("Wednesday");
    default -> IO.println("Other day");
}

String type = switch (day) {
    case 1, 2, 3, 4, 5 -> "weekday";
    case 6, 7 -> "weekend";
    default -> "invalid";
};
```

The arrow form (`->`) is the modern switch style. It avoids accidental fall-through
between cases. **Switch expressions** (Java 14+, JEP 361) can produce a value,
as in the `type` example. Older switch statements with `:` and `break` still
work, but the arrow form is usually clearer for new code.

## Examples

### Choose with if and else

This example makes a decision based on a number.

```java title="Temperature.java"
void main() {
    int temperature = 30;

    if (temperature >= 30) {
        IO.println("Hot day");
    } else if (temperature >= 20) {
        IO.println("Nice day");
    } else {
        IO.println("Cool day");
    }

    if (temperature >= 30) {
        IO.println("Drink water");
    }
}
```

```text title="Output"
Hot day
Drink water
```

The first `if`/`else if`/`else` chain chooses one message. The second `if` is a
separate decision, so it runs independently. This matters: an `else if` belongs
to the same chain, but a new `if` starts a new check.

### Use a switch expression

Switch expressions are useful when one value selects among several known cases.

```java title="DayType.java"
void main() {
    int day = 6;
    String kind = switch (day) {
        case 1, 2, 3, 4, 5 -> "weekday";
        case 6, 7 -> "weekend";
        default -> "invalid day";
    };

    IO.println("day: " + day);
    IO.println("kind: " + kind);
}
```

```text title="Output"
day: 6
kind: weekend
```

The switch expression returns a value, which is assigned to `kind`. Each arrow
label selects the result for that case. The `default` case handles unexpected
values. For a switch expression, Java requires the cases to be complete enough
that a value is always produced.

### Combine conditions

Sometimes one decision depends on more than one boolean test.

```java title="Access.java"
void main() {
    int age = 20;
    boolean hasTicket = true;

    if (age >= 18 && hasTicket) {
        IO.println("Entry allowed");
    } else {
        IO.println("Entry denied");
    }

    String label = age >= 18 ? "adult" : "minor";
    IO.println("label: " + label);
}
```

```text title="Output"
Entry allowed
label: adult
```

The `&&` operator means both conditions must be true. The ternary operator then
chooses a label based on age. It is a good fit here because both possible values
are short and the condition is simple.

## Gotchas

**Use `==` for comparison, not `=`.** A single `=` assigns a value. A double
`==` compares primitive values. Writing `if (x = 5)` is not a valid boolean
condition in Java the way it might be in some other languages.

**Conditions must be boolean.** Java does not treat `0` as false or `1` as true.
You must write an explicit condition such as `if (count > 0)`.

**`else if` order matters.** Java checks conditions from top to bottom and stops
at the first true branch. Put more specific conditions before broader ones when
they overlap.

**Old switch fall-through can surprise you.** In a traditional `switch` with
`:` labels, execution continues into the next case unless you write `break`.
The arrow form (`->`) avoids this problem and is easier to read.

**Switch expressions need a result.** When a `switch` is used as an expression,
every possible path must produce a value. A `default` case is often the clearest
way to make that complete.

**Do not overuse the ternary operator.** `condition ? a : b` is handy for simple
choices. Nested ternary expressions quickly become difficult to read; use
`if`/`else` instead.

## Exercises

### 1. Check a passing score

Create `PassCheck.java`. Store an `int` score of `75`. If the score is 60 or
more, print `pass`; otherwise print `fail`.

```text title="Expected output"
pass
```

### 2. Label a number

Create `NumberSign.java`. Store an `int` value of `-3`. Print `negative`,
`zero`, or `positive` depending on the value.

```text title="Expected output"
negative
```

### 3. Convert a day number

Create `DayName.java`. Store `day = 3`. Use a switch expression or switch
statement to print the day name. Use `Monday` for 1 through `Sunday` for 7.

```text title="Expected output"
Wednesday
```

### 4. Choose a ticket price

Create `TicketPrice.java`. Store `age = 16`. If age is under 18, the price is
`5`; otherwise it is `10`. Print `price: 5` or `price: 10`.

```text title="Expected output"
price: 5
```

## Solutions

### 1. Check a passing score

```java title="PassCheck.java"
void main() {
    int score = 75;

    if (score >= 60) {
        IO.println("pass");
    } else {
        IO.println("fail");
    }
}
```

The condition compares `score` to 60. Because 75 is greater than or equal to 60,
the `if` branch runs.

### 2. Label a number

```java title="NumberSign.java"
void main() {
    int value = -3;

    if (value < 0) {
        IO.println("negative");
    } else if (value == 0) {
        IO.println("zero");
    } else {
        IO.println("positive");
    }
}
```

The checks are ordered so each case is clear. Only one branch runs because the
chain stops at the first true condition.

### 3. Convert a day number

```java title="DayName.java"
void main() {
    int day = 3;
    String name = switch (day) {
        case 1 -> "Monday";
        case 2 -> "Tuesday";
        case 3 -> "Wednesday";
        case 4 -> "Thursday";
        case 5 -> "Friday";
        case 6 -> "Saturday";
        case 7 -> "Sunday";
        default -> "Invalid day";
    };

    IO.println(name);
}
```

The switch expression maps each known number to a name. The arrow form keeps each
case separate without `break`.

### 4. Choose a ticket price

```java title="TicketPrice.java"
void main() {
    int age = 16;
    int price = age < 18 ? 5 : 10;

    IO.println("price: " + price);
}
```

The ternary operator is a compact choice between two values. It works well here
because the condition and both outcomes are simple.

## References

- [JLS §14.9 — The if Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
- [JLS §14.11 — The switch Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
- [JLS §15.25 — The Conditional Operator ? :](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
- [JLS §15.28 — Switch Expressions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.28)
- [JEP 361 — Switch Expressions](https://openjdk.org/jeps/361)

---
id: m04-12-enums
module: m04-oop
part: data-carriers
order: 12
title: Enums
since: java-5
java_version: 25
prerequisites: [m04-01-classes-constructors, m04-08-abstract-vs-interface]
minutes: 25
---

## Why it exists

Some values have a fixed set of possibilities: weekdays, order states, card
suits. Encoding them as `int` constants lets any number pass where only a few
are meaningful, and printed numbers tell the reader nothing. An **enum**
makes the set of possibilities part of the type.

An enum is a class with a closed list of instances. Each constant is one
object, created once. Because the compiler knows the list, it can check case
labels in a `switch` (covered in `m02-05-conditionals`). An enum may have
fields, methods and constructors (`m04-01-classes-constructors`) and may
implement interfaces (`m04-08-abstract-vs-interface`), but you cannot create
more instances with `new`.

## Syntax

```java title="Day.java"
enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}
```

Every enum supplies `values()` (all constants in declaration order),
`valueOf(String)` (lookup by exact name), `name()` and `ordinal()` (the
zero-based position, usually best avoided). Constants may carry data:

```java title="Status.java"
enum Status {
    NEW("waiting"), DONE("finished");   // semicolon ends the constant list

    private final String description;

    Status(String description) {        // implicitly private
        this.description = description;
    }

    public String description() { return description; }
}
```

The constructor runs once per constant. A `switch` uses simple constant names:

```java title="Kind.java"
String kind(Day day) {
    return switch (day) {
        case SATURDAY, SUNDAY -> "weekend";
        default -> "weekday";
    };
}
```

`EnumSet` and `EnumMap` are compact set and map types for enum constants;
their type arguments come in `m05-01-generics`.

## Examples

### Classify a value with switch

```java title="WeekendDemo.java"
enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY }

class WeekendDemo {
    static String kind(Day day) {
        return switch (day) {
            case SATURDAY, SUNDAY -> "weekend";
            default -> "weekday";
        };
    }

    public static void main(String[] args) {
        System.out.println(Day.MONDAY + ": " + kind(Day.MONDAY));
        System.out.println(Day.SUNDAY + ": " + kind(Day.SUNDAY));
    }
}
```

```bash title="Shell"
javac -d out WeekendDemo.java
java -cp out WeekendDemo
```

```text title="Expected output"
MONDAY: weekday
SUNDAY: weekend
```

A misspelled case label is a compile error; `toString()` returns the name.

### Give each constant its own data

```java title="StatusDemo.java"
enum Status {
    NEW("waiting"), DONE("finished");

    private final String description;
    Status(String description) { this.description = description; }
    public String description() { return description; }
}

class StatusDemo {
    public static void main(String[] args) {
        for (Status status : Status.values()) {
            System.out.println(status + ": " + status.description());
        }
    }
}
```

```text title="Expected output"
NEW: waiting
DONE: finished
```

`values()` returns an array; the loop (covered in `m02-06-loops`) visits
constants in declaration order.

## Gotchas

**`ordinal()` is not a stable identifier.** Adding or reordering a constant
changes it. Persist `name()` or your own string code and convert with
`valueOf`.

**`valueOf` is exact and can fail.** `Day.valueOf("monday")` throws
`IllegalArgumentException`; exception handling is in `m08-01-exceptions`.

**You cannot call an enum constructor.** It is implicitly private, and the
only instances are the declared constants.

**`==` is the normal comparison.** Each constant is a single object, so
`day == Day.MONDAY` works; comparing with a string literal does not compile.

## Exercises

### 1. Inspect constants

Write `enum Color { RED, GREEN, BLUE }`. Print `Color.RED`, its `name()`, and
`Color.values().length`.

```text title="Expected output"
RED
RED
3
```

### 2. Attach data to constants

Write `enum Coin { PENNY(1), NICKEL(5) }` with a private `int` field, a
constructor and `cents()`. Print `PENNY=1` and `NICKEL=5`.

```text title="Expected output"
PENNY=1
NICKEL=5
```

### 3. Switch on an enum

Write `enum Size { SMALL, LARGE }` and `String code(Size)` returning `"S"` or
`"L"` via `switch`. Print both codes.

```text title="Expected output"
S
L
```

## Solutions

### 1.

```java title="ColorDemo.java"
enum Color { RED, GREEN, BLUE }

class ColorDemo {
    public static void main(String[] args) {
        System.out.println(Color.RED);
        System.out.println(Color.RED.name());
        System.out.println(Color.values().length);
    }
}
```

`toString()` and `name()` agree for an ordinary enum.

### 2.

```java title="CoinDemo.java"
enum Coin {
    PENNY(1), NICKEL(5);

    private final int value;
    Coin(int value) { this.value = value; }
    int cents() { return value; }
}

class CoinDemo {
    public static void main(String[] args) {
        System.out.println("PENNY=" + Coin.PENNY.cents());
        System.out.println("NICKEL=" + Coin.NICKEL.cents());
    }
}
```

The constructor runs once per constant with the arguments after its name.

### 3.

```java title="SizeDemo.java"
enum Size { SMALL, LARGE }

class SizeDemo {
    static String code(Size size) {
        return switch (size) {
            case SMALL -> "S";
            case LARGE -> "L";
        };
    }

    public static void main(String[] args) {
        System.out.println(code(Size.SMALL));
        System.out.println(code(Size.LARGE));
    }
}
```

Every constant is covered, so no `default` branch is needed.

## References

- [JLS §8.9 — Enum Classes](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [`java.lang.Enum`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Enum.html)
- [`java.util.EnumSet`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/EnumSet.html)
- [`java.util.EnumMap`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/EnumMap.html)
- [JLS §8.9.2 — Enum Class Body and Member Declarations](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)

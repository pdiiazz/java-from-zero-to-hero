---
id: m13-01-solid
module: m13-design-testing
order: 1
title: SOLID and design quality
since: java-25
java_version: 25
prerequisites: [m04-08-abstract-vs-interface, m06-01-collection-contracts]
minutes: 30
---

## Why it exists

A program that works today can become painful to change tomorrow. Design quality is about the cost of change: how many files must you touch when one rule changes, and how easily can you substitute one implementation for another? SOLID is a set of five guidelines for keeping that cost low.

The letters stand for:

| Letter | Guideline | In plain language |
| ------ | --------- | ----------------- |
| S | Single Responsibility Principle | A class has one reason to change. |
| O | Open/Closed Principle | Extend behaviour without editing working code. |
| L | Liskov Substitution Principle | A subtype must honour the promises of its supertype. |
| I | Interface Segregation Principle | Small interfaces beat one bloated interface. |
| D | Dependency Inversion Principle | Policies depend on abstractions, not concrete tools. |

None of these are Java syntax rules. They are ways to use the classes and interfaces from `m04-08-abstract-vs-interface` so that later changes stay local. This topic also sets up `m13-02-design-patterns`: patterns are named structures that often apply these principles.

## Syntax

There is no special SOLID keyword. The shape looks like this:

```java title="Design shape"
interface Rule {                 // small abstraction, owned by the policy
    int apply(int value);
}

final class Service {
    private final Rule rule;     // injected dependency

    Service(Rule rule) { this.rule = rule; }

    int run(int value) { return rule.apply(value); }
}
```

The high-level `Service` knows only the `Rule` contract. A concrete rule is supplied from outside, so adding a rule does not require editing `Service`.

Cohesion and coupling are the two words behind the acronym. **Cohesion** means "how closely related the members of one class are". **Coupling** means "how much one class knows about another". Good design raises cohesion and lowers coupling.

## Examples

### 1. Single responsibility: compute and present separately

```java title="Responsibilities.java"
class Responsibilities {
    static final class Invoice {
        final String id;
        final int cents;
        Invoice(String id, int cents) { this.id = id; this.cents = cents; }
    }

    static final class Totals {
        int withTax(Invoice invoice, int percent) {
            return invoice.cents + invoice.cents * percent / 100;
        }
    }

    static final class Printer {
        void print(Invoice invoice, int total) {
            IO.println(invoice.id + " cents=" + total);
        }
    }

    void main() {
        Invoice invoice = new Invoice("A-1", 1000);
        int total = new Totals().withTax(invoice, 20);
        new Printer().print(invoice, total);
    }
}
```

```bash title="Shell"
java Responsibilities.java
```

```text title="Expected output"
A-1 cents=1200
```

`Totals` changes when tax rules change. `Printer` changes when output format changes. Keeping them apart means a formatting tweak cannot alter an amount.

### 2. Open/Closed: add a rule, not an `if`

```java title="Extend.java"
interface Discount {
    int apply(int cents);
}

final class Guest implements Discount {
    public int apply(int cents) { return cents; }
}

final class Member implements Discount {
    public int apply(int cents) { return cents * 90 / 100; }
}

final class Checkout {
    private final Discount discount;

    Checkout(Discount discount) { this.discount = discount; }

    int total(int cents) { return discount.apply(cents); }
}

void main() {
    IO.println("guest=" + new Checkout(new Guest()).total(1000));
    IO.println("member=" + new Checkout(new Member()).total(1000));
}
```

```bash title="Shell"
java Extend.java
```

```text title="Expected output"
guest=1000
member=900
```

A new `BulkDiscount` class can be added without touching `Checkout`. The class is closed for modification but open for extension.

### 3. Dependency inversion: the policy owns the interface

```java title="Injected.java"
interface Notifier {                 // defined for AlertService, not for a tool
    void send(String message);
}

final class ConsoleNotifier implements Notifier {
    public void send(String message) { IO.println("console: " + message); }
}

final class AlertService {
    private final Notifier notifier;

    AlertService(Notifier notifier) { this.notifier = notifier; }

    void diskFull() { notifier.send("disk full"); }
}

void main() {
    new AlertService(new ConsoleNotifier()).diskFull();
}
```

```bash title="Shell"
java Injected.java
```

```text title="Expected output"
console: disk full
```

`AlertService` does not import or construct a console writer. The concrete notifier is chosen at the edge of the program, so another implementation can replace it without changing the alert logic.

## Gotchas

**Single responsibility does not mean one method per class.** It means one reason to change. A class with three small methods serving one purpose is more cohesive than three classes that each need the same change.

**An abstraction added too early is still a cost.** Interfaces help when a variation is real or likely. Adding one for every field "just in case" creates indirection without reducing change.

**A bad subtype breaks substitution.** A classic example is `Square extends Rectangle`: callers that set width and height expect independent sides, but a square keeps them equal. A method that prints `width * height` then produces a different answer for the subtype. Prefer composition, or model both as types that only expose `area()`.

**A wide interface forces meaningless methods.** If one interface contains `print`, `save` and `email`, a class that only prints must still implement the other two. Split it into small roles and let a class implement the ones it needs.

**Dependency inversion is not "use any interface".** The important detail is who owns the abstraction. If the high-level policy defines the interface, the low-level tool adapts to it. If the tool defines it, the policy still depends on the tool's vocabulary.

**Design quality is judged by change, not by diagram size.** A small direct solution can be better than a layered one. When a change requires editing five classes, look for the missing seam before adding another pattern.

## Exercises

### 1. Split report generation

Write `Report.java` with a `Scores` value holding `int[] values`, a `Average`
class that computes the mean, and a `ReportPrinter` that prints `avg=` followed
by the mean. Use `new int[] {10, 20, 15}`.

```text title="Expected output"
avg=15
```

### 2. Add a discount without editing `Checkout`

Starting from the `Checkout` example, add a `Bulk` class that applies a 15 per cent discount. Do not change `Checkout`, `Guest` or `Member`. Print `bulk=` followed by the total of 1000 cents.

```text title="Expected output"
bulk=850
```

### 3. Substitute two shapes safely

Write `Shapes.java` with an interface `Shape { int area(); }`, a `Rectangle(w,h)` and a `Square(side)`, each implementing `area()`. Print `rectangle=` and `square=` results for a 4-by-3 rectangle and a side-3 square.

```text title="Expected output"
rectangle=12
square=9
```

## Solutions

### 1.

```java title="Report.java"
class Report {
    static final class Scores {
        final int[] values;
        Scores(int[] values) { this.values = values; }
    }

    static final class Average {
        int of(Scores scores) {
            int sum = 0;
            for (int value : scores.values) { sum += value; }  // loop: m02-06-loops
            return sum / scores.values.length;
        }
    }

    static final class ReportPrinter {
        void print(int mean) { IO.println("avg=" + mean); }
    }

    void main() {
        Scores scores = new Scores(new int[] {10, 20, 15});
        new ReportPrinter().print(new Average().of(scores));
    }
}
```

The array and loop are covered in `m02-07-arrays` and `m02-06-loops`. Computing and printing have separate reasons to change.

### 2.

```java title="Bulk.java"
final class Bulk implements Discount {
    public int apply(int cents) { return cents * 85 / 100; }
}
```

Because `Checkout` accepts any `Discount`, the new class is the only change. No conditional needs to be edited.

### 3.

```java title="Shapes.java"
interface Shape { int area(); }

final class Rectangle implements Shape {
    private final int width, height;
    Rectangle(int width, int height) { this.width = width; this.height = height; }
    public int area() { return width * height; }
}

final class Square implements Shape {
    private final int side;
    Square(int side) { this.side = side; }
    public int area() { return side * side; }
}

void main() {
    IO.println("rectangle=" + new Rectangle(4, 3).area());
    IO.println("square=" + new Square(3).area());
}
```

Neither type offers setters, so a caller cannot set state that the other type would interpret differently. Both are safe substitutes for `Shape`.

## References

- [Java SE 25 API specification](https://docs.oracle.com/en/java/javase/25/docs/api/)
- [Java Language Specification, Java SE 25 Edition](https://docs.oracle.com/javase/specs/jls/se25/html/index.html)
- [`java.util.function.Function`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/Function.html)
- [JLS §9 — Interfaces](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html)

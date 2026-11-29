---
id: m04-02-encapsulation-access
module: m04-oop
part: modeling
order: 2
title: Encapsulation and access
since: java-1.0
java_version: 25
prerequisites: [m04-01-classes-constructors]
minutes: 25
---

## Why it exists

If `balance` is public, any line of code can assign `-1000`. **Encapsulation**
keeps fields private and forces changes through methods, so the class can check
every change. A rule the class promises to maintain, such as "a balance is never
negative", is called an **invariant**.

Access modifiers are compile-time gates:

| Modifier | Same class | Same package | Subclass elsewhere | All code |
| --- | --- | --- | --- | --- |
| `private` | yes | no | no | no |
| *(none)* | yes | yes | no | no |
| `protected` | yes | yes | yes | no |
| `public` | yes | yes | yes | yes |

A **package** is a named namespace for classes (`package` at the top of a file);
files with no `package` line share the unnamed package. A subclass is a class
that `extend`s another (covered in `m04-05-inheritance-super`). Getters and
setters are ordinary methods; `m04-11-records` later generates accessors for you.

## Syntax

```java title="Account.java"
public class Account {
    private int balance;

    public Account(int opening) {
        if (opening < 0) throw new IllegalArgumentException("negative opening");
        this.balance = opening;
    }

    public int balance() { return balance; }

    public void deposit(int amount) {
        if (amount <= 0) throw new IllegalArgumentException("non-positive");
        balance += amount;
    }
}
```

`throw new IllegalArgumentException(...)` raises an exception, covered in
`m08-01-exceptions`. There is no `setBalance(int)`: that would reopen the door
the checks close. `private` means only this class; no modifier means package
access; `protected` adds subclasses; `public` is everyone.

## Examples

### Validation in one place

Callers see only methods, so every change goes through the checks. The
`try`/`catch` block is covered in `m08-01-exceptions`.

```java title="AccountMain.java"
public class AccountMain {
    public static void main(String[] args) {
        Account a = new Account(100);
        a.deposit(50);
        System.out.println("balance: " + a.balance());
        try {
            a.deposit(-5);
        } catch (IllegalArgumentException e) {
            System.out.println("rejected: " + e.getMessage());
        }
        System.out.println("still: " + a.balance());
    }
}
```

```text title="Output"
balance: 150
rejected: non-positive
still: 150
```

The failed deposit never reaches the assignment.

### Package-private helpers

A class with no modifier is usable inside its package but not outside it. Only a
`public` class must match its filename (covered in `m00-01-run-java`).

```java title="Formatter.java"
class Formatter {
    String money(int cents) { return "$" + (cents / 100) + "." + (cents % 100); }
}
```

```java title="PackageMain.java"
public class PackageMain {
    public static void main(String[] args) {
        System.out.println("cost: " + new Formatter().money(125));
    }
}
```

```text title="Output"
cost: $1.25
```

### `protected` for subclasses

A protected method is hidden from unrelated code but can be overridden by a
subclass. `extends` and `@Override` come from `m04-05-inheritance-super` and
`m04-06-method-dispatch`.

```java title="TicketMain.java"
class Ticket {
    protected int price() { return 10; }
    public String describe() { return "ticket: " + price(); }
}

class StudentTicket extends Ticket {
    @Override
    protected int price() { return 5; }
}

public class TicketMain {
    public static void main(String[] args) {
        System.out.println(new Ticket().describe());
        System.out.println(new StudentTicket().describe());
    }
}
```

```text title="Output"
ticket: 10
ticket: 5
```

## Gotchas

**No modifier means package access, not private.** Any class in the same package
can read `int count;`.

**A getter can leak a mutable object.** Returning an array (covered in
`m02-07-arrays`) or collection (covered in `m06-01-collection-contracts`) lets
callers change the contents; return a copy.

**`protected` is wider than it sounds.** It also grants package access.

**`private` is not security.** Reflection (covered in `m05-05-reflection`) can
inspect private members; use modifiers to design an API.

**Validation comes before storage.** Assigning first and checking afterwards
leaves an invalid object if the check throws.

## Exercises

### 1. Protect a wallet

Write a `Wallet` with private `int cents`. The constructor rejects negative
amounts with `IllegalArgumentException("negative")`; `add(int)` rejects
non-positive amounts with `IllegalArgumentException("non-positive")`;
`cents()` returns the balance. Print the balance after `new Wallet(100)` and
`add(400)`.

```text title="Expected output"
wallet: 500
```

### 2. Clamp a reading

Write `Reading` with private `int value` and `void set(int)` storing `0` for
negative input, `100` for input above `100`, and the input otherwise. Add
`get()`. Set `150`, print; then set `42`, print.

```text title="Expected output"
clamped: 100
kept: 42
```

### 3. Use a package-private helper

Write package-private `class Total` with `int sum(int, int)`. In a separate
public `TotalMain`, print `sum(12, 18)`. Only `TotalMain` may be `public`.

```text title="Expected output"
total: 30
```

## Solutions

### 1.

```java title="WalletMain.java"
class Wallet {
    private int cents;
    Wallet(int cents) {
        if (cents < 0) throw new IllegalArgumentException("negative");
        this.cents = cents;
    }
    void add(int amount) {
        if (amount <= 0) throw new IllegalArgumentException("non-positive");
        cents += amount;
    }
    int cents() { return cents; }
}

public class WalletMain {
    public static void main(String[] args) {
        Wallet w = new Wallet(100);
        w.add(400);
        System.out.println("wallet: " + w.cents());
    }
}
```

Both entry points check before touching the field.

### 2.

```java title="ReadingMain.java"
class Reading {
    private int value;
    void set(int value) {
        if (value < 0) this.value = 0;
        else if (value > 100) this.value = 100;
        else this.value = value;
    }
    int get() { return value; }
}

public class ReadingMain {
    public static void main(String[] args) {
        Reading r = new Reading();
        r.set(150);
        System.out.println("clamped: " + r.get());
        r.set(42);
        System.out.println("kept: " + r.get());
    }
}
```

One `set` method owns the rule, so every caller gets the same behavior.

### 3.

```java title="TotalMain.java"
class Total {
    int sum(int a, int b) { return a + b; }
}

public class TotalMain {
    public static void main(String[] args) {
        System.out.println("total: " + new Total().sum(12, 18));
    }
}
```

`Total` is package-private; `TotalMain` is public and matches its filename.

## References

- [JLS §6.6 — Access Control](https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html)
- [JLS §8.2 — Class Members](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [`java.util.Objects`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html)
- [`java.lang.Object`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html)
- [`java.lang.IllegalArgumentException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/IllegalArgumentException.html)

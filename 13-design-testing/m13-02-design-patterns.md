---
id: m13-02-design-patterns
module: m13-design-testing
order: 2
title: Design patterns in core Java
since: java-25
java_version: 25
prerequisites: [m13-01-solid]
minutes: 35
---

## Why it exists

A design pattern is a named solution to a recurring design problem. It is not a library class and not a recipe to apply everywhere. The value is vocabulary: saying "use a strategy here" communicates an interface, an injection point and a reason for the shape. `m13-01-solid` gave the principles; this topic shows the small patterns that core Java uses without any framework.

Patterns are most useful at **seams**: places where a policy may vary, where a constructor has many options, or where two existing types must work together. If a direct class is simpler and the variation is not real, the direct class wins.

## Syntax

| Pattern | Problem it solves | Core-Java shape |
| ------- | ----------------- | --------------- |
| Strategy | Several interchangeable algorithms | interface + implementations, injected as in `m13-01-solid` |
| Factory method / simple factory | Construction choice should not scatter through the program | a method that returns an interface type |
| Builder | Many optional fields and an invariant to check at the end | nested `Builder` with `build()` validation |
| Decorator | Add behaviour without subclassing for every combination | wrapper implements the same interface and holds a delegate |
| Adapter | Two interfaces that almost match | wrapper translates calls from one to the other |
| Template method | Fixed algorithm with variable steps | base class calls overridable hooks |
| Singleton | Exactly one shared instance, created safely | initialization-on-demand holder or `enum` |
| DAO | Separate data access from business rules | interface over `java.sql`; see `m10-01-jdbc` |

A decorator and an adapter both wrap an object, but their intent differs: a decorator keeps the same type and adds behaviour; an adapter presents a different type. A template method uses inheritance; a strategy uses composition, so a strategy can be changed at run time.

## Examples

### 1. Strategy: swap the algorithm

```java title="Shipping.java"
interface Shipping { int cost(int grams); }

final class Standard implements Shipping {
    public int cost(int grams) { return grams / 10; }
}

final class Express implements Shipping {
    public int cost(int grams) { return grams / 5 + 200; }
}

final class Cart {
    private final Shipping shipping;

    Cart(Shipping shipping) { this.shipping = shipping; }

    int total(int grams) { return shipping.cost(grams); }
}

void main() {
    IO.println("standard=" + new Cart(new Standard()).total(1000));
    IO.println("express=" + new Cart(new Express()).total(1000));
}
```

```bash title="Shell"
java Shipping.java
```

```text title="Expected output"
standard=100
express=400
```

`Cart` knows the `Shipping` contract, not the concrete classes. Adding another shipping option is one new class.

### 2. Builder: stepwise construction with validation

```java title="Request.java"
class RequestDemo {
    static final class Request {
        final String url;
        final int timeoutMs;

        private Request(Builder b) {
            this.url = b.url;
            this.timeoutMs = b.timeoutMs;
        }

        static Builder builder() { return new Builder(); }

        static final class Builder {
            private String url;
            private int timeoutMs = 1000;

            Builder url(String value) { this.url = value; return this; }
            Builder timeoutMs(int value) { this.timeoutMs = value; return this; }

            Request build() {
                if (url == null || url.isBlank()) {
                    throw new IllegalArgumentException("url required");
                }
                return new Request(this);
            }
        }
    }

    void main() {
        Request r = Request.builder().url("https://example.com").timeoutMs(2000).build();
        IO.println("GET " + r.url + " timeout=" + r.timeoutMs);
    }
}
```

```bash title="Shell"
java Request.java
```

```text title="Expected output"
GET https://example.com timeout=2000
```

The object is immutable once built. The invariant is checked in one place, `build()`, instead of being trusted to every caller.

### 3. Singleton done safely

```java title="Config.java"
class ConfigDemo {
    static final class Config {
        private Config() {}

        private static final class Holder {
            static final Config INSTANCE = new Config();
        }

        static Config getInstance() { return Holder.INSTANCE; }

        String region() { return "eu-west-1"; }
    }

    void main() {
        Config a = Config.getInstance();
        Config b = Config.getInstance();
        IO.println("region=" + a.region());
        IO.println("same=" + (a == b));
    }
}
```

```bash title="Shell"
java Config.java
```

```text title="Expected output"
region=eu-west-1
same=true
```

The nested `Holder` class is not loaded until `getInstance()` first uses it. The JVM initializes a class once, under a lock, and publishes its `static final` field safely; both threads therefore see the same fully constructed object. There is no null check and no synchronization on the hot path. An `enum Config { INSTANCE; ... }` is the other good idiom: the JVM creates each
enum constant once. A lazy `if (instance == null) instance = new Config();`
is **not** thread-safe and is not acceptable here.

## Gotchas

**A lazy null-check singleton is broken.** Two threads can both see `null` and create two objects; without safe publication, a third thread can see a partially constructed one. Use the holder idiom or an `enum`. `volatile` plus double-checked locking is easy to get wrong; the holder is simpler.

**A factory is not automatically better than `new`.** If construction is one call with obvious arguments, call the constructor. A factory earns its place when it chooses among implementations, enforces a cache or hides a complex setup.

**A builder needs a real invariant.** Five optional fields with no validation do not need a builder; they need a constructor or a record (see `m04-11-records`). The builder here pays for itself because `url` is required.

**Decorator combinations beat subclass explosions.** With two optional behaviours you would need four subclasses; two decorators compose freely. Keep the delegate behind the same interface so callers cannot tell the difference.

**An adapter can hide a design problem.** It is right at a boundary to an old API or a library you do not own. If you own both interfaces, fix the interface instead of stacking adapters.

**Template method and strategy are different tools.** A template method fixes the algorithm in a base class and lets subclasses fill steps; a strategy moves the whole algorithm behind an interface. Prefer composition when the algorithm must change while the program runs.

## Exercises

### 1. Add a shipping strategy

Using the `Cart` example, add `Night` with `cost(grams) = grams / 20 + 50` and print `night=` followed by the total for 1000 grams.

```text title="Expected output"
night=100
```

### 2. Validate in a builder

Write `BadRequest.java` that calls `Request.builder().url("  ").build()` inside `try`/`catch` (exception handling is covered in `m08-01-exceptions`) and prints the exception class and message separated by `: `.

```text title="Expected output"
IllegalArgumentException: url required
```

### 3. Decorate a message

Write `Decorated.java` with `interface Message { String text(); }`, a `Plain("hello ada")` implementation and a `Shout` decorator that returns the delegate's text in upper case with `Locale.ROOT`. Print the decorated text.

```text title="Expected output"
HELLO ADA
```

## Solutions

### 1.

```java title="Night.java"
final class Night implements Shipping {
    public int cost(int grams) { return grams / 20 + 50; }
}
```

`1000 / 20 + 50` is 100. `Cart` is unchanged because it depends only on `Shipping`.

### 2.

```java title="BadRequest.java"
void main() {
    try {
        Request.builder().url("  ").build();
    } catch (IllegalArgumentException e) {
        IO.println(e.getClass().getSimpleName() + ": " + e.getMessage());
    }
}
```

The blank string fails `isBlank()` inside `build()`, so no invalid `Request` is created.

### 3.

```java title="Decorated.java"
import java.util.Locale;

interface Message { String text(); }

final class Plain implements Message {
    private final String value;
    Plain(String value) { this.value = value; }
    public String text() { return value; }
}

final class Shout implements Message {
    private final Message delegate;
    Shout(Message delegate) { this.delegate = delegate; }
    public String text() { return delegate.text().toUpperCase(Locale.ROOT); }
}

void main() {
    IO.println(new Shout(new Plain("hello ada")).text());
}
```

`Shout` implements `Message`, so callers can use it anywhere a `Message` is expected while the decoration stays invisible.

### 4.

```java title="Adapted.java"
interface Sink { void write(String text); }

final class Legacy {
    void log(String text) { IO.println("legacy: " + text); }
}

final class LegacyAdapter implements Sink {
    private final Legacy legacy = new Legacy();
    public void write(String text) { legacy.log(text); }
}

void main() {
    Sink sink = new LegacyAdapter();
    sink.write("ready");
}
```

The adapter translates the new method name into the old one. The rest of the program only knows `Sink`.

## References

- [Java SE 25 API specification](https://docs.oracle.com/en/java/javase/25/docs/api/)
- [`java.util.function.Function`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/Function.html)
- [`java.lang.reflect.Proxy`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/Proxy.html)
- [JLS §9 — Interfaces](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html)
- [JLS §12.4 — Initialization of Classes and Interfaces](https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html)

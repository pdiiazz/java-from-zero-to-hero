---
id: m06-05-optional
module: m06-collections
order: 5
title: Optional
since: java-8
java_version: 25
prerequisites: [m06-01-collection-contracts, m07-01-lambdas]
minutes: 25
---

## Why it exists

A method that returns `null` for "no answer" leaves a trap: callers can forget
to check, and the failure appears later as a `NullPointerException` far from
the real cause. `Optional<T>` makes the possibility of absence part of the
return type. A caller must actively choose what to do when there is no value.

Think of an `Optional` as a box that holds either one value or no value. It is
not a collection, although it has `map` and `filter`-style methods. Its main
use is as a **return type** for a lookup that may find nothing.

Lambdas appear in several examples below. A lambda is a small function value
you can pass to a method, such as `name -> IO.println(name)`; the full syntax is
covered in `m07-01-lambdas`.

## Syntax

```java title="OptionalApi.java"
import java.util.Optional;

Optional<String> present = Optional.of("Ada");      // value must not be null
Optional<String> maybe = Optional.ofNullable(null); // null becomes empty
Optional<String> empty = Optional.empty();          // explicitly no value

present.isPresent();          // true
empty.isEmpty();              // true, Java 11+
present.orElse("guest");      // "Ada"
empty.orElse("guest");        // "guest"
empty.orElseGet(() -> "new"); // compute a default only when needed
present.orElseThrow();        // "Ada"; throws if empty (Java 10+)

present.ifPresent(name -> IO.println(name)); // act only when present
present.map(String::toUpperCase);            // Optional[ADA]
present.filter(s -> s.length() > 2);         // Optional[Ada]
```

The `() -> "new"` and `name -> ...` parts above are lambdas. `String::toUpperCase`
is a method reference — another way to pass a function value (both are covered
in `m07-01-lambdas`).

### Creating and unwrapping, in one table

```text title="Choosing a method"
of(value)          value is known and not null; null throws immediately
ofNullable(value)  value might be null; null produces an empty Optional
empty()            no value at all
orElse(fallback)   return the value or this fixed fallback
orElseGet(supplier) compute the fallback only when empty
orElseThrow()      return the value or throw NoSuchElementException
ifPresent(action)  run an action only when a value exists
```

`map` transforms the value if present; `flatMap` does the same when the
translator already returns an `Optional`, avoiding a box inside a box.

## Examples

### A lookup says plainly that the answer may be missing

```java title="Lookup.java"
import java.util.Map;
import java.util.Optional;

void main() {
    Map<String, String> users = Map.of("a", "Ada", "b", "Grace");
    Optional<String> found = Optional.ofNullable(users.get("c"));

    IO.println("present? " + found.isPresent());
    IO.println("name: " + found.orElse("guest"));
}
```

```text title="Expected output"
present? false
name: guest
```

`Map.get` returns `null` for an absent key, so `ofNullable` is the right way to
wrap it. `orElse` gives the caller a single clear answer.

### Transform only when a value exists

```java title="Transform.java"
import java.util.Optional;

void main() {
    Optional<String> name = Optional.of("  ada  ");
    name.map(String::trim)
        .map(String::toUpperCase)
        .ifPresent(value -> IO.println("hello " + value));

    Optional<String> missing = Optional.empty();
    IO.println("missing is empty? " + missing.isEmpty());
}
```

```text title="Expected output"
hello ADA
missing is empty? true
```

Each `map` runs only when a value is present and wraps the result again. This
lets you chain changes without a single `if (value != null)` check.

### `flatMap` avoids nested boxes

```java title="FlatMap.java"
import java.util.Optional;

Optional<String> upperIfNonEmpty(String text) {
    return text.isEmpty() ? Optional.empty()
                          : Optional.of(text.toUpperCase());
}

void main() {
    Optional<Optional<String>> nested = Optional.of("x").map(v -> upperIfNonEmpty(v));
    Optional<String> flat = Optional.of("x").flatMap(v -> upperIfNonEmpty(v));

    IO.println("nested: " + nested);
    IO.println("flat: " + flat);
    IO.println("empty input: " + upperIfNonEmpty(""));
}
```

```text title="Expected output"
nested: Optional[Optional[X]]
flat: Optional[X]
empty input: Optional.empty
```

`map` wraps the translator's `Optional` in another `Optional`. `flatMap`
expects that shape and returns the inner box directly.

## Gotchas

**`Optional` is mainly for return values.** Do not add an `Optional` field just
to avoid `null`; it adds another object to allocate and still has to be read
carefully. For parameters, a plain nullable value or an overload is simpler.
Use it where absence is part of a method's contract.

**`Optional.of(null)` throws immediately.** It is a promise that the value
exists; breaking it throws `NullPointerException` at the call. Use
`ofNullable` when the value may be absent.

**`get()` is rarely the right answer.** It throws `NoSuchElementException`
when the box is empty (an unchecked exception, covered in
`m08-01-exceptions`). `orElse`, `orElseGet` and `orElseThrow` make the empty
case explicit at the call site.

**`orElse` always evaluates its argument.** `orElse(buildReport())` calls
`buildReport()` even when a value is present. Use `orElseGet(() -> buildReport())`
when the fallback is expensive or has side effects.

**`map` can create a nested `Optional`.** If the function you pass already
returns `Optional<T>`, use `flatMap`. Printing `Optional[Optional[X]]` is the
giveaway that the wrong method was chosen.

**Do not rely on identity.** `Optional` is a value-based class: it has no
meaningful object identity, is not `Serializable`, and should not be used as a
map key. Compare its contained values with `equals`, not with `==`.

## Exercises

### 1. Wrap a lookup

Write `Maybe.java`: put `"x" -> 10` in a `Map<String, Integer>`, wrap
`users.get("y")` with `Optional.ofNullable`, and print `found.isPresent()` and
`found.orElse(0)`.

```text title="Expected output"
present: false
value: 0
```

### 2. Filter the box

Write `LongEnough.java`: create `Optional.of("cat")`, keep it only when the text
is longer than three characters using `filter`, and print the resulting
`Optional`.

```text title="Expected output"
Optional.empty
```

### 3. Choose a default lazily

Write `Default.java`: create `Optional<String> empty = Optional.empty()`, then
print `empty.orElseGet(() -> "fallback")`. Create `Optional.of("set")` for a
second line with the same fallback expression to show it is ignored when a
value exists.

```text title="Expected output"
empty: fallback
present: set
```

### 4. Flatten a parser

Write `Parse.java`: define `Optional<Integer> positive(String text)` that
returns `Optional.of(Integer.parseInt(text))` when the number is greater than
zero and `Optional.empty()` otherwise. Apply it to `Optional.of("7")` with
`flatMap` and print the result.

```text title="Expected output"
Optional[7]
```

## Solutions

### 1.

```java title="Maybe.java"
import java.util.Map;
import java.util.Optional;

void main() {
    Map<String, Integer> users = Map.of("x", 10);
    Optional<Integer> found = Optional.ofNullable(users.get("y"));
    IO.println("present: " + found.isPresent());
    IO.println("value: " + found.orElse(0));
}
```

`Map.get` supplies `null` for a missing key; `ofNullable` turns that into an
empty box that `orElse` can handle.

### 2.

```java title="LongEnough.java"
import java.util.Optional;

void main() {
    Optional<String> word = Optional.of("cat")
        .filter(text -> text.length() > 3);
    IO.println(word);
}
```

`filter` returns `Optional.empty()` when the test is false.

### 3.

```java title="Default.java"
import java.util.Optional;

void main() {
    Optional<String> empty = Optional.empty();
    Optional<String> present = Optional.of("set");
    IO.println("empty: " + empty.orElseGet(() -> "fallback"));
    IO.println("present: " + present.orElseGet(() -> "fallback"));
}
```

`orElseGet` runs its lambda only for the empty case.

### 4.

```java title="Parse.java"
import java.util.Optional;

Optional<Integer> positive(String text) {
    int number = Integer.parseInt(text);
    return number > 0 ? Optional.of(number) : Optional.empty();
}

void main() {
    Optional<Integer> value = Optional.of("7").flatMap(v -> positive(v));
    IO.println(value);
}
```

The mapper already returns an `Optional`, so `flatMap` avoids a nested box.

## References

- [`java.util.Optional`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html)
- [`java.util` package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/package-summary.html)
- [`java.util.NoSuchElementException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/NoSuchElementException.html)
- [`java.util.function.Supplier`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/Supplier.html)
- [`java.util.Map.get`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html#get(java.lang.Object))

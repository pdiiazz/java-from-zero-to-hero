---
id: m11-06-scoped-values
module: m11-concurrency
order: 6
title: Scoped values
since: java-25
java_version: 25
prerequisites: [m11-05-virtual-threads]
minutes: 20
---

## Why it exists

A deep call chain often needs context that none of the middle methods want as
a parameter: a user id, a request id, a locale. A `ThreadLocal` can hold it,
but its value is mutable, it stays attached to the thread after the method
returns unless you remove it, and copying a thread-local map into every child
thread is expensive — a real problem when virtual threads (`m11-05-virtual-threads`)
number in the millions.

A **scoped value** (final in Java 25, JEP 506) is the same idea with a tighter
contract. It is bound to a value only for the duration of one call, read by any
method in that call's dynamic scope, and automatically unbound afterwards. The
value should be immutable, which makes sharing safe without synchronization.

## Syntax

```java title="Declare, bind, read"
import java.lang.ScopedValue;

private static final ScopedValue<String> USER = ScopedValue.newInstance();

ScopedValue.where(USER, "ada").run(() -> {
    System.out.println(USER.get());          // ada, only inside this call
});

String greeting = ScopedValue.where(USER, "ada")
        .call(() -> "Hello, " + USER.get()); // result-returning form
```

`newInstance()` creates a key that starts unbound everywhere. `where(key,
value)` returns a *carrier*; `run(Runnable)` executes a void operation and
`call()` executes a value-returning one. Several bindings are chained with
`.where(otherKey, otherValue)`. The key is often kept in a `private static
final` field: code with access to the key is the only code that can read the
value.

```java title="Check and fallback"
USER.isBound();              // true only in the current thread's scope
USER.get();                  // NoSuchElementException if unbound
USER.orElse("anonymous");    // fallback instead of an exception
USER.orElseThrow(() -> new IllegalStateException("no user"));
```

A binding is **per thread** and follows the dynamic call stack: nested code
sees it, code called later does not. Rebinding in a nested `where` restores the
previous value when the nested call ends — even when it ends by throwing.

Bindings are inherited by child threads only in the structured model used by
`StructuredTaskScope`, which is still a preview feature; see
`appendix-preview-features`. An ordinary new `Thread` does not see the parent's
binding, so pass the value explicitly or bind it again inside that thread.

## Examples

### Pass a request id without adding parameters

Neither `handle` nor `log` declares the request id, yet both can read it while
the `run` call is active.

```java title="RequestContext.java"
import java.lang.ScopedValue;

public class RequestContext {
    private static final ScopedValue<String> REQUEST = ScopedValue.newInstance();

    public static void main(String[] args) {
        ScopedValue.where(REQUEST, "req-7").run(() -> handle());
    }

    static void handle() {
        log("start");
        log("done");
    }

    static void log(String message) {
        System.out.println(REQUEST.get() + " " + message);
    }
}
```

```bash title="Shell"
java RequestContext.java
```

```text title="Expected output"
req-7 start
req-7 done
```

### Return a value with `call()`

Use `call()` when the scoped work produces a result. The binding exists during
the lambda and disappears when it returns.

```java title="Greeting.java"
import java.lang.ScopedValue;

public class Greeting {
    private static final ScopedValue<String> USER = ScopedValue.newInstance();

    public static void main(String[] args) {
        String message = ScopedValue.where(USER, "ada")
                .call(() -> "Hello, " + USER.get() + "!");
        System.out.println(message);
    }
}
```

```bash title="Shell"
java Greeting.java
```

```text title="Expected output"
Hello, ada!
```

### Rebind and restore

An inner scope can bind the same key to a different value. When it ends, the
outer value is back; outside both scopes the key is unbound again.

```java title="Rebind.java"
import java.lang.ScopedValue;

public class Rebind {
    private static final ScopedValue<String> MODE = ScopedValue.newInstance();

    public static void main(String[] args) {
        System.out.println("before=" + MODE.orElse("none"));
        ScopedValue.where(MODE, "outer").run(() -> {
            System.out.println("outer=" + MODE.get());
            ScopedValue.where(MODE, "inner").run(() ->
                    System.out.println("inner=" + MODE.get()));
            System.out.println("back=" + MODE.get());
        });
        System.out.println("after=" + MODE.isBound());
    }
}
```

```bash title="Shell"
java Rebind.java
```

```text title="Expected output"
before=none
outer=outer
inner=inner
back=outer
after=false
```

## Gotchas

**`get()` fails when unbound.** It throws `NoSuchElementException`. Use
`isBound()` or `orElse(defaultValue)` when the context is optional.

**The scope is dynamic, not global.** A binding belongs to the current thread
and ends when the `run` or `call` finishes, normally or by exception. No
`remove()` call is needed, unlike `ThreadLocal`.

**Plain child threads do not inherit bindings.** Inheritance is part of the
preview structured-concurrency model (`appendix-preview-features`). With an
ordinary `Thread`, bind the value again inside it.

**Share immutable values.** The binding mechanism is safe, but a mutable
object placed in a scoped value can still be changed by several threads at
once. Prefer records (`m04-11-records`), strings, or other immutable types.

**Keep the key private.** A scoped value acts as a capability: any code holding
the key can read its current value. A `private static final` field is the usual
home.

**Do not replace every parameter with one.** Scoped values are for
cross-cutting context that many layers need. Ordinary inputs belong in normal
parameters, where the compiler can check them.

## Exercises

### 1. Read a user id

Write `WhoAmI.java` with a private static `ScopedValue<String> USER`. Bind it to
`ada` and call a helper that prints `user=ada`. The helper must not take a
parameter.

```bash title="Shell"
java WhoAmI.java
```

```text title="Expected output"
user=ada
```

### 2. Return a result

Write `Answer.java`: bind `ScopedValue<Integer> FACTOR` to `6`, use `call()`
to compute `FACTOR.get() * 7`, and print `answer=42`.

```bash title="Shell"
java Answer.java
```

```text title="Expected output"
answer=42
```

### 3. Show rebinding

Write `Layers.java` with `ScopedValue<String> LAYER`. Print `outer=A`, then in
a nested scope print `inner=B`, then print `restored=A`, and finally print
`bound=false` after the outer scope.

```bash title="Shell"
java Layers.java
```

```text title="Expected output"
outer=A
inner=B
restored=A
bound=false
```

## Solutions

### 1.

```java title="WhoAmI.java"
import java.lang.ScopedValue;

public class WhoAmI {
    private static final ScopedValue<String> USER = ScopedValue.newInstance();

    public static void main(String[] args) {
        ScopedValue.where(USER, "ada").run(() -> show());
    }

    static void show() {
        System.out.println("user=" + USER.get());
    }
}
```

`show` reads the key from its calling thread's scope; no parameter is needed.

### 2.

```java title="Answer.java"
import java.lang.ScopedValue;

public class Answer {
    private static final ScopedValue<Integer> FACTOR = ScopedValue.newInstance();

    public static void main(String[] args) {
        int answer = ScopedValue.where(FACTOR, 6)
                .call(() -> FACTOR.get() * 7);
        System.out.println("answer=" + answer);
    }
}
```

`call()` returns the lambda's value and then unbinds `FACTOR`.

### 3.

```java title="Layers.java"
import java.lang.ScopedValue;

public class Layers {
    private static final ScopedValue<String> LAYER = ScopedValue.newInstance();

    public static void main(String[] args) {
        ScopedValue.where(LAYER, "A").run(() -> {
            System.out.println("outer=" + LAYER.get());
            ScopedValue.where(LAYER, "B").run(() ->
                    System.out.println("inner=" + LAYER.get()));
            System.out.println("restored=" + LAYER.get());
        });
        System.out.println("bound=" + LAYER.isBound());
    }
}
```

The nested binding is visible only inside its own `run`, then `A` returns and
finally the key becomes unbound.

## References

- [`java.lang.ThreadLocal`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ThreadLocal.html)
- [`java.lang.ScopedValue`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ScopedValue.html)
- [JEP 506 — Scoped Values](https://openjdk.org/jeps/506)
- [`java.lang.ScopedValue.Carrier`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ScopedValue.Carrier.html)

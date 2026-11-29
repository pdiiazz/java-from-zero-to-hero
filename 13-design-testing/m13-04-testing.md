---
id: m13-04-testing
module: m13-design-testing
order: 4
title: Testing with JUnit 5
since: java-8
java_version: 25
prerequisites: [m13-01-solid, m13-03-logging-diagnostics]
minutes: 35
---

## Why it exists

A test is an executable example that checks a promise. It catches regressions when you change code, and it documents what the code is supposed to do. Testing comes last in this course on purpose: good tests are easy when the design from `m13-01-solid` has small seams and observable behaviour, and diagnostics from `m13-03-logging-diagnostics` help explain a failure.

JUnit 5 is the common test library for core Java. It is **not part of the JDK**: the snippets below show the API you write, not a build project or a harness. To run them outside this course, JUnit Jupiter must be on the test class path. Nothing here requires a generated project; the examples are documentation.

Java also has a built-in `assert` statement. It is useful for internal checks, but it is disabled unless you pass `-ea`, so it is not a replacement for a test framework.

## Syntax

A JUnit test class is an ordinary class with annotated methods:

```java title="JUnit 5 shape"
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

class TotalTest {
    @Test
    void withTax() {
        assertEquals(1200, new Total().withTax(1000, 20));
    }
}
```

| Annotation or method | Purpose |
| -------------------- | ------- |
| `@Test` | mark a method as a test |
| `@BeforeEach` | run setup before every test |
| `@ParameterizedTest` | run one test with several inputs |
| `@ValueSource`, `@CsvSource` | supply simple values or rows |
| `@DisplayName` | give a test a readable label |
| `assertEquals`, `assertTrue`, `assertNull` | check a value |
| `assertThrows` | check that an exception is thrown |
| `assertAll` | group checks so all are reported |

The Java `assert` statement has a different shape:

```java title="Built-in assert"
assert condition : "message shown on failure";
```

It throws `AssertionError` when enabled with `java -ea`. Without `-ea` the statement does nothing, including skipping evaluation of the message.

## Examples

### 1. A first test for a small class

```java title="Total.java"
final class Total {
    int withTax(int cents, int percent) {
        if (percent < 0) {
            throw new IllegalArgumentException("percent cannot be negative");
        }
        return cents + cents * percent / 100;
    }
}
```

```java title="TotalTest.java"
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

class TotalTest {
    @Test
    void addsTwentyPercent() {
        Total total = new Total();
        assertEquals(1200, total.withTax(1000, 20));
    }
}
```

```text title="Test report (illustrative)"
PASS TotalTest.addsTwentyPercent
```

The tested class has one job, so the test needs no framework, database or network. That is the design goal from `m13-01-solid` showing up in practice.

### 2. Setup and parameterized inputs

```java title="TotalRowsTest.java"
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import static org.junit.jupiter.api.Assertions.assertEquals;

class TotalRowsTest {
    private Total total;

    @BeforeEach
    void setUp() { total = new Total(); }

    @ParameterizedTest(name = "{0} cents at {1}% -> {2}")
    @CsvSource({"1000, 20, 1200", "500, 10, 550"})
    @DisplayName("withTax uses the given percentage")
    void withTax(int cents, int percent, int expected) {
        assertEquals(expected, total.withTax(cents, percent));
    }
}
```

```text title="Test report (illustrative)"
PASS withTax uses the given percentage (1000 cents at 20% -> 1200)
PASS withTax uses the given percentage (500 cents at 10% -> 550)
```

`@BeforeEach` creates a fresh `Total` per invocation; `@CsvSource` converts each comma-separated row to the method's `int` parameters. The report format is illustrative because it depends on how you run the tests.

### 3. Exceptions and the logging boundary

```java title="TotalErrorTest.java"
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertAll;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

class TotalErrorTest {
    @Test
    void rejectsNegativePercent() {
        IllegalArgumentException error = assertThrows(
                IllegalArgumentException.class,
                () -> new Total().withTax(1000, -1));
        assertAll(
                () -> assertEquals("percent cannot be negative", error.getMessage()),
                () -> assertEquals(0, error.getSuppressed().length)
        );
    }
}
```

```text title="Test report (illustrative)"
PASS TotalErrorTest.rejectsNegativePercent
```

`assertThrows` both checks the type and returns the exception so you can check its message. This test checks the *decision* to reject bad input, not the exact log line a logger might emit; see `m13-03-logging-diagnostics` for why log formatting is a poor contract.

## Gotchas

**JUnit is not the JDK `assert` statement.** JUnit annotations and assertions come from the library you add to a project. Java's `assert` is a language statement disabled by default, and a failed one throws `AssertionError`.

**Tests need no `public`.** JUnit 5 test classes and methods can be package-private. Adding `public` is harmless but unnecessary.

**Compare floating point with a tolerance.** Use `assertEquals(expected, actual, delta)` rather than exact equality for `double`. Exact decimal amounts belong in `BigDecimal` (`m03-03-bigdecimal-biginteger`).

**Do not test logging text as a business rule.** A formatter change should not break a test. Test the value or exception that caused the log, as in Example 3, and use the diagnostics from `m13-03-logging-diagnostics` when investigating a failure.

**Avoid `now()` in expected values.** A test that calls `LocalTime.now()` can fail on a slow machine or at midnight. Pass a fixed value or inject a `Clock` from `m03-05-datetime`.

**Do not sleep to wait for concurrency.** `Thread.sleep` makes tests slow and still unreliable. Use timeouts and synchronisation tools from the concurrency module, then assert the final state.

## Exercises

### 1. Test an average

Write `AverageTest.java` with one `@Test` that checks `new Average().of(new int[] {10, 20, 15})` equals 15. Assume `Average` is the
class from `m13-01-solid`.

```text title="Expected output"
PASS AverageTest.average
```

### 2. Parameterize a doubling test

Write `DoubleTest.java` with a `@ParameterizedTest` and `@CsvSource` rows `2, 4` and `5, 10` for a method `twice(int)` that returns twice its input.

```text title="Expected output"
PASS twice(2) = 4
PASS twice(5) = 10
```

### 3. Test an exception

Write `NegativeTest.java` that uses `assertThrows` on `new Total().withTax(1000, -1)` and checks that the message is `percent cannot be negative`.

```text title="Expected output"
PASS rejectsNegativePercent
```

### 4. Enable the built-in assertion

Write `AssertDemo.java` with `assert 1 + 1 == 2 : "math broke";` followed by `IO.println("ok")`. Run it with the flag that enables assertions.

```bash title="Shell"
java -ea AssertDemo.java
```

```text title="Expected output"
ok
```

## Solutions

### 1.

```java title="AverageTest.java"
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

class AverageTest {
    @Test
    void average() {
        assertEquals(15, new Average().of(new int[] {10, 20, 15}));
    }
}
```

The assertion states the expected value first, which is the JUnit convention.

### 2.

```java title="DoubleTest.java"
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import static org.junit.jupiter.api.Assertions.assertEquals;

class DoubleTest {
    int twice(int value) { return value * 2; }

    @ParameterizedTest(name = "twice({0}) = {1}")
    @CsvSource({"2, 4", "5, 10"})
    void doubles(int input, int expected) {
        assertEquals(expected, twice(input));
    }
}
```

Each CSV row becomes one invocation with two `int` arguments.

### 3.

```java title="NegativeTest.java"
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

class NegativeTest {
    @Test
    void rejectsNegativePercent() {
        IllegalArgumentException e = assertThrows(
                IllegalArgumentException.class,
                () -> new Total().withTax(1000, -1));
        assertEquals("percent cannot be negative", e.getMessage());
    }
}
```

The lambda is the code under test; `assertThrows` fails the test if it does not throw the expected type.

### 4.

```java title="AssertDemo.java"
void main() {
    assert 1 + 1 == 2 : "math broke";
    IO.println("ok");
}
```

`-ea` enables assertions; the condition is true, so no `AssertionError` is thrown and `ok` is printed. Without `-ea` the assertion is ignored and the output would be the same.

## References

- [JLS §14.10 — The assert Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
- [`java.lang.AssertionError`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/AssertionError.html)
- [Java SE 25 API specification](https://docs.oracle.com/en/java/javase/25/docs/api/)
- [`java` tool specification](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)

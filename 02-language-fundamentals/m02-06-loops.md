---
id: m02-06-loops
module: m02-language-fundamentals
order: 6
title: Loops
since: java-1.0
java_version: 25
prerequisites: [m02-05-conditionals]
minutes: 30
---

## Why it exists

Many tasks in programming are repetitive: print numbers from 1 to 10, add up
values, search for a match, or keep asking until a condition changes. Writing the
same line over and over is not just tiring; it makes code harder to change.

A **loop** runs a block of code repeatedly while a condition holds, or once for
each item in a sequence. Java's loops let you express repetition clearly. You
describe the pattern once, and Java repeats it as many times as needed.

This topic builds on conditionals from `m02-05-conditionals`, because loops
depend on boolean tests. It also prepares you for arrays in `m02-07-arrays`,
where the enhanced `for` loop becomes especially useful.

## Syntax

```java title="while loop"
int count = 1;
while (count <= 3) {
    IO.println(count);
    count++;
}
```

A `while` loop checks its condition before each iteration. If the condition is
false at the beginning, the body runs zero times.

```java title="for and do-while loops"
for (int i = 0; i < 3; i++) {
    IO.println(i);
}

int n = 1;
do {
    IO.println(n);
    n++;
} while (n <= 3);
```

A classic `for` loop groups three parts: initialization (`int i = 0`),
condition (`i < 3`), and update (`i++`). A `do-while` loop runs its body once
before checking the condition, so it always executes at least once.

```java title="break and continue"
for (int i = 1; i <= 5; i++) {
    if (i == 3) {
        continue; // skip this iteration
    }
    if (i == 5) {
        break; // leave the loop
    }
    IO.println(i);
}
```

`break` exits the loop immediately. `continue` skips the rest of the current
iteration and moves to the next one. Use them sparingly; simple loop conditions
are often easier to follow.

## Examples

### Count with a for loop

The classic `for` loop is ideal when you know how many times to repeat.

```java title="CountUp.java"
void main() {
    for (int i = 1; i <= 5; i++) {
        IO.println("count: " + i);
    }
}
```

```text title="Output"
count: 1
count: 2
count: 3
count: 4
count: 5
```

The loop starts at `1`, runs while `i <= 5`, and adds `1` after each iteration.
The variable `i` is scoped to the loop, so it is not available after the loop
ends. This keeps loop counters from leaking into the rest of the method.

### Repeat until a condition changes

A `while` loop is a good fit when repetition depends on a condition that changes
during the work.

```java title="Countdown.java"
void main() {
    int remaining = 3;

    while (remaining > 0) {
        IO.println("remaining: " + remaining);
        remaining--;
    }

    IO.println("done");
}
```

```text title="Output"
remaining: 3
remaining: 2
remaining: 1
done
```

Each iteration prints the current value and decreases `remaining`. When
`remaining` becomes `0`, the condition `remaining > 0` is false and the loop
stops. Forgetting to update the condition variable is a common cause of infinite
loops.

### Use break and continue carefully

`break` and `continue` can make certain loops clearer, but they should be easy
to justify.

```java title="SkipAndStop.java"
void main() {
    for (int i = 1; i <= 6; i++) {
        if (i == 2) {
            continue;
        }
        if (i == 5) {
            break;
        }
        IO.println("value: " + i);
    }
    IO.println("loop ended");
}
```

```text title="Output"
value: 1
value: 3
value: 4
loop ended
```

When `i` is `2`, `continue` skips the print for that iteration. When `i` is
`5`, `break` exits the loop entirely, so `5` and `6` are never printed. The
final message shows that normal code after the loop still runs.

## Gotchas

**Infinite loops are easy to create.** If the condition never becomes false, a
`while` or `for` loop runs forever. Make sure something inside the loop moves the
state toward the stopping condition.

**Off-by-one errors are common.** The difference between `i < 5` and `i <= 5`
matters. When counting, be clear about whether you want to include the end value.

**`do-while` always runs once.** That is useful when you must do work before you
can test the condition, but surprising if you assumed the condition was checked
first.

**Loop variables have scope.** A variable declared in `for (int i = 0; ...)` exists
only inside that loop. Declare it outside the loop only if you need it after the
loop finishes.

**`break` exits only the nearest loop.** If you later nest loops (a loop inside a
loop, covered in `m02-07-arrays` examples and beyond), `break` leaves only the
innermost loop.

**Prefer clarity over cleverness.** A loop with simple conditions is easier to
debug than one packed with `break`, `continue`, and complicated updates.

## Exercises

### 1. Print numbers 1 to 3

Create `OneToThree.java`. Use a loop to print the numbers 1, 2, and 3 on
separate lines.

```text title="Expected output"
1
2
3
```

### 2. Sum numbers

Create `SumToFive.java`. Use a loop to add the numbers 1 through 5 and print the
sum.

```text title="Expected output"
sum: 15
```

### 3. Count down

Create `CountDown.java`. Start at 3 and count down to 1 using a `while` loop,
then print `Go!`.

```text title="Expected output"
3
2
1
Go!
```

### 4. Skip an iteration

Create `SkipThree.java`. Loop from 1 to 5. Skip 3 using `continue`, and print
the other numbers.

```text title="Expected output"
1
2
4
5
```

## Solutions

### 1. Print numbers 1 to 3

```java title="OneToThree.java"
void main() {
    for (int i = 1; i <= 3; i++) {
        IO.println(i);
    }
}
```

The `for` loop is a natural fit because the number of iterations is known before
the loop starts.

### 2. Sum numbers

```java title="SumToFive.java"
void main() {
    int sum = 0;
    for (int i = 1; i <= 5; i++) {
        sum += i;
    }
    IO.println("sum: " + sum);
}
```

`sum` starts at 0 outside the loop. Each iteration adds the current value of
`i`. After the loop ends, `sum` contains the total.

### 3. Count down

```java title="CountDown.java"
void main() {
    int n = 3;
    while (n >= 1) {
        IO.println(n);
        n--;
    }
    IO.println("Go!");
}
```

The `while` loop keeps running as long as `n >= 1`. The `n--` update prevents an
infinite loop and moves the countdown toward its end.

### 4. Skip an iteration

```java title="SkipThree.java"
void main() {
    for (int i = 1; i <= 5; i++) {
        if (i == 3) {
            continue;
        }
        IO.println(i);
    }
}
```

When `i` is 3, `continue` skips the `IO.println(i)` call and goes to the next
iteration. All other values are printed normally.

## References

- [JLS §14 — Statements](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
- [`java.lang.Iterable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Iterable.html)
- [JLS §14.12 — The while Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.12)
- [JLS §14.13 — The do Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.13)
- [JLS §14.14 — The for Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
- [JLS §14.15 — The break Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.15)
- [JLS §14.16 — The continue Statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.16)

---
id: m02-07-arrays
module: m02-language-fundamentals
order: 7
title: Arrays
since: java-1.0
java_version: 25
prerequisites: [m02-06-loops]
minutes: 35
---

## Why it exists

Sometimes one variable is not enough. If you want to store three quiz scores,
you could create `score1`, `score2`, and `score3`. That works for three values,
but it breaks down quickly when you have ten, a hundred, or a number chosen by
the user. You need a way to group related values together.

An **array** is a fixed-size container that holds values of the same type. Each
value lives in a numbered slot called an **index**. Arrays let you work with
groups of data using loops (covered in `m02-06-loops`) instead of repeating
variable names.

Arrays are simple, fast, and everywhere in Java. They also introduce an
important runtime error: `ArrayIndexOutOfBoundsException`. You will see that
exception in detail later in `m08-01-exceptions`; for now, this topic shows what
it means and how to avoid it.

## Syntax

```java title="Create and access arrays"
int[] scores = {10, 20, 30};       // array literal
String[] names = new String[3];    // array of 3 String slots

IO.println(scores[0]);             // first element: 10
scores[1] = 25;                    // change second element
IO.println(scores.length);         // number of elements: 3
```

Array indexes start at `0`. That means an array with 3 elements has valid
indexes `0`, `1`, and `2`. The `length` field tells you how many elements the
array can hold. `length` is a count, not the last index.

```java title="Loop over arrays"
int[] values = {4, 5, 6};

for (int i = 0; i < values.length; i++) {
    IO.println(values[i]);
}

for (int value : values) {        // enhanced for loop
    IO.println(value);
}
```

Use a classic `for` loop when you need the index. Use an enhanced `for` loop
when you only need each value. The enhanced `for` loop reads clearly: "for each
value in values".

## Examples

### Store and read values

This example creates an array, reads elements, and updates one of them.

```java title="Scores.java"
void main() {
    int[] scores = {10, 20, 30};
    IO.println("first: " + scores[0]);
    IO.println("second: " + scores[1]);
    IO.println("length: " + scores.length);

    scores[1] = 25;
    IO.println("updated second: " + scores[1]);
}
```

```text title="Output"
first: 10
second: 20
length: 3
updated second: 25
```

`scores[0]` accesses the first element. `scores[1] = 25` replaces the second
element. The array still has length 3; changing an element does not change the
array's size.

### Loop through an array

Loops and arrays work naturally together.

```java title="ArraySum.java"
void main() {
    int[] numbers = {3, 4, 5};
    int sum = 0;

    for (int number : numbers) {
        sum += number;
    }

    IO.println("sum: " + sum);

    for (int i = 0; i < numbers.length; i++) {
        IO.println("index " + i + ": " + numbers[i]);
    }
}
```

```text title="Output"
sum: 12
index 0: 3
index 1: 4
index 2: 5
```

The enhanced `for` loop is perfect for adding up values because you do not care
about the index. The classic `for` loop is useful when you want to print both the
index and the value.

### Understand ArrayIndexOutOfBoundsException

Accessing an index that does not exist is a runtime error.

```java title="BoundsDemo.java"
void main() {
    int[] values = {10, 20, 30};
    IO.println("last: " + values[2]);
    IO.println("bad: " + values[3]);
}
```

```text title="Output"
last: 30
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3
```

The valid indexes for this array are `0`, `1`, and `2`. Asking for `values[3]`
goes past the end. Java throws `ArrayIndexOutOfBoundsException`, which means
"you asked for an array slot that does not exist". You will learn how to handle
exceptions with `try`/`catch` in `m08-01-exceptions`; for now, the right fix is
to use valid indexes and check `length`.

## Gotchas

**Indexes start at 0.** The first element is `values[0]`, not `values[1]`. This
is normal in Java, but it takes practice.

**The last index is `length - 1`.** An array of length 3 has indexes 0, 1, and
2. There is no index 3.

**`ArrayIndexOutOfBoundsException` is a runtime error.** The code may compile
fine, but it fails when it runs an invalid index. Always think about whether an
index can be negative or greater than or equal to `length`.

**Arrays have fixed size.** Once created, an array cannot grow or shrink. If you
need a container that can change size, you will learn about collections later
in `m06-01-collection-contracts`.

**All elements have the same type.** An `int[]` can only hold `int` values. This
makes arrays predictable and efficient.

**Uninitialized object arrays contain `null`.** A `new String[3]` creates three
slots, all initially `null`. Primitive arrays get default values like `0`,
`false`, or `0.0`.

## Exercises

### 1. Read array elements

Create `FirstLast.java`. Create an `int[]` containing `5, 10, 15`. Print the
first element and the last element.

```text title="Expected output"
first: 5
last: 15
```

### 2. Sum with an enhanced for

Create `ArrayTotal.java`. Create an `int[]` containing `2, 4, 6, 8`. Use an
enhanced `for` loop to compute the sum and print it.

```text title="Expected output"
sum: 20
```

### 3. Find the length

Create `NameCount.java`. Create a `String[]` containing `"Ana"`, `"Bo"`, and
`"Cy"`. Print the array length and each name on its own line.

```text title="Expected output"
count: 3
Ana
Bo
Cy
```

### 4. Update an element

Create `UpdateScore.java`. Create an `int[]` containing `7, 8, 9`. Change the
second element to `10`, then print all elements in order.

```text title="Expected output"
7
10
9
```

## Solutions

### 1. Read array elements

```java title="FirstLast.java"
void main() {
    int[] numbers = {5, 10, 15};
    IO.println("first: " + numbers[0]);
    IO.println("last: " + numbers[numbers.length - 1]);
}
```

The first index is `0`. The last index is `length - 1`, which works even if you
change the array size later.

### 2. Sum with an enhanced for

```java title="ArrayTotal.java"
void main() {
    int[] numbers = {2, 4, 6, 8};
    int sum = 0;

    for (int number : numbers) {
        sum += number;
    }

    IO.println("sum: " + sum);
}
```

The enhanced `for` loop visits each value in order. It is a clean choice here
because the index is not needed.

### 3. Find the length

```java title="NameCount.java"
void main() {
    String[] names = {"Ana", "Bo", "Cy"};
    IO.println("count: " + names.length);

    for (String name : names) {
        IO.println(name);
    }
}
```

`names.length` gives the number of elements. The enhanced `for` loop prints each
name without manual index management.

### 4. Update an element

```java title="UpdateScore.java"
void main() {
    int[] scores = {7, 8, 9};
    scores[1] = 10;

    for (int score : scores) {
        IO.println(score);
    }
}
```

The assignment `scores[1] = 10` replaces the value at index 1. The array keeps
the same length; only that one slot changes.

## References

- [JLS §10 — Arrays](https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html)
- [`java.util.Arrays`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)
- [`java.lang.ArrayIndexOutOfBoundsException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ArrayIndexOutOfBoundsException.html)
- [`java.lang.reflect.Array`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/Array.html)
- [JLS §15.10.3 — Array Access Expressions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.10.3)

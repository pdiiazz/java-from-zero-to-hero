---
id: m05-04-annotations
module: m05-type-system
order: 4
title: Annotations
since: java-5
java_version: 25
prerequisites: [m04-08-abstract-vs-interface, m05-01-generics]
minutes: 25
---

## Why it exists

Sometimes you need to say something about code that is not executable: "this
method is old", "this override is intentional". Comments help humans but not
tools. An **annotation** is structured metadata attached to a declaration;
the compiler can check it, and programs can read it with reflection
(`m05-05-reflection`). An annotation never changes what a method does by
itself — some reader must interpret it.

Java supplies `@Override`, `@Deprecated` and `@SuppressWarnings`, and you can
declare your own.

## Syntax

An annotation type uses `@interface`. Meta-annotations declare where it may
appear and how long it is kept:

```java title="Note.java"
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD})
public @interface Note {
    String value();              // required
    int priority() default 0;    // optional
}
```

`ElementType` is an enum (`m04-12-enums`). Retention policies are `SOURCE`
(source only), `CLASS` (in the class file, not readable at run time — the
default), and `RUNTIME` (readable while running). Use an annotation on the
declarations allowed by `@Target`:

```java title="UseNote.java"
@Note("class note")
class UseNote {
    @Note(value = "method note", priority = 2)
    void run() { }
}
```

With one element named `value`, `@Note("text")` shortens
`@Note(value = "text")`. To allow repeats, provide a container:

```java title="Tag.java"
import java.lang.annotation.Repeatable;

@Repeatable(Tags.class)
public @interface Tag { String value(); }

@interface Tags { Tag[] value(); }   // container, in the same file
```

## Examples

### Built-in checks

`@Override` turns a typo in a method name into a compile error; `@Deprecated`
documents that callers should move on.

```java title="SpeakerDemo.java"
class Speaker {
    void speak() { System.out.println("speaking"); }

    @Deprecated(since = "2.0", forRemoval = false)
    void oldGreeting() { }
}

final class LoudSpeaker extends Speaker {
    @Override
    void speak() { System.out.println("loud speaking"); }
}

class SpeakerDemo {
    public static void main(String[] args) {
        new LoudSpeaker().speak();
    }
}
```

```text title="Expected output"
loud speaking
```

Writing `speek()` with `@Override` would fail compilation at that line.

### A custom annotation on a class and a method

```java title="NoteDemo.java"
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
@interface Note { String value(); }

@Note("demo class")
class NoteDemo {
    @Note("demo method")
    String run() { return "note applied"; }

    public static void main(String[] args) {
        System.out.println(new NoteDemo().run());
    }
}
```

```text title="Expected output"
note applied
```

The annotation is metadata only; printing the result does not read it. A
runtime reader can find both notes because retention is `RUNTIME`.

## Gotchas

**Default retention is `CLASS`.** Without
`@Retention(RetentionPolicy.RUNTIME)`, reflection finds nothing at run time.

**Annotations do nothing on their own.** A compiler check, a tool or your own
reflection code must interpret them.

**Elements are restricted.** Primitives, `String`, `Class`, enum constants,
other annotations and arrays of those are allowed; a mutable object is not.

**Repeatable requires a container.** It must declare `Tag[] value()`, and its
retention and targets must cover the repeated annotation.

## Exercises

### 1. Declare a marker

Write `@interface Marker` with runtime retention and `@Target(ElementType.TYPE)`.
Annotate `class Tagged` and print `tagged ok`.

```text title="Expected output"
tagged ok
```

### 2. Give an annotation elements

Declare `@Info(String author(), int year() default 2026)`. Annotate a method
with `@Info(author = "Ada")` and print `info applied` from that method.

```text title="Expected output"
info applied
```

### 3. Let @Override catch a typo

A class `Base` declares `void speak()`. A subclass writes
`@Override void speek()` and does not compile. Fix the name and print `speak`.

```text title="Expected output"
speak
```

## Solutions

### 1.

```java title="MarkerDemo.java"
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@interface Marker { }

@Marker
class Tagged {
    static void show() { System.out.println("tagged ok"); }
}

class MarkerDemo {
    public static void main(String[] args) { Tagged.show(); }
}
```

A marker has no elements; `TYPE` allows it on a class or interface.

### 2.

```java title="InfoDemo.java"
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
@interface Info {
    String author();
    int year() default 2026;
}

class InfoDemo {
    @Info(author = "Ada")
    String run() { return "info applied"; }

    public static void main(String[] args) {
        System.out.println(new InfoDemo().run());
    }
}
```

Omitting `year` uses its default; omitting required `author` is an error.

### 3.

```java title="OverrideDemo.java"
class Base {
    void speak() { }
}

final class Child extends Base {
    @Override
    void speak() { System.out.println("speak"); }
}

class OverrideDemo {
    public static void main(String[] args) { new Child().speak(); }
}
```

`@Override` now matches `Base.speak()`; the misspelled name would not compile.

## References

- [JLS §9.7 — Annotations](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html)
- [`java.lang.annotation.Annotation`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/annotation/Annotation.html)
- [`java.lang.annotation.Retention`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/annotation/Retention.html)
- [`java.lang.annotation.Target`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/annotation/Target.html)
- [`java.lang.annotation.Repeatable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/annotation/Repeatable.html)
- [JLS §9.6.4.2 — `@Repeatable`](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html)

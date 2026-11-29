---
id: m09-05-json
module: m09-io-and-files
order: 5
title: JSON with Jackson
since: java-25
java_version: 25
prerequisites: [m09-02-streams-charsets, m04-01-classes-constructors]
minutes: 25
---

## Why it exists

Serialization in `m09-04-serialization` is excellent for Java-to-Java storage,
but its binary bytes are not readable by a browser or by a program written in
another language. **JSON** is a small text format built from objects, arrays,
strings, numbers, booleans, and `null`. It is the common language of web APIs
and configuration files.

The JDK does not include a general JSON binding library. **Jackson** is a
widely used third-party library whose central class, `ObjectMapper`, converts
between Java objects and JSON text. It is not part of `java.base`: you must add
a Jackson dependency to your class path in your own build. This topic documents
snippets only; it does not create a build project or add dependencies to this
repository.

## Syntax

After adding Jackson to your class path, import its classes and create one
`ObjectMapper`:

```java title="MapperShape.java"
import com.fasterxml.jackson.databind.ObjectMapper;
ObjectMapper mapper = new ObjectMapper();
String json = mapper.writeValueAsString(object);
Person restored = mapper.readValue(json, Person.class);
```

`writeValueAsString` turns an object into JSON text. `readValue` turns JSON text
back into an object of the requested class. Both throw the checked
`JsonProcessingException` (covered in `m08-01-exceptions`), so a method that
calls them must catch it or declare it.

A **record** (covered in `m04-11-records`) is a compact way to declare a small
data carrier such as `record Person(String name, int age) {}`. Jackson reads its
component names as JSON property names when you use a recent Jackson version.

For generic targets such as `List<Person>` or `Map<String, Object>`, pass a
`TypeReference`; an anonymous class
(covered in `m04-09-nested-inner-anonymous`) preserves the type arguments that
Java erases at run time (covered in `m05-03-erasure`):

```java title="TypeReferenceShape.java"
import com.fasterxml.jackson.core.type.TypeReference;
import java.util.List;
List<Person> people = mapper.readValue(json, new TypeReference<List<Person>>() {});
```

`ObjectMapper` also has methods for files and streams, so it can read a JSON
file opened with the `Path` and stream APIs from `m09-01-path-files` and
`m09-02-streams-charsets` instead of an in-memory string.

## Examples

### 1. Convert a record to JSON and back

The JSON property names come from the record components. The second line proves
that `readValue` rebuilt a real `Person` object, not a map.

```java title="PersonJson.java"
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
record Person(String name, int age) {}
void main() throws JsonProcessingException {
    ObjectMapper mapper = new ObjectMapper();
    String json = mapper.writeValueAsString(new Person("Ada", 36));
    IO.println(json);
    Person back = mapper.readValue(json, Person.class);
    IO.println(back.name() + " " + back.age());
}
```

```text title="Expected output"
{"name":"Ada","age":36}
Ada 36
```

### 2. Read JSON into a map

When you do not have a Java class for the data, read into a `Map`
(covered in `m06-01-collection-contracts`). JSON numbers become `Integer` or
`Double` values here, so print them as objects rather than assuming a type.

```java title="WeatherJson.java"
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.util.Map;
void main() throws JsonProcessingException {
    ObjectMapper mapper = new ObjectMapper();
    String json = "{\"city\":\"Lima\",\"visits\":3}";
    Map<String, Object> data = mapper.readValue(json,
            new TypeReference<Map<String, Object>>() {});
    IO.println("city=" + data.get("city") + ", visits=" + data.get("visits"));
}
```

```text title="Expected output"
city=Lima, visits=3
```

The `\"` sequences in the Java string literal put literal quotes into the JSON
text.

### 3. Read an array of records

A JSON array becomes a Java `List`. Passing plain `List.class` would lose the
`Person` type information, so `TypeReference` is required.

```java title="PeopleJson.java"
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.util.List;
record Person(String name, int age) {}
void main() throws JsonProcessingException {
    ObjectMapper mapper = new ObjectMapper();
    String json = "[{\"name\":\"Ada\",\"age\":36},{\"name\":\"Grace\",\"age\":45}]";
    List<Person> people = mapper.readValue(json, new TypeReference<List<Person>>() {});
    for (Person person : people) {
        IO.println(person.name());
    }
}
```

```text title="Expected output"
Ada
Grace
```

## Gotchas

**Jackson is not in the JDK.** Add the library with your build tool before
compiling these snippets. This topic deliberately contains no project files or
dependency declarations.

**Generic types need `TypeReference`.** Because of type erasure,
`mapper.readValue(json, List.class)` produces a list of generic maps, not a
`List<Person>`. Use `new TypeReference<List<Person>>() {}` for nested types.

**Unknown properties fail by default.** If JSON contains a field your class
does not declare, `readValue` throws. You can disable that check, but decide
deliberately: ignoring data can hide a mismatched API version.

**Polymorphic deserialization is a security risk.** Features such as
`@JsonTypeInfo` and default typing let the input choose which Java class to
instantiate. With untrusted JSON that can lead to remote code execution through
attacker-chosen classes. Avoid default typing on external input; if you truly
need polymorphism, use a narrow allow-list of explicit subtypes and a validated
type id. Never let arbitrary class names from JSON become live objects.

**JSON has one number type; Java does not.** A JSON number such as `3` may be
read as `Integer` or `Double` depending on the target field. Declare the
destination type explicitly. For `java.time` values, use the appropriate
Jackson Java-time module, which is a separate library, not part of the JDK.

**Reuse a configured `ObjectMapper`.** Once configuration is finished, an
`ObjectMapper` is safe for concurrent use. Building a new one for every call is
slow and can lead to inconsistent settings.

## Exercises

### 1. Write a record as JSON

Write `BookJson.java` with `record Book(String title, int year) {}`. Create a
mapper, serialize `new Book("Java", 2026)` with `writeValueAsString`, and print
the result. Declare `throws JsonProcessingException` on `main`.

```text title="Expected output"
{"title":"Java","year":2026}
```

### 2. Read JSON into a record

Write `BookRead.java`. Read the JSON text `{"title":"Java","year":2026}` into
`Book.class` with `readValue`, then print `title=Java year=2026` using the
record accessors.

```text title="Expected output"
title=Java year=2026
```

### 3. Read a list of records

Write `BooksRead.java`. Read
`[{"title":"Java","year":2026},{"title":"UML","year":2025}]` into a
`List<Book>` using `TypeReference`, then print each `title()` on its own line.

```text title="Expected output"
Java
UML
```

## Solutions

### 1.

```java title="BookJson.java"
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
record Book(String title, int year) {}
void main() throws JsonProcessingException {
    ObjectMapper mapper = new ObjectMapper();
    IO.println(mapper.writeValueAsString(new Book("Java", 2026)));
}
```

Jackson uses the record components as property names in declaration order.

### 2.

```java title="BookRead.java"
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
record Book(String title, int year) {}
void main() throws JsonProcessingException {
    ObjectMapper mapper = new ObjectMapper();
    String json = "{\"title\":\"Java\",\"year\":2026}";
    Book book = mapper.readValue(json, Book.class);
    IO.println("title=" + book.title() + " year=" + book.year());
}
```

Passing `Book.class` gives Jackson the concrete type it needs to construct.

### 3.

```java title="BooksRead.java"
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.util.List;
record Book(String title, int year) {}
void main() throws JsonProcessingException {
    ObjectMapper mapper = new ObjectMapper();
    String json = "[{\"title\":\"Java\",\"year\":2026},"
            + "{\"title\":\"UML\",\"year\":2025}]";
    List<Book> books = mapper.readValue(json, new TypeReference<List<Book>>() {});
    for (Book book : books) {
        IO.println(book.title());
    }
}
```

`TypeReference` keeps the element type `Book`, which erasure would otherwise
remove.

## References

- [`java.lang.Record`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Record.html)
- [`java.util.Map`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html)
- [Java SE 25 API specification](https://docs.oracle.com/en/java/javase/25/docs/api/)
- [`java.util.List`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html)
- [JLS §8.10 — Record Classes](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
- [JLS §4.6 — Type Erasure](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)
- [`java.io.IOException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/IOException.html)

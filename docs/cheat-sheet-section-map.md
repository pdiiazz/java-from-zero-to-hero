# Cheat-sheet section map

This is the course's coverage baseline: the 58 numbered sections of a Spanish
cheat sheet that is no longer published in this repo. Every section is mapped
below to a course topic id or to an explicit omission, so the map stands on its
own as a record of what was covered and what was deliberately left out. The
course teaches Java 25 in English, with snippets and exercises rather than a
reference dump.

## Section → topic map

| # | Cheat-sheet section | Course topic id(s) | Note |
| ---- | --- | --- | --- |
| 1 | Características de Java | `m01-01-design-goals` | Portability, typing, automatic storage. |
| 2 | Proceso de compilación de Java | `m00-01-run-java`, `m01-02-jvm-bytecode` | Source → class file → JVM. |
| 3 | Tipos primitivos | `m02-01-primitives` | Wrappers included. |
| 4 | Inferencia de tipos con `var` | `m02-02-variables-scope` | Local variable inference. |
| 5 | Operadores Java | `m02-03-numbers` | Arithmetic, bitwise, comparisons. |
| 6 | Variables y constantes | `m02-02-variables-scope`, `m04-03-static-final-init` | Constants with `final`. |
| 7 | Casting de tipos | `m02-04-conversions` | Widening and narrowing. |
| 8 | API de Java moderna: Módulo → Paquete → Clase | `m01-05-jpms`, `m04-01-classes-constructors` | Module boundary then type boundary. |
| 9 | Clase `Math` | `m02-03-numbers` | Random values use `RandomGenerator` (correction C4). |
| 10 | Datos masivos: `BigInteger` y `BigDecimal` | `m03-03-bigdecimal-biginteger` | Exact arithmetic. |
| 11 | Clase `String` | `m03-01-string`, `m03-04-regex` | `split` takes a regex (correction C5). |
| 12 | Clase `Scanner` | `m09-02-streams-charsets` | Console scanner stays open (correction C1). |
| 13 | Condicionales | `m02-05-conditionals` | Includes `switch` expressions. |
| 14 | Bucles | `m02-06-loops` | `for`, `while`, enhanced `for`. |
| 15 | Arrays | `m02-07-arrays` | Bounds checks and copied arrays. |
| 16 | Los 4 pilares de la POO | `m04-01-classes-constructors`, `m04-02-encapsulation-access`, `m04-05-inheritance-super`, `m04-07-polymorphism-casting`, `m04-08-abstract-vs-interface` | One pillar per topic, in module order. |
| 17 | Constructores y `this` | `m04-01-classes-constructors` | Object creation. |
| 18 | Getters y Setters | `m04-02-encapsulation-access` | Access control. |
| 19 | Sobrecarga de métodos (Overloading) vs `@Override` | `m04-06-method-dispatch` | Compile-time vs run-time selection. |
| 20 | Constantes de clase con `final` | `m04-03-static-final-init` | `static final` fields. |
| 21 | `static` | `m04-03-static-final-init` | Class members and initialization order. |
| 22 | Herencia y `super` | `m04-05-inheritance-super` | `is-a` relationship. |
| 23 | Cadenas de herencia y `final` | `m04-05-inheritance-super`, `m04-03-static-final-init` | Constructor chain and final classes. |
| 24 | Clase `Object` | `m04-04-object-contract` | `equals`/`hashCode` together (correction C2). |
| 25 | Modificadores de acceso | `m04-02-encapsulation-access` | `private`, package, `protected`, `public`. |
| 26 | Polimorfismo | `m04-07-polymorphism-casting` | Substitutability. |
| 27 | Casting de objetos (Upcasting / Downcasting) | `m04-07-polymorphism-casting` | `instanceof` guard. |
| 28 | Abstracción: clases y métodos abstractos | `m04-08-abstract-vs-interface` | Abstract classes. |
| 29 | Interfaces | `m04-08-abstract-vs-interface` | Contracts and default methods. |
| 30 | Clases inner (internas) | `m04-09-nested-inner-anonymous` | Nested and inner types. |
| 31 | Clases internas anónimas | `m04-09-nested-inner-anonymous` | Lambdas supersede most uses (`m07-01-lambdas`). |
| 32 | Archivos `.jar` | `m01-06-gradle`, `m01-05-jpms` | Packaging as snippets only. |
| 33 | Excepciones | `m08-01-exceptions`, `m08-02-try-with-resources` | First introduced after M02. |
| 34 | Streams de datos | `m09-02-streams-charsets` | Character and byte streams. |
| 35 | Buffers | `m09-03-nio` | `ByteBuffer` and channels. |
| 36 | Streams de bytes (binario) | `m09-02-streams-charsets`, `m09-03-nio` | Byte-oriented I/O. |
| 37 | Serialización | `m09-04-serialization` | Java object serialization, with caveats. |
| 38 | Clase `File` | `m09-01-path-files` | Lead with `Path` (correction C6). |
| 39 | Programación genérica | `m05-01-generics`, `m05-02-wildcards`, `m05-03-erasure` | Generics, variance, erasure. |
| 40 | Programación multihilo (Threads) | `m11-01-threads`, `m11-02-memory-model`, `m11-03-synchronization`, `m11-04-executors` | From threads to executors. |
| 41 | Colecciones (`java.util`) | `m06-01-collection-contracts`, `m06-02-implementations`, `m06-03-comparable-comparator`, `m06-04-iteration-failfast`, `m06-05-optional` | Contracts before implementations. |
| 42 | Sockets | **Omission** — raw sockets are outside the core-Java track; `m09-06-http` covers network calls with `HttpClient`. | Deliberate omission, not a gap. |
| 43 | JDBC (Java Database Connectivity) | `m10-01-jdbc` | JDK-only database access. |
| 44 | Procedimientos almacenados y `PreparedStatement` | `m10-01-jdbc` | Parameterised statements. |
| 45 | Transacciones y metadatos | `m10-01-jdbc` | Commit/rollback and metadata. |
| 46 | Servlets | **Omission** — a web/framework topic outside the course ceiling. | Later path. |
| 47 | JavaBeans | **Omission** — a component convention outside the core-Java track. | Records and POJOs replace it in course examples. |
| 48 | Introspección (Reflection API) | `m05-05-reflection` | Respects JPMS (`m01-05-jpms`). |
| 49 | Principios SOLID | `m13-01-solid` | Design before testing. |
| 50 | Patrones de diseño | `m13-02-design-patterns` | Thread-safe singleton (correction C3). |
| 51 | Lambdas | `m07-01-lambdas` | Functional interfaces. |
| 52 | Referencias a métodos (Method References) | `m07-01-lambdas` | Abbreviated lambdas. |
| 53 | Streams API | `m07-02-stream-pipelines`, `m07-03-collectors`, `m07-04-stream-parallelism` | Pipelines, collectors, parallelism. |
| 54 | `Optional` | `m06-05-optional` | Absent values. |
| 55 | Records | `m04-11-records` | Transparent data carriers. |
| 56 | Enums | `m04-12-enums` | Fixed sets of constants. |
| 57 | Anotaciones | `m05-04-annotations` | Metadata and retention. |
| 58 | `Comparable` y `Comparator` | `m06-03-comparable-comparator` | Natural and custom order. |

**Coverage:** 55 sections mapped to topics, 3 explicit omissions (42, 46, 47).
All 58 sections are accounted for.

## Corrections carried into the course

| # | Stale cheat-sheet advice | Where the correction lives |
| --- | --- | --- |
| C1 | Closing a `Scanner` wrapping `System.in` | `m09-02-streams-charsets` — leave the console scanner open; close only scanners you own. |
| C2 | Overriding `equals` without `hashCode` | `m04-04-object-contract` — override both consistently. |
| C3 | Lazy null-check singleton | `m13-02-design-patterns` — thread-safe holder or enum singleton. |
| C4 | `Math.random()` as the default random source | `m02-03-numbers` — prefer `RandomGenerator`. |
| C5 | Treating `String.split` delimiters as plain text | `m03-04-regex` — escape regex metacharacters such as `.`. |
| C6 | Leading with `java.io.File` | `m09-01-path-files` — lead with `Path` and `Files`. |

## Gaps filled by the course, not by the cheat sheet

Gradle snippets (`m01-06-gradle`), JPMS (`m01-05-jpms`), type erasure
(`m05-03-erasure`), `java.time` (`m03-05-datetime`), regex (`m03-04-regex`),
logging and diagnostics (`m13-03-logging-diagnostics`), GC and memory
(`m01-03-memory-and-gc`), JSON and HTTP (`m09-05-json`, `m09-06-http`), scoped
values (`m11-06-scoped-values`), and testing (`m13-04-testing`). Preview and
incubating features stay in `12-language-evolution/appendix-preview-features.md`.

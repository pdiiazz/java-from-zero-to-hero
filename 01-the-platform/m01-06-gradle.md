---
id: m01-06-gradle
module: m01-the-platform
order: 6
title: Gradle with Kotlin DSL
since: java-25
java_version: 25
prerequisites: [m00-01-run-java, m01-01-design-goals]
minutes: 25
---

## Why it exists

`m00-01-run-java` drove the JDK directly: `javac` to compile, `java` to launch.
A real project adds packages, test sources, libraries, several artifacts and the
need to rebuild them the same way on another machine. Gradle describes that work
as a **task graph**: `compileJava` produces classes, `jar` packages them, `test`
consumes them, and `build` depends on verification and assembly.

This topic teaches Gradle's **Kotlin DSL**, where build files are Kotlin code
compiled by Gradle. `settings.gradle.kts` defines the build's structure;
`build.gradle.kts` configures one project: plugins, toolchain, dependencies,
repositories, tasks and packaging. Gradle follows Maven-compatible conventions,
so the standard `src/main/java` layout needs little configuration.

The course ships no build project: every snippet is illustrative. Use Gradle
9.1 or later (the first release that supports Java 25) and a JDK 25 toolchain.

## Syntax

The settings file runs first. Even for one project it is worth writing, because
`rootProject.name` becomes the default archive base name:

```kotlin title="settings.gradle.kts"
rootProject.name = "greeting-app"
```

A build script declares plugins, a toolchain, repositories, and dependencies:

```kotlin title="build.gradle.kts"
plugins {
    java
    application
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.apache.commons:commons-lang3:3.17.0")
    testImplementation("org.junit.jupiter:junit-jupiter:5.13.4")
}
```

`plugins {}` applies core plugins: `java` adds compilation, testing and `jar`;
`application` applies `java` too and adds `run` and distributions. The toolchain
selects the JDK used for compile, test and run — not merely the bytecode level.
`repositories` says where to look; `dependencies` says what is needed and where:
`implementation` for production compile and run, `testImplementation` for test
code, `runtimeOnly` for run-time-only libraries.

The default source layout is a convention, not a requirement:

```text title="Project layout"
.
├── settings.gradle.kts
├── build.gradle.kts
└── src
    ├── main
    │   ├── java/dev/example/Main.java
    │   └── resources/application.properties
    └── test/java/dev/example/MainTest.java
```

Tasks are invoked by name through the wrapper; discovery is a task too:

```bash title="Shell"
./gradlew tasks --all
./gradlew build
./gradlew run --args="Ada"
```

A plain runnable JAR sets a `Main-Class` manifest attribute, shown in Examples.

For packaging beyond a plain jar, the JDK supplies `jlink` (a custom runtime
image from modules) and `jpackage` (a launcher directory or platform installer).
A build can wrap those commands in its own tasks; here they are shell snippets.

## Examples

### Run an application and inspect the task graph

The application plugin needs only the main class. `public class Main` declares a
named container for code (`m04-01-classes-constructors`), and
`public static void main(String[] args)` is the entry point from
`m00-01-run-java`:

```java title="src/main/java/dev/example/Main.java"
package dev.example;
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, " + (args.length == 0 ? "world" : args[0]));
    }
}
```

```kotlin title="build.gradle.kts (application fragment)"
plugins {
    application
}
application {
    mainClass = "dev.example.Main"
}
```

```bash title="Shell"
./gradlew run --args="Ada"
```

```text title="Output (abridged)"
> Task :compileJava
> Task :classes
> Task :run

Hello, Ada
```

`run` is a `JavaExec` task that depends on `classes`: it puts `main` classes and
runtime dependencies on the class path and launches the configured class. It does
not depend on `jar`. `tasks --all` also lists `compileTestJava`, `test`,
`startScripts`, `installDist`, `distZip` and `distTar`.

### Make a runnable JAR

With the `dev.example.Main` class shown above, these settings and manifest
fragment make `jar` write the attribute `java -jar` reads:

```kotlin title="settings.gradle.kts"
rootProject.name = "demo"
```

```kotlin title="build.gradle.kts (manifest fragment)"
version = "1.0.0"
tasks.jar {
    manifest {
        attributes("Main-Class" to "dev.example.Main")
    }
}
```

```bash title="Shell"
./gradlew jar
java -jar build/libs/demo-1.0.0.jar
```

```text title="Output"
Hello, world
```

The archive name comes from `rootProject.name` (`demo` here) plus `version`.
`java -jar` ignores `-cp`, so dependencies are not bundled: use `installDist`
and its generated `bin/<app>` script when libraries are involved.

### Link a custom runtime and package it

For a modular application, put `module-info.java` in `src/main/java`; Gradle
infers the module path by default:

```java title="src/main/java/module-info.java"
module com.example.greet {
    exports com.example.greet;
}
```

```java title="src/main/java/com/example/greet/Main.java"
package com.example.greet;
public class Main {
    public static void main(String[] args) {
        System.out.println("greetings from " + (args.length == 0 ? "world" : args[0]));
    }
}
```

```bash title="Shell"
./gradlew jar
jlink --module-path "build/libs:$JAVA_HOME/jmods" \
      --add-modules com.example.greet \
      --launcher greet=com.example.greet/com.example.greet.Main \
      --strip-debug --no-header-files --no-man-pages \
      --output build/image
build/image/bin/greet Ada
```

```text title="Output"
greetings from Ada
```

The image holds only resolved modules and their dependencies, and has its own
`bin/java`. Use `;` instead of `:` on Windows and rebuild for each target OS and
architecture. `--bind-services` includes service providers.

`jpackage` consumes the modular JAR directly, or a distribution from
`installDist`:

```bash title="Shell"
jpackage --type app-image --name Greeting --module-path build/libs \
         --module com.example.greet/com.example.greet.Main --dest build/packages
jpackage --name Greeting --app-image build/packages/Greeting \
         --app-version 1.0.0 --type deb --dest build/installers
```

```text title="Expected output files"
build/packages/Greeting/bin/Greeting
build/installers/greeting_1.0.0_amd64.deb
```

Installer formats are platform-specific: `deb`/`rpm` on Linux, `pkg`/`dmg` on
macOS, `exe`/`msi` on Windows. `--module` and `--main-jar` are alternatives; to
reuse a jlink image, pass `--runtime-image build/image` instead.

## Gotchas

**The Kotlin DSL is real Kotlin.** Use quotes, parentheses and `=`. Plugins
applied in `plugins {}` contribute accessors such as `tasks.test`; plugins
applied with `apply(plugin = "...")` need string names or `configure<T> {}`.

**`settings.gradle.kts` is not `build.gradle.kts`.** It runs first and sets the
build-wide `rootProject.name`; setting it in the build script is too late.

**A toolchain is not `--release`.** `languageVersion = JavaLanguageVersion.of(25)`
selects a JDK 25 installation for compile, test and run; `options.release = 25`
only constrains the compiler's language level and API. Gradle's own JVM can be a
different version; `./gradlew -q javaToolchains` shows what is available.

**`compile` was removed in Gradle 7.** Use `implementation`, `testImplementation`
and `runtimeOnly`. A declared dependency without a repository still cannot resolve.

**Old snippets use `mainClass.set(...)`.** Current Gradle documents
`mainClass = "dev.example.Main"`. For modular applications set `mainModule` too;
then the main class is baked into `module-info.class`.

**`java -jar` does not bundle dependencies.** `Main-Class` selects a class, not
a class path; prefer `installDist` and its start script when libraries are involved.

**`jlink` needs modules.** Non-modular JARs on the class path cannot be linked.
Use modular JARs or JMODs on `--module-path`, plus `--add-modules` for extra roots.

**`jpackage` does not cross-compile.** Build each format on its target platform;
an app image is portable only within the same OS, architecture and JDK family.

## Exercises

### 1. Name the build and pin a Java 25 toolchain

With a Java 25 JDK installed, write `settings.gradle.kts` and a
`build.gradle.kts` that applies `java` and requests Java 25. Name the project
`demo`.

Expected output after `./gradlew -q javaToolchains` (abridged):

```text title="Expected output (abridged)"
 + OpenJDK 25
     | Location:           /path/to/jdk-25
     | Language Version:   25
     | Is JDK:             true
```

### 2. Make a dependency-free JAR runnable

Assume `rootProject.name = "demo"`, `version = "1.0.0"` and a `dev.example.Main`
that prints `jar ok`. Add the build-script fragment writing `Main-Class`.

Expected output after `./gradlew jar` and
`java -jar build/libs/demo-1.0.0.jar`:

```text title="Expected output"
jar ok
```

### 3. Link a modular application

A project has `module-info.java` declaring `module demo.image` and a class
`demo.image.Main` that prints `image ok`. `./gradlew jar` produced a modular JAR
in `build/libs`. Write a `jlink` command creating `build/image` with a launcher
named `image`.

Expected output after running that launcher:

```text title="Expected output"
image ok
```

## Solutions

### 1.

```kotlin title="settings.gradle.kts"
rootProject.name = "demo"
```

```kotlin title="build.gradle.kts"
plugins {
    java
}
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}
```

Gradle detects local JDKs automatically and uses the first Java 25 match.

### 2.

```kotlin title="build.gradle.kts (fragment)"
tasks.jar {
    manifest {
        attributes("Main-Class" to "dev.example.Main")
    }
}
```

The attribute is written to `build/libs/demo-1.0.0.jar` as
`Main-Class: dev.example.Main`; `java -jar` reads it.

### 3.

```bash title="Shell"
jlink --module-path "build/libs:$JAVA_HOME/jmods" \
      --add-modules demo.image \
      --launcher image=demo.image/demo.image.Main \
      --output build/image
build/image/bin/image
```

`--add-modules` makes `demo.image` a root; jlink resolves `java.base`
automatically. On Windows, separate paths with `;` and run
`build\image\bin\image.bat`.

## References

- [`jlink` tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jlink.html)
- [`jpackage` tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jpackage.html)
- [`java.lang.module.ModuleDescriptor`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/module/ModuleDescriptor.html)
- [Java SE 25 documentation](https://docs.oracle.com/en/java/javase/25/)
- [Gradle Kotlin DSL Primer](https://docs.gradle.org/current/userguide/kotlin_dsl.html)
- [Settings File Basics](https://docs.gradle.org/current/userguide/settings_file_basics.html)
- [Building Java & JVM projects](https://docs.gradle.org/current/userguide/building_java_projects.html)
- [The Java Plugin](https://docs.gradle.org/current/userguide/java_plugin.html)
- [The Application Plugin](https://docs.gradle.org/current/userguide/application_plugin.html)
- [Toolchains for JVM projects](https://docs.gradle.org/current/userguide/toolchains.html)
- [Declaring Dependencies](https://docs.gradle.org/current/userguide/declaring_dependencies_basics.html)
- [Compatibility Matrix](https://docs.gradle.org/current/userguide/compatibility.html)
- [`java` tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)

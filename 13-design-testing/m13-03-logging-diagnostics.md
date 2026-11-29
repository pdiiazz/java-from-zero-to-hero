---
id: m13-03-logging-diagnostics
module: m13-design-testing
order: 3
title: Logging and runtime diagnostics
since: java-11
java_version: 25
prerequisites: [m13-01-solid, m09-02-streams-charsets, m08-01-exceptions]
minutes: 30
---

## Why it exists

`IO.println` is perfect while learning, but a program that is already deployed needs a different kind of output: messages with severity, a stable format and a way to turn detail on or off without editing code. That is **logging**. Diagnostics go one step further: when a program is slow or stuck, you need evidence from the running JVM, not guesses.

The JDK ships all of this. `java.util.logging` is the built-in logging framework; `System.Logger` is a small facade in `java.lang`; JDK Flight Recorder (JFR) records events with low overhead; and tools such as `jcmd`, `jstack` and `jshell` inspect a process interactively. This topic uses only those JDK facilities — no external logging library or monitoring service.

## Syntax

```java title="Logging shapes"
import java.util.logging.Level;
import java.util.logging.Logger;

Logger logger = Logger.getLogger("com.example.orders");
logger.log(Level.INFO, "order accepted");
logger.log(Level.FINE, () -> "expensive detail " + buildDetail());
```

`System.Logger` uses a similar idea with its own levels:

```java title="System.Logger shape"
System.Logger facade = System.getLogger("orders");
facade.log(System.Logger.Level.WARNING, "slow response");
```

A `Logger` has a name and a level. `Handler` objects decide where records go (console, file) and `Formatter` objects decide how they look. A record passes both the logger's filter and the handler's filter, so **both** levels must allow it.

JFR uses events and a recording:

```java title="JFR shape"
import jdk.jfr.Event;
import jdk.jfr.Recording;

class Work extends Event {
    int orderId;
}

Recording recording = new Recording();
recording.enable(Work.class);
recording.start();
// create a Work, call begin(), then commit()
recording.stop();
recording.dump(Path.of("work.jfr"));
recording.close();
```

Useful commands from the JDK:

```bash title="Diagnostic commands"
jshell                    # inspect values interactively; /vars, /list, /reset
jcmd <pid> Thread.print   # thread dump of a running JVM
jstack -l <pid>           # thread dump with lock information
jfr summary work.jfr      # overview of a recorded file
```

## Examples

### 1. java.util.logging with a predictable format

```java title="Orders.java"
import java.util.logging.ConsoleHandler;
import java.util.logging.Formatter;
import java.util.logging.Level;
import java.util.logging.LogRecord;
import java.util.logging.Logger;

final class ShortFormatter extends Formatter {
    @Override public String format(LogRecord record) {
        return record.getLevel() + " " + record.getMessage() + System.lineSeparator();
    }
}

void main() {
    Logger logger = Logger.getLogger("com.example.orders");
    logger.setUseParentHandlers(false);          // avoid the root console handler
    logger.setLevel(Level.INFO);
    ConsoleHandler handler = new ConsoleHandler();
    handler.setLevel(Level.INFO);
    handler.setFormatter(new ShortFormatter());
    logger.addHandler(handler);

    logger.log(Level.INFO, "order 42 total 19.99");
    logger.log(Level.FINE, () -> "expensive detail");
}
```

```bash title="Shell"
java Orders.java
```

```text title="Expected output"
INFO order 42 total 19.99
```

The `FINE` message never appears: the logger blocks it before the supplier is called. A custom formatter keeps the example output stable; the default formatter includes dates and source locations that vary by machine.

### 2. Record a custom JFR event

```java title="Trace.java"
import java.nio.file.Path;
import jdk.jfr.Description;
import jdk.jfr.Event;
import jdk.jfr.Label;
import jdk.jfr.Recording;

@Label("Order charged")
@Description("Time spent charging one order")
class OrderCharged extends Event {
    @Label("Order id")
    int orderId;
}

void main() throws Exception {                 // exception handling: m08-01-exceptions
    try (Recording recording = new Recording()) {
        recording.setName("order-demo");
        recording.enable(OrderCharged.class);
        recording.start();

        OrderCharged event = new OrderCharged();
        event.begin();
        event.orderId = 42;
        event.commit();

        recording.stop();
        Path file = Path.of("order.jfr");
        recording.dump(file);
        IO.println("wrote " + file.getFileName());
    }
}
```

```bash title="Shell"
java Trace.java
jfr summary order.jfr
```

```text title="Expected output"
wrote order.jfr

 Version: 2.1
 Chunks: 1

 Event Type              Count
==============================
 OrderCharged                1
```

`begin()` and `commit()` capture a duration as well as the field value. The recording is closed automatically by try-with-resources (covered in `m08-02-try-with-resources`), and `summary` shows that the event was captured.

### 3. Inspect live state with JShell and a thread dump

```bash title="Shell"
jshell
int attempts = 3;
String status = "retrying";
/vars
/exit
```

```text title="Expected output (welcome banner omitted)"
jshell> attempts ==> 3

jshell> status ==> "retrying"

jshell> |    int attempts = 3
|    String status = "retrying"

jshell> |  Goodbye
```

JShell keeps values until `/reset`, which makes it a fast way to test a suspicious expression. For a process that is already running, a thread dump
shows what each thread is doing:

```bash title="Shell"
jcmd 1234 Thread.print
```

```text title="Expected output (excerpt)"
1234:
2026-11-29 10:15:30
Full thread dump OpenJDK 64-Bit Server VM:

"main" #1 prio=5 os_prio=0 tid=0x00007f... nid=0x1234 waiting on condition
   java.lang.Thread.State: WAITING
```

The excerpt is illustrative: real thread ids, timestamps and frames depend on the process. Read the thread name and its `Thread.State` first, then follow the stack frames.

## Gotchas

**Both the logger and the handler filter records.** Setting the logger to `FINE` is not enough if the handler stays at `INFO`. When a message vanishes, check both levels before blaming the formatter.

**The root logger can duplicate output.** By default a named logger also sends records to its parent. Call `setUseParentHandlers(false)` when you add your own handler, as in the example, or the same line appears twice.

**`System.Logger` is a facade, not a second framework.** Its records are routed to a backend, normally `java.util.logging` by default. Do not assume its levels map exactly to JUL levels in every configuration.

**Build expensive messages lazily.** `logger.log(Level.FINE, () -> expensive())` avoids calling `expensive()` when the level is disabled. String concatenation in an argument is evaluated before the call, even if the message is discarded.

**JFR recordings must finish.** Stop and close a `Recording` in all paths, or leave it running only when you deliberately want continuous recording. A dump file is a snapshot, not a live stream.

**A thread dump is a snapshot, not a verdict.** One line showing `WAITING` is normal for a thread with no work. Compare several dumps taken seconds apart and look for a thread that never changes its stack before diagnosing a hang.

## Exercises

### 1. Filter by level

Using the `Orders.java` formatter, add `logger.log(Level.INFO, "started")` and keep the existing `FINE` line. Print only records that pass the filters.

```text title="Expected output"
INFO started
INFO order 42 total 19.99
```

### 2. Print a System.Logger level name

Write `LevelName.java` that prints the name of `System.Logger.Level.WARNING` using `getName()`.

```text title="Expected output"
WARNING
```

### 3. Record one event

Write `OneEvent.java` based on the JFR example: record a single `OrderCharged` event and print `wrote trace.jfr` after dumping to that file name.

```text title="Expected output"
wrote trace.jfr
```

### 4. Inspect with JShell

In JShell, set `int retries = 2;`, then run `/vars`. What line does JShell show
for `retries`?

```text title="Expected output"
|    int retries = 2
```

## Solutions

### 1.

```java title="Orders.java (changed lines)"
logger.log(Level.INFO, "started");
logger.log(Level.INFO, "order 42 total 19.99");
logger.log(Level.FINE, () -> "expensive detail");
```

`INFO` passes both filters. `FINE` is rejected by the logger, so the lambda is never evaluated.

### 2.

```java title="LevelName.java"
void main() {
    IO.println(System.Logger.Level.WARNING.getName());
}
```

`System.Logger.Level` is an enum, and `getName()` is its stable textual name.

### 3.

```java title="OneEvent.java"
import java.nio.file.Path;
import jdk.jfr.Event;
import jdk.jfr.Recording;

class OrderCharged extends Event {
    int orderId;
}

void main() throws Exception {
    try (Recording recording = new Recording()) {
        recording.enable(OrderCharged.class);
        recording.start();
        OrderCharged event = new OrderCharged();
        event.begin();
        event.orderId = 7;
        event.commit();
        recording.stop();
        recording.dump(Path.of("trace.jfr"));
        IO.println("wrote trace.jfr");
    }
}
```

Enabling the event class before `start()` tells JFR to record it. The file name comes from `Path.of`, not from JFR itself.

### 4.

```text title="JShell session"
jshell> int retries = 2;
retries ==> 2

jshell> /vars
|    int retries = 2
```

`/vars` lists current variables with their types and values; `/reset` clears them when the session state becomes confusing.

## References

- [`java.lang.System.Logger`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/System.Logger.html)
- [`java.util.logging.Logger`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/logging/Logger.html)
- [`jdk.jfr.Recording`](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/Recording.html)
- [`jcmd` tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html)
- [`jstack` tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jstack.html)
- [`jdk.jfr.Event`](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/Event.html)
- [`jshell` tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jshell.html)

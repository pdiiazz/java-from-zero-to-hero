---
id: m03-05-datetime
module: m03-text-numbers-time
order: 5
title: Dates, times and time zones
since: java-8
java_version: 25
prerequisites: [m02-02-variables-scope, m03-01-string]
minutes: 30
---

## Why it exists

Dates are surprisingly hard: months have different lengths, time zones change their offsets for daylight saving, and a wall-clock time can be ambiguous or not exist at all. The old `java.util.Date` and `Calendar` classes mixed these concerns and were mutable, which made bugs easy to create.

Java 8 introduced `java.time`, a library built on a few clear ideas:

- **Different questions get different types.** A birthday is a `LocalDate`; a meeting time is a `LocalDateTime`; a timestamp from a server is an `Instant`; a meeting in a particular city is a `ZonedDateTime`.
- **Values are immutable.** Methods such as `plusDays` return a new value; they never change the object you called them on.
- **Zones and formats are explicit.** You choose them instead of inheriting a default from a mutable, shared object.

This topic teaches the types you need for everyday work, how to move between them, and where daylight-saving traps appear.

## Syntax

```java title="Core java.time types"
import java.time.*;

LocalDate date = LocalDate.of(2026, 11, 29);          // no time, no zone
LocalTime time = LocalTime.of(9, 30);                  // no date, no zone
LocalDateTime meeting = LocalDateTime.of(date, time);  // no zone
Instant stamp = Instant.parse("2026-11-29T10:15:30Z"); // machine time, UTC
ZoneId madrid = ZoneId.of("Europe/Madrid");
ZonedDateTime localMeeting = meeting.atZone(madrid);  // date + time + zone
```

Use the smallest type that answers the question. A `LocalDate` cannot be converted to an `Instant` without deciding a time and a zone, because that information is simply not in it.

Two kinds of "difference" exist:

```java title="Duration and Period"
Duration elapsed = Duration.between(time, LocalTime.of(11, 45));
Period until = Period.between(LocalDate.of(2026, 1, 1), date);
```

`Duration` measures time on the timeline (hours, minutes, seconds, nanos). `Period` measures a date-based amount (years, months, days). A month is not a fixed number of seconds, so the two are not interchangeable.

For input and output, use `DateTimeFormatter`:

```java title="Formatting pattern"
DateTimeFormatter f = DateTimeFormatter.ofPattern("dd/MM/uuuu");
String text = f.format(date);                 // "29/11/2026"
LocalDate back = LocalDate.parse("29/11/2026", f);
```

Prefer `uuuu` to `yyyy` in patterns: `yyyy` is year-of-era and needs matching era information, while `uuuu` is the proleptic year. The predefined formatters such as `DateTimeFormatter.ISO_LOCAL_DATE` are even safer when they fit.

## Examples

### 1. Local dates and times are plain values

```java title="Local.java"
import java.time.LocalDate;
import java.time.LocalTime;

void main() {
    LocalDate day = LocalDate.of(2026, 11, 29);
    IO.println("date=" + day);
    IO.println("weekday=" + day.getDayOfWeek());
    IO.println("plus=" + day.plusDays(10));
    IO.println("time=" + LocalTime.of(9, 30));
}
```

```bash title="Shell"
java Local.java
```

```text title="Expected output"
date=2026-11-29
weekday=SUNDAY
plus=2026-12-09
time=09:30
```

`plusDays` returns a new `LocalDate`; `day` is still 29 November. Notice that there is no zone in the output: a `LocalDate` is a calendar date, not a moment in time.

### 2. Move between an instant and a zone

```java title="Zones.java"
import java.time.Instant;
import java.time.LocalDate;
import java.time.LocalTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;

void main() {
    Instant stamp = Instant.parse("2026-11-29T10:15:30Z");
    IO.println("utc=" + stamp);
    IO.println("madrid=" + stamp.atZone(ZoneId.of("Europe/Madrid")));

    ZoneId madrid = ZoneId.of("Europe/Madrid");
    IO.println("winter=" + ZonedDateTime.of(
            LocalDate.of(2026, 1, 15), LocalTime.of(10, 30), madrid));
    IO.println("summer=" + ZonedDateTime.of(
            LocalDate.of(2026, 7, 15), LocalTime.of(10, 30), madrid));
}
```

```bash title="Shell"
java Zones.java
```

```text title="Expected output"
utc=2026-11-29T10:15:30Z
madrid=2026-11-29T11:15:30+01:00[Europe/Madrid]
winter=2026-01-15T10:30+01:00[Europe/Madrid]
summer=2026-07-15T10:30+02:00[Europe/Madrid]
```

The `Z` in an `Instant` means UTC. `atZone` keeps the same moment and shows it with the zone's offset. The two local meetings have the same wall-clock time but different offsets because Madrid observes summer time.

### 3. Measure time, measure dates, and format

```java title="Measure.java"
import java.time.LocalDate;
import java.time.LocalTime;
import java.time.Period;
import java.time.Duration;
import java.time.format.DateTimeFormatter;

void main() {
    Duration work = Duration.between(LocalTime.of(9, 30), LocalTime.of(11, 45));
    Period age = Period.between(LocalDate.of(2026, 1, 1), LocalDate.of(2026, 11, 29));
    DateTimeFormatter f = DateTimeFormatter.ofPattern("dd/MM/uuuu");

    IO.println("duration=" + work);
    IO.println("period=" + age);
    IO.println("formatted=" + f.format(LocalDate.of(2026, 11, 29)));
    IO.println("parsed=" + LocalDate.parse("29/11/2026", f));
}
```

```bash title="Shell"
java Measure.java
```

```text title="Expected output"
duration=PT2H15M
period=P10M28D
formatted=29/11/2026
parsed=2026-11-29
```

`PT2H15M` is the ISO-8601 way of writing "2 hours, 15 minutes"; `P10M28D` means "10 months, 28 days". Standard formats make values unambiguous across languages and systems.

## Gotchas

**`LocalDate` is not a timestamp.** It has no time and no zone, so it cannot tell you an exact instant. Do not use it to record when an event happened; use `Instant` or `ZonedDateTime` for that.

**An `Instant` is always UTC.** Its `toString()` ends in `Z`. Printing it does not show the user's local time; convert with `atZone(ZoneId)` or `ZoneId.systemDefault()` when displaying it.

**`Duration` and `Period` answer different questions.** `Duration.between` needs time information, and `Period.between` works on dates. A `Period` of one month is not a fixed number of hours, so you cannot safely convert one to the other without a date and a zone.

**Daylight saving creates gaps and overlaps.** In Madrid, 29 March 2026 at 02:30 does not exist: clocks jump from 02:00 to 03:00. `ZonedDateTime.of` shifts that input to `03:30+02:00`. In autumn, a wall-clock time can occur twice; use `withEarlierOffsetAtOverlap` or `withLaterOffsetAtOverlap` to pick one deliberately.

**`yyyy` is not `uuuu`.** In a formatter pattern, `yyyy` means year-of-era, which needs an era and can misbehave for dates before the common era. Use `uuuu` for a plain signed year unless you really want year-of-era.

**Avoid `Date`, `Calendar` and `SimpleDateFormat` in new code.** They are mutable and `SimpleDateFormat` is not thread-safe. `java.time` types are immutable and their formatters are safe to share.

**`now()` makes output vary.** Examples and tests should use fixed dates such as `LocalDate.of(2026, 11, 29)`. When code needs "now" but must be testable, pass a `Clock` into it (see `m13-04-testing`).

## Exercises

### 1. Add days to a date

Write `Next.java` that prints `LocalDate.of(2026, 11, 29).plusDays(10)` on its own line.

```text title="Expected output"
2026-12-09
```

### 2. Format and parse the same date

Write `Iso.java` that formats `LocalDate.of(2026, 1, 2)` with the pattern `dd/MM/uuuu`, prints the text, then parses that text back and prints the parsed date.

```text title="Expected output"
02/01/2026
2026-01-02
```

### 3. Convert UTC to a zone

Write `ShowZone.java` that prints `Instant.parse("2026-11-29T10:15:30Z").atZone(ZoneId.of("Europe/Madrid"))`.

```text title="Expected output"
2026-11-29T11:15:30+01:00[Europe/Madrid]
```

## Solutions

### 1.

```java title="Next.java"
import java.time.LocalDate;

void main() {
    IO.println(LocalDate.of(2026, 11, 29).plusDays(10));
}
```

`plusDays` returns a new date; December has 31 days, so adding 10 days to 29 November crosses the month boundary.

### 2.

```java title="Iso.java"
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

void main() {
    DateTimeFormatter f = DateTimeFormatter.ofPattern("dd/MM/uuuu");
    String text = f.format(LocalDate.of(2026, 1, 2));
    IO.println(text);
    IO.println(LocalDate.parse(text, f));
}
```

The formatter is immutable and can be reused for both directions. `uuuu` gives the plain year.

### 3.

```java title="ShowZone.java"
import java.time.Instant;
import java.time.ZoneId;

void main() {
    IO.println(Instant.parse("2026-11-29T10:15:30Z")
            .atZone(ZoneId.of("Europe/Madrid")));
}
```

The moment is unchanged; only its representation changes. Madrid is UTC+1 on 29 November.

## References

- [`java.time.Instant`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Instant.html)
- [`java.time.LocalDate`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/LocalDate.html)
- [`java.time.ZonedDateTime`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/ZonedDateTime.html)
- [`java.time.Duration`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Duration.html)
- [`java.time.Period`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Period.html)
- [`java.time.format.DateTimeFormatter`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html)
- [`java.time.ZoneId`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/ZoneId.html)
- [`java.time.LocalTime`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/LocalTime.html)
- [`java.time.LocalDateTime`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/LocalDateTime.html)
- [`java.time.Clock`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Clock.html)

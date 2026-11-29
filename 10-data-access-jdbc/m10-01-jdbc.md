---
id: m10-01-jdbc
module: m10-data-access-jdbc
order: 1
title: JDBC data access
since: java-1.1
java_version: 25
prerequisites: [m08-01-exceptions, m05-01-generics]
minutes: 30
---

## Why it exists

Programs need data that outlives them: notes, orders, customers. A relational
database keeps such data in tables and is queried with SQL. Java needs one
standard way to send SQL to any database, so the JDK supplies **JDBC** (Java
Database Connectivity): interfaces in `java.sql` implemented by each database's
**driver**.

The core is small: obtain a `Connection`, prepare a `PreparedStatement`, read
rows from a `ResultSet`, and close everything. A **transaction** groups several
statements so they all succeed or all fail together. That is enough for useful
data access — no ORM, framework, or build tool required.

The tiny driver below keeps these examples JDK-only: rows live in a static list
instead of a database file. Real programs use the vendor's driver, but the JDBC
calls you write are identical.

## Syntax

```java title="The four JDBC steps"
import java.sql.*;

Connection c = DriverManager.getConnection(url, user, password);
PreparedStatement ps = c.prepareStatement("SELECT name, qty FROM notes WHERE name LIKE ?");
ps.setString(1, "a%");                 // parameters are numbered from 1
ResultSet rows = ps.executeQuery();    // or executeUpdate() for INSERT/UPDATE
while (rows.next()) {                  // move before reading each row
    System.out.println(rows.getString(1) + " -> " + rows.getInt(2));
}
```

`SQLException` is checked (covered in `m08-01-exceptions`). All three objects
are `AutoCloseable`, so nest **try-with-resources** blocks (covered in
`m08-02-try-with-resources`); they close in reverse order, even on an exception.

```java title="Transaction shape"
c.setAutoCommit(false);
try {
    // one or more executeUpdate() calls
    c.commit();                        // make them all permanent
} catch (SQLException e) {
    c.rollback();                      // undo them all
} finally {
    c.setAutoCommit(true);             // restore normal mode
}
```

The teaching driver uses a reflection proxy (covered in `m05-05-reflection`)
and arrow `switch` (covered in `m02-05-conditionals`) to stay small. Save it as
`MemoryJdbc.java` next to the examples; its internals are not needed to learn
JDBC.

```java title="MemoryJdbc.java"
import java.lang.reflect.*;
import java.sql.*;
import java.util.*;
import java.util.logging.Logger;

// Teaching-only driver: two columns in a static list. Not for real databases.
public final class MemoryJdbc implements Driver {
    static final List<String[]> ROWS = new ArrayList<>();
    static int commits, rollbacks;

    public boolean acceptsURL(String u) { return "jdbc:memory:notes".equals(u); }
    public Connection connect(String u, Properties p) throws SQLException {
        return acceptsURL(u) ? (Connection) proxy(Connection.class, new H()) : null;
    }
    public DriverPropertyInfo[] getPropertyInfo(String u, Properties p) {
        return new DriverPropertyInfo[0];
    }
    public int getMajorVersion() { return 1; }
    public int getMinorVersion() { return 0; }
    public boolean jdbcCompliant() { return false; }
    public Logger getParentLogger() { return Logger.getLogger("memory"); }

    static Object proxy(Class<?> type, H h) {
        return Proxy.newProxyInstance(MemoryJdbc.class.getClassLoader(),
                new Class<?>[] { type }, h);
    }

    static final class H implements InvocationHandler {
        String sql = "";
        Object[] p = new Object[2];
        List<String[]> rows = List.of();
        String pre = "";
        int row = -1;

        public Object invoke(Object o, Method m, Object[] aa) {
            Object[] a = aa == null ? new Object[0] : aa;
            return switch (m.getName()) {
                case "prepareStatement" -> {
                    sql = (String) a[0];
                    yield proxy(PreparedStatement.class, this);
                }
                case "setString", "setInt" -> { p[(Integer) a[0] - 1] = a[1]; yield null; }
                case "executeUpdate" -> {
                    ROWS.add(new String[] { String.valueOf(p[0]), String.valueOf(p[1]) });
                    yield 1;
                }
                case "executeQuery" -> {
                    rows = new ArrayList<>(ROWS);
                    row = -1;
                    pre = sql.contains("LIKE ?") ? String.valueOf(p[0]).replace("%", "") : "";
                    yield proxy(ResultSet.class, this);
                }
                case "next" -> {
                    row++;
                    while (row < rows.size() && !rows.get(row)[0].startsWith(pre)) row++;
                    yield row < rows.size();
                }
                case "getString" -> rows.get(row)[(Integer) a[0] - 1];
                case "getInt" -> Integer.valueOf(rows.get(row)[(Integer) a[0] - 1]);
                case "setAutoCommit", "close" -> null;
                case "commit" -> { commits++; yield null; }
                case "rollback" -> { rollbacks++; ROWS.clear(); yield null; }
                case "toString" -> "MemoryJdbc";
                default -> throw new UnsupportedOperationException(m.getName());
            };
        }
    }
}
```

## Examples

### Insert rows, then query them

Insert two rows, then bind a `LIKE` pattern and read the matches. Each block
closes its own resources.

```java title="FindNotes.java"
import java.sql.*;

public class FindNotes {
    public static void main(String[] args) throws SQLException {
        DriverManager.registerDriver(new MemoryJdbc());
        String url = "jdbc:memory:notes";
        try (Connection c = DriverManager.getConnection(url);
             PreparedStatement ins = c.prepareStatement(
                     "INSERT INTO notes (name, qty) VALUES (?, ?)")) {
            ins.setString(1, "alpha"); ins.setInt(2, 7); ins.executeUpdate();
            ins.setString(1, "beta");  ins.setInt(2, 3); ins.executeUpdate();
        }
        try (Connection c = DriverManager.getConnection(url);
             PreparedStatement q = c.prepareStatement(
                     "SELECT name, qty FROM notes WHERE name LIKE ?")) {
            q.setString(1, "a%");
            try (ResultSet rows = q.executeQuery()) {
                while (rows.next()) {
                    System.out.println(rows.getString(1) + " -> " + rows.getInt(2));
                }
            }
        }
    }
}
```

```bash title="Shell"
java FindNotes.java
```

```text title="Expected output"
alpha -> 7
```

The `?` is bound separately, so the value can never become SQL code.

### Commit a group of changes

With auto-commit off, changes are pending until `commit()`; `rollback()` undoes
them. The driver's counters show which one ran.

```java title="Transfer.java"
import java.sql.*;

public class Transfer {
    public static void main(String[] args) throws SQLException {
        DriverManager.registerDriver(new MemoryJdbc());
        try (Connection c = DriverManager.getConnection("jdbc:memory:notes")) {
            c.setAutoCommit(false);
            try (PreparedStatement ins = c.prepareStatement(
                    "INSERT INTO notes (name, qty) VALUES (?, ?)")) {
                ins.setString(1, "gamma"); ins.setInt(2, 5);
                ins.executeUpdate();
                c.commit();
            } catch (SQLException e) {
                c.rollback();
            }
            System.out.println("commits=" + MemoryJdbc.commits
                    + " rollbacks=" + MemoryJdbc.rollbacks);
        }
    }
}
```

```bash title="Shell"
java Transfer.java
```

```text title="Expected output"
commits=1 rollbacks=0
```

Had the insert thrown, the catch would have rolled back and printed
`commits=0 rollbacks=1`.

## Gotchas

**Never paste user text into SQL.** `"... WHERE name = '" + input + "'"` lets
input change the command. Use `setString(1, input)` instead.

**Close with try-with-resources.** A leaked connection or result set holds
resources. Nested blocks close the result set before the statement and the
statement before the connection.

**Auto-commit is per connection.** Set it off, commit or roll back, then
restore it on that same connection. Never leave a connection in a transaction
before sharing it.

**`next()` comes before the getters.** It initially points before the first
row, and columns are numbered from 1. A SQL `NULL` requires `wasNull()` after
the getter.

**`SQLException` is checked.** Declare or catch it; `getSQLState()` and
`getErrorCode()` help diagnose it. Try-with-resources preserves suppressed
close failures.

**The teaching driver is not a database.** It remembers two columns in memory.
Use a real driver in real programs, keeping the same JDBC pattern.

## Exercises

### 1. Find one name

Write `Prefix.java`: insert `alice` (4) and `bob` (9), then use the query with
`LIKE ?` and the parameter `b%` to print each `name -> qty`.

```bash title="Shell"
java Prefix.java
```

```text title="Expected output"
bob -> 9
```

### 2. Commit two inserts

Write `TwoCommits.java`: with auto-commit off, insert `x` (1) and `y` (2), call
`commit()`, then print the two driver counters.

```bash title="Shell"
java TwoCommits.java
```

```text title="Expected output"
commits=1 rollbacks=0
```

### 3. Roll back and count

Write `Undo.java`: insert `temp` (8) with auto-commit off, call `rollback()`,
then query with `LIKE ?` and parameter `%` (matches every name). Print
`remaining=` followed by the number of rows found.

```bash title="Shell"
java Undo.java
```

```text title="Expected output"
remaining=0
```

## Solutions

### 1.

```java title="Prefix.java"
import java.sql.*;

public class Prefix {
    public static void main(String[] args) throws SQLException {
        DriverManager.registerDriver(new MemoryJdbc());
        String url = "jdbc:memory:notes";
        try (Connection c = DriverManager.getConnection(url);
             PreparedStatement ins = c.prepareStatement(
                     "INSERT INTO notes (name, qty) VALUES (?, ?)")) {
            ins.setString(1, "alice"); ins.setInt(2, 4); ins.executeUpdate();
            ins.setString(1, "bob");   ins.setInt(2, 9); ins.executeUpdate();
        }
        try (Connection c = DriverManager.getConnection(url);
             PreparedStatement q = c.prepareStatement(
                     "SELECT name, qty FROM notes WHERE name LIKE ?")) {
            q.setString(1, "b%");
            try (ResultSet rows = q.executeQuery()) {
                while (rows.next()) {
                    System.out.println(rows.getString(1) + " -> " + rows.getInt(2));
                }
            }
        }
    }
}
```

The bound pattern filters out `alice`; no value is concatenated into SQL.

### 2.

```java title="TwoCommits.java"
import java.sql.*;

public class TwoCommits {
    public static void main(String[] args) throws SQLException {
        DriverManager.registerDriver(new MemoryJdbc());
        try (Connection c = DriverManager.getConnection("jdbc:memory:notes")) {
            c.setAutoCommit(false);
            try (PreparedStatement ins = c.prepareStatement(
                    "INSERT INTO notes (name, qty) VALUES (?, ?)")) {
                ins.setString(1, "x"); ins.setInt(2, 1); ins.executeUpdate();
                ins.setString(1, "y"); ins.setInt(2, 2); ins.executeUpdate();
                c.commit();
            }
            System.out.println("commits=" + MemoryJdbc.commits
                    + " rollbacks=" + MemoryJdbc.rollbacks);
        }
    }
}
```

One `commit()` makes both inserts permanent.

### 3.

```java title="Undo.java"
import java.sql.*;

public class Undo {
    public static void main(String[] args) throws SQLException {
        DriverManager.registerDriver(new MemoryJdbc());
        try (Connection c = DriverManager.getConnection("jdbc:memory:notes")) {
            c.setAutoCommit(false);
            try (PreparedStatement ins = c.prepareStatement(
                    "INSERT INTO notes (name, qty) VALUES (?, ?)")) {
                ins.setString(1, "temp"); ins.setInt(2, 8); ins.executeUpdate();
                c.rollback();
            }
        }
        int count = 0;
        try (Connection c = DriverManager.getConnection("jdbc:memory:notes");
             PreparedStatement q = c.prepareStatement(
                     "SELECT name, qty FROM notes WHERE name LIKE ?")) {
            q.setString(1, "%");
            try (ResultSet rows = q.executeQuery()) {
                while (rows.next()) count++;
            }
        }
        System.out.println("remaining=" + count);
    }
}
```

`rollback()` removes the pending row, so the later query finds none.

## References

- [`java.sql.Connection`](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/Connection.html)
- [`java.sql.DriverManager`](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/DriverManager.html)
- [`java.sql.PreparedStatement`](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/PreparedStatement.html)
- [`java.sql.ResultSet`](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/ResultSet.html)
- [`java.sql.SQLException`](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/SQLException.html)
- [`javax.sql.DataSource`](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/javax/sql/DataSource.html)
- [`java.sql.Statement`](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/Statement.html)

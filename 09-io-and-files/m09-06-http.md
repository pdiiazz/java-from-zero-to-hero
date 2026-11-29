---
id: m09-06-http
module: m09-io-and-files
order: 6
title: HTTP calls with HttpClient
since: java-11
java_version: 25
prerequisites: [m09-02-streams-charsets, m08-01-exceptions]
minutes: 30
---

## Why it exists

Most programs that talk to a web service need to make an HTTP request:
fetch a page, send JSON, or check a status code. Before Java 11, the JDK's
`HttpURLConnection` was awkward and low-level. `java.net.http.HttpClient`,
introduced in Java 11, gives a compact API for building requests, sending them,
and handling responses. It supports HTTP/1.1 and HTTP/2, timeouts, redirects,
and both synchronous and asynchronous calls.

This topic uses only the JDK HTTP APIs — never raw sockets. To keep every
example runnable without internet access, the examples start a small local
`HttpServer` from the JDK's `jdk.httpserver` module. That server is only a
practice fixture; the client code is the same code you would use against a real
service.

## Syntax

Build one reusable client and one request:

```java title="HttpClientShape.java"
HttpClient client = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(5))
        .followRedirects(HttpClient.Redirect.NORMAL)
        .build();
HttpRequest request = HttpRequest.newBuilder(URI.create("https://example.com/"))
        .timeout(Duration.ofSeconds(10))
        .header("Accept", "text/plain")
        .GET()
        .build();
```

`connectTimeout` limits how long the TCP connection may take; the request's
`timeout` limits the whole exchange. Both use `java.time.Duration`.

Send synchronously with `send`, or asynchronously with `sendAsync`:

```java title="SendShape.java"
HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
int status = response.statusCode();
String body = response.body();
CompletableFuture<HttpResponse<String>> future =
        client.sendAsync(request, HttpResponse.BodyHandlers.ofString());
```

`send` blocks the current thread and throws the checked `IOException` and
`InterruptedException` (covered in `m08-01-exceptions`). `sendAsync` returns a
`CompletableFuture` (covered in `m11-04-executors`); `join()` waits and unwraps
the result but wraps failures in `CompletionException`.

To send data, choose a body publisher and usually a method:

```java title="BodyShape.java"
HttpRequest post = HttpRequest.newBuilder(uri)
        .header("Content-Type", "text/plain; charset=UTF-8")
        .POST(HttpRequest.BodyPublishers.ofString("ping", StandardCharsets.UTF_8))
        .build();
```

`BodyPublishers.noBody()` and `BodyPublishers.ofByteArray(...)` cover other
common cases. `BodyHandlers.ofString()` decodes the response using the charset
in `Content-Type`, or UTF-8 when none is given.

## Examples

### 1. A synchronous GET against a local server

`HttpServer.create(new InetSocketAddress(0), 0)` picks a free port. The handler
lambda (covered in `m07-01-lambdas`) writes a short body; the client prints the
status and that body. `server.stop(0)` runs even if the client call fails.

```java title="LocalGet.java"
import com.sun.net.httpserver.HttpServer;
import java.io.OutputStream;
import java.net.*;
import java.net.http.*;
import java.nio.charset.StandardCharsets;
import java.time.Duration;
void main() throws Exception {
    HttpServer server = HttpServer.create(new InetSocketAddress(0), 0);
    server.createContext("/hello", exchange -> {
        byte[] body = "hello from local server".getBytes(StandardCharsets.UTF_8);
        exchange.sendResponseHeaders(200, body.length);
        try (OutputStream out = exchange.getResponseBody()) {
            out.write(body);
        }
    });
    server.start();
    try {
        HttpClient client = HttpClient.newBuilder()
                .connectTimeout(Duration.ofSeconds(5))
                .build();
        HttpRequest request = HttpRequest.newBuilder(
                URI.create("http://localhost:" + server.getAddress().getPort() + "/hello"))
                .timeout(Duration.ofSeconds(5))
                .GET()
                .build();
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        IO.println("status=" + response.statusCode());
        IO.println(response.body());
    } finally {
        server.stop(0);
    }
}
```

```bash title="Shell"
java LocalGet.java
```

```text title="Expected output"
status=200
hello from local server
```

### 2. POST a body and echo it back

The server reads the request body with `readAllBytes()` (covered in
`m09-02-streams-charsets`) and sends it back with a prefix. The client sets
`Content-Type` and uses `BodyPublishers.ofString` with explicit UTF-8.

```java title="LocalPost.java"
import com.sun.net.httpserver.HttpServer;
import java.io.OutputStream;
import java.net.*;
import java.net.http.*;
import java.nio.charset.StandardCharsets;
void main() throws Exception {
    HttpServer server = HttpServer.create(new InetSocketAddress(0), 0);
    server.createContext("/echo", exchange -> {
        String text = new String(exchange.getRequestBody().readAllBytes(), StandardCharsets.UTF_8);
        byte[] body = ("echo: " + text).getBytes(StandardCharsets.UTF_8);
        exchange.getResponseHeaders().set("Content-Type", "text/plain; charset=UTF-8");
        exchange.sendResponseHeaders(201, body.length);
        try (OutputStream out = exchange.getResponseBody()) {
            out.write(body);
        }
    });
    server.start();
    try {
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder(
                URI.create("http://localhost:" + server.getAddress().getPort() + "/echo"))
                .header("Content-Type", "text/plain; charset=UTF-8")
                .POST(HttpRequest.BodyPublishers.ofString("ping", StandardCharsets.UTF_8))
                .build();
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        IO.println("status=" + response.statusCode());
        IO.println(response.body());
    } finally {
        server.stop(0);
    }
}
```

```bash title="Shell"
java LocalPost.java
```

```text title="Expected output"
status=201
echo: ping
```

## Gotchas

**`send` blocks; `sendAsync` does not.** Never call `send` on a UI thread or a
request-handling thread that must stay responsive. With `sendAsync`, remember
that `join()` blocks again, and that it wraps failures in `CompletionException`.

**A 404 is still a successful `send`.** `BodyHandlers.ofString()` returns a
response for every HTTP status. Check `response.statusCode()` before trusting
the body; otherwise an error page can be parsed as if it were data.

**The two timeouts are different.** `HttpClient.connectTimeout` covers only
establishing the connection. `HttpRequest.timeout` covers the whole request and
response. Set both when talking to an unreliable service.

**Set `Content-Type` for request bodies.** `BodyPublishers.ofString(...)` does
not invent the right media type for your data. Send `application/json` for JSON
and include the charset when text is involved.

**Reuse the client.** An `HttpClient` is immutable and designed to be shared;
creating one per request wastes sockets and thread-pool resources. Configure it
once, then build many requests from it.

**This is not raw sockets or a WebSocket server.** `HttpClient` speaks HTTP for
you. The JDK also has a `java.net.http.WebSocket` client for WebSocket
sessions, but it is a separate API and is not used here. The local `HttpServer`
in these examples is only a test fixture.

## Exercises

### 1. GET from a local handler

Write `GetOk.java`. Start a local `HttpServer` on a free port whose `/ok`
handler returns body `ok` with status 200. Use `HttpClient` to GET that URL,
then print `status=200` from `response.statusCode()` and `ok` from
`response.body()`. Stop the server in a `finally` block.

```text title="Expected output"
status=200
ok
```

### 2. POST and echo

Write `PostEcho.java`. Start a local server whose `/echo` handler reads the
request body as UTF-8 and returns `echo: ` plus that text. Send a POST with body
`ping` and header `Content-Type: text/plain; charset=UTF-8`, then print the
response body.

```text title="Expected output"
echo: ping
```

### 3. Print an error response

Write `NotFound.java`. Start a local server whose `/missing` handler returns
status 404 with body `missing`. Send a GET to that path and print
`status=404` and `body=missing` on separate lines, proving that a non-2xx
response still arrives as an `HttpResponse`.

```text title="Expected output"
status=404
body=missing
```

## Solutions

### 1.

```java title="GetOk.java"
import com.sun.net.httpserver.HttpServer;
import java.io.OutputStream;
import java.net.*;
import java.net.http.*;
import java.nio.charset.StandardCharsets;
void main() throws Exception {
    HttpServer server = HttpServer.create(new InetSocketAddress(0), 0);
    server.createContext("/ok", exchange -> {
        byte[] body = "ok".getBytes(StandardCharsets.UTF_8);
        exchange.sendResponseHeaders(200, body.length);
        try (OutputStream out = exchange.getResponseBody()) {
            out.write(body);
        }
    });
    server.start();
    try {
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder(
                URI.create("http://localhost:" + server.getAddress().getPort() + "/ok")).build();
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        IO.println("status=" + response.statusCode());
        IO.println(response.body());
    } finally {
        server.stop(0);
    }
}
```

Port `0` lets the operating system choose an unused port, which the URI reads
back from the server.

### 2.

```java title="PostEcho.java"
import com.sun.net.httpserver.HttpServer;
import java.io.OutputStream;
import java.net.*;
import java.net.http.*;
import java.nio.charset.StandardCharsets;
void main() throws Exception {
    HttpServer server = HttpServer.create(new InetSocketAddress(0), 0);
    server.createContext("/echo", exchange -> {
        String text = new String(exchange.getRequestBody().readAllBytes(), StandardCharsets.UTF_8);
        byte[] body = ("echo: " + text).getBytes(StandardCharsets.UTF_8);
        exchange.sendResponseHeaders(200, body.length);
        try (OutputStream out = exchange.getResponseBody()) {
            out.write(body);
        }
    });
    server.start();
    try {
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder(
                URI.create("http://localhost:" + server.getAddress().getPort() + "/echo"))
                .header("Content-Type", "text/plain; charset=UTF-8")
                .POST(HttpRequest.BodyPublishers.ofString("ping", StandardCharsets.UTF_8))
                .build();
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        IO.println(response.body());
    } finally {
        server.stop(0);
    }
}
```

The server decodes the exact bytes published by the client, using UTF-8 on
both sides.

### 3.

```java title="NotFound.java"
import com.sun.net.httpserver.HttpServer;
import java.io.OutputStream;
import java.net.*;
import java.net.http.*;
import java.nio.charset.StandardCharsets;
void main() throws Exception {
    HttpServer server = HttpServer.create(new InetSocketAddress(0), 0);
    server.createContext("/missing", exchange -> {
        byte[] body = "missing".getBytes(StandardCharsets.UTF_8);
        exchange.sendResponseHeaders(404, body.length);
        try (OutputStream out = exchange.getResponseBody()) {
            out.write(body);
        }
    });
    server.start();
    try {
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder(
                URI.create("http://localhost:" + server.getAddress().getPort() + "/missing")).build();
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        IO.println("status=" + response.statusCode());
        IO.println("body=" + response.body());
    } finally {
        server.stop(0);
    }
}
```

`send` only throws for transport failures. An HTTP 404 is delivered as a normal
response whose status code you must inspect.

## References

- [`java.net.http.HttpClient`](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpClient.html)
- [`java.net.http.HttpRequest`](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpRequest.html)
- [`java.net.http.HttpRequest.BodyPublishers`](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpRequest.BodyPublishers.html)
- [`java.net.http.HttpResponse`](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpResponse.html)
- [`java.net.http.HttpResponse.BodyHandlers`](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpResponse.BodyHandlers.html)
- [`java.net.http.WebSocket`](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/WebSocket.html)
- [`java.net.URI`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/URI.html)
- [`java.time.Duration`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Duration.html)
- [`com.sun.net.httpserver.HttpServer`](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.httpserver/com/sun/net/httpserver/HttpServer.html)
- [JEP 321 — HTTP Client (Standard)](https://openjdk.org/jeps/321)

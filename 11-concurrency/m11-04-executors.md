---
id: m11-04-executors
module: m11-concurrency
order: 4
title: Executors and futures
since: java-5
java_version: 25
prerequisites: [m11-01-threads, m11-03-synchronization]
minutes: 30
---

## Why it exists

Starting a thread for every small job is expensive and hard to manage: who
joins them, who limits their number, who stops them? An **executor** separates
the *task* from the *thread that runs it*. You submit tasks to an
`ExecutorService`, it reuses a pool of threads, and it returns a `Future` you
can use to collect a result.

This is the everyday concurrency tool. It also gives a clear lifecycle:
accept work, stop accepting new work, finish what was accepted, and terminate.
Getting that sequence right matters more than picking a pool factory.

## Syntax

```java title="ExecutorService essentials"
import java.util.concurrent.*;

ExecutorService pool = Executors.newFixedThreadPool(3);
Future<Integer> result = pool.submit(() -> 6 * 7);   // Callable<T>
int value = result.get();                            // blocks until done
result.cancel(true);                                 // a request, not a kill
```

`submit` accepts a `Runnable` (no result) or a `Callable<T>` (a result, lambda
covered in `m07-01-lambdas`). `Future.get()` blocks, throws
`ExecutionException` if the task failed, and throws `InterruptedException` if
the waiting thread is interrupted. `invokeAll` submits a collection at once
and returns futures in the same order.

Common factories:

```java title="Pool factories"
Executors.newFixedThreadPool(3);          // at most three platform threads
Executors.newSingleThreadExecutor();      // one thread, tasks in order
Executors.newCachedThreadPool();          // grows, reuses idle threads
Executors.newVirtualThreadPerTaskExecutor();  // Java 21+, see m11-05-virtual-threads
```

For a bounded queue and explicit control, construct a `ThreadPoolExecutor`
directly. A fixed pool with an unbounded queue can grow without limit if
tasks arrive faster than they finish.

### Lifecycle, in order

```java title="Shutdown sequence"
pool.shutdown();                          // no new tasks; queued tasks continue
if (!pool.awaitTermination(5, TimeUnit.SECONDS)) {
    pool.shutdownNow();                   // interrupt tasks still running
    pool.awaitTermination(5, TimeUnit.SECONDS);
}
```

`shutdown()` does **not** wait. `awaitTermination(timeout, unit)` waits and
returns `false` on timeout. `shutdownNow()` tries to interrupt running tasks
and returns the tasks that never started; tasks must honor interruption.

Since Java 19, `ExecutorService` extends `AutoCloseable`: `close()` is
equivalent to `shutdown()` followed by waiting for termination. A
try-with-resources pool (covered in `m08-02-try-with-resources`) therefore
waits for its tasks before the block ends.

`CompletableFuture` adds a callback style:

```java title="CompletableFuture chain"
CompletableFuture.supplyAsync(() -> 6)
        .thenApply(n -> n * 7)
        .thenAccept(System.out::println);   // prints 42 on a pool thread
```

`supplyAsync` uses the common `ForkJoinPool` unless you pass an executor.
`System.out::println` is a method reference (covered in `m07-01-lambdas`).
`join()` waits for the result without a checked exception; `get()` declares
one.

## Examples

### Collect results with futures

Three tasks are submitted in order; the futures are read in the same order, so
the printout is predictable even though the tasks may run in a different
order. The try-with-resources block waits for all tasks to finish.

```java title="Squares.java"
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class Squares {
    public static void main(String[] args) throws Exception {
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            List<Future<Integer>> results = new ArrayList<>();
            for (int n = 1; n <= 3; n++) {
                int value = n;
                results.add(pool.submit(() -> value * value));
            }
            for (Future<Integer> future : results) {
                System.out.println(future.get());
            }
        }
    }
}
```

```bash title="Shell"
java Squares.java
```

```text title="Expected output"
1
4
9
```

### Shut a pool down explicitly

`shutdown()` rejects new submissions but lets the queued task run.
`awaitTermination` returns `true` once the pool has terminated.

```java title="Lifecycle.java"
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.RejectedExecutionException;
import java.util.concurrent.TimeUnit;

public class Lifecycle {
    public static void main(String[] args) throws InterruptedException {
        ExecutorService pool = Executors.newSingleThreadExecutor();
        pool.submit(() -> System.out.println("task done"));
        pool.shutdown();
        boolean stopped = pool.awaitTermination(1, TimeUnit.SECONDS);
        System.out.println("terminated=" + stopped);
        try {
            pool.submit(() -> { });
        } catch (RejectedExecutionException e) {
            System.out.println("rejected");
        }
    }
}
```

```bash title="Shell"
java Lifecycle.java
```

```text title="Expected output"
task done
terminated=true
rejected
```

### Chain asynchronous work

`thenApply` makes the second step run when the first result is ready; `join()`
waits for the whole chain.

```java title="Chained.java"
import java.util.concurrent.CompletableFuture;

public class Chained {
    public static void main(String[] args) {
        int answer = CompletableFuture.supplyAsync(() -> 6)
                .thenApply(n -> n * 7)
                .join();
        System.out.println("answer=" + answer);
    }
}
```

```bash title="Shell"
java Chained.java
```

```text title="Expected output"
answer=42
```

## Gotchas

**A pool that is never shut down can keep the JVM alive.** Platform-thread
pools use non-daemon threads. Use try-with-resources, or call `shutdown()` and
wait with `awaitTermination`.

**`Future.get()` blocks and wraps failures.** A task exception arrives as
`ExecutionException`; inspect `getCause()` to find the original. Passing no
timeout can wait forever.

**`shutdown()`, `shutdownNow()` and `close()` are different.** `shutdown()`
only stops new work; `close()` also waits; `shutdownNow()` interrupts running
tasks. A `false` from `awaitTermination` means the timeout expired, not that
everything stopped.

**`cancel(true)` is a request.** It sets the interrupt flag only if the task is
running; the task code must check that flag, as shown in `m11-01-threads`.

**Executors do not remove the need for synchronization.** Two tasks writing the
same `ArrayList` still corrupt it. Protect shared state as taught in
`m11-03-synchronization`, or collect results in thread-safe futures.

**The common `ForkJoinPool` is sized for CPU work.** Blocking I/O in
`supplyAsync` without a custom executor can starve unrelated tasks; use an
explicit executor or virtual threads (`m11-05-virtual-threads`).

## Exercises

### 1. Multiply with tasks

Write `TimesTen.java` using a two-thread pool. Submit two callables returning
`n * 10` for `n = 1, 2`, read the futures in order, and print each result.

```bash title="Shell"
java TimesTen.java
```

```text title="Expected output"
10
20
```

### 2. Observe a shutdown

Write `OneJob.java`: submit a task printing `job`, call `shutdown()`, await
termination, print `stopped=true`, then attempt another submit inside a
`try` and print `rejected` when `RejectedExecutionException` is caught.

```bash title="Shell"
java OneJob.java
```

```text title="Expected output"
job
stopped=true
rejected
```

### 3. Complete a chain

Write `AddChain.java`: use `CompletableFuture.supplyAsync(() -> 3)`,
`thenApply(n -> n + 4)`, and `join()` to print `sum=7`.

```bash title="Shell"
java AddChain.java
```

```text title="Expected output"
sum=7
```

## Solutions

### 1.

```java title="TimesTen.java"
import java.util.concurrent.*;

public class TimesTen {
    public static void main(String[] args) throws Exception {
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            Future<Integer> a = pool.submit(() -> 1 * 10);
            Future<Integer> b = pool.submit(() -> 2 * 10);
            System.out.println(a.get());
            System.out.println(b.get());
        }
    }
}
```

Reading futures in submission order makes the output stable; the tasks may run
in any order.

### 2.

```java title="OneJob.java"
import java.util.concurrent.*;

public class OneJob {
    public static void main(String[] args) throws InterruptedException {
        ExecutorService pool = Executors.newSingleThreadExecutor();
        pool.submit(() -> System.out.println("job"));
        pool.shutdown();
        if (pool.awaitTermination(1, TimeUnit.SECONDS)) {
            System.out.println("stopped=true");
        }
        try {
            pool.submit(() -> { });
        } catch (RejectedExecutionException e) {
            System.out.println("rejected");
        }
    }
}
```

After `shutdown()`, submission throws `RejectedExecutionException`; the first
task still ran to completion.

### 3.

```java title="AddChain.java"
import java.util.concurrent.CompletableFuture;

public class AddChain {
    public static void main(String[] args) {
        int sum = CompletableFuture.supplyAsync(() -> 3)
                .thenApply(n -> n + 4)
                .join();
        System.out.println("sum=" + sum);
    }
}
```

`thenApply` receives the first stage's result; `join()` waits for the chain.

## References

- [`java.util.concurrent.ExecutorService`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html)
- [`java.util.concurrent.Executors`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Executors.html)
- [`java.util.concurrent.Future`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Future.html)
- [`java.util.concurrent.CompletableFuture`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
- [`java.util.concurrent.ForkJoinPool`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinPool.html)
- [`java.util.concurrent.ThreadPoolExecutor`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)

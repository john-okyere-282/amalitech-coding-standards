# §5 Concurrency (pp.12-13)

> Back to [Official reference](../README.md) · Previous: [§4](../s04-functions/README.md) · Next: [§6 Error handling](../s06-error-handling/README.md)

**PDF pages:** 12-13

🏢 **Changed in this edition (p.12):** "Concurrency is one of the hardest areas of software to get right. Changed in this edition: the 2022 section covered JavaScript promises; the guidance below is for Java." This change needs sign-off (p.3).

## 5.1 Use an executor, not raw threads (p.12)

🏢 "Creating threads by hand gives you no limit on how many run and no clean way to stop them. Submit tasks to an ExecutorService, and close it when you are done. On Java 21, virtual threads make an executor per task cheap for work that waits on I/O."

BAD:

```java
// not compiled: PDF example (p.12), Thumbnails omitted
class ThumbnailJob {
    void process(List<Path> images) {
        for (Path image : images) {
            new Thread(() -> Thumbnails.create(image)).start();
        }
    }
}
```

GOOD:

```java
// not compiled: PDF example (p.12), Thumbnails omitted
class ThumbnailJob {
    void process(List<Path> images) {
        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            images.forEach(image -> executor.submit(() -> Thumbnails.create(image)));
        }
    }
}
```

## 5.2 Compose asynchronous work, and do not lose its failures (p.12)

🏢 "When steps depend on each other, compose them with CompletableFuture rather than nesting callbacks, and always say what happens when a step fails."

BAD:

```java
// not compiled: PDF example (p.12), http and files omitted
class ArticleArchiver {
    void archive(URI articleUri, Path target) {
        CompletableFuture.supplyAsync(() -> http.download(articleUri))
                .thenAccept(body -> files.write(target, body));
    }
}
```

GOOD:

```java
// not compiled: PDF example (p.12), http, files and alerts omitted
class ArticleArchiver {
    CompletableFuture<Void> archive(URI articleUri, Path target) {
        return CompletableFuture.supplyAsync(() -> http.download(articleUri))
                .thenAccept(body -> files.write(target, body))
                .exceptionally(failure -> {
                    alerts.report("Could not archive " + articleUri, failure);
                    throw new CompletionException(failure);
                });
    }
}
```

🏢 (p.12) "The bad example returns nothing, so the caller cannot wait for the result, and a failed download disappears. The good example returns the future, reports the failure and keeps it failed, so the caller can react."

## 5.3 Share as little mutable state as possible (p.13)

🏢 "Most concurrency bugs come from two threads changing the same object. Prefer immutable objects (records, final fields) for data passed between threads. When state must be shared, use the java.util.concurrent types (ConcurrentHashMap, AtomicInteger) rather than writing your own locking."

BAD:

```java
// not compiled: PDF example (p.13)
class VisitCounter {
    private int visits;

    void recordVisit() {
        visits++; // not atomic: two threads can lose an update
    }
}
```

GOOD:

```java
// not compiled: PDF example (p.13)
class VisitCounter {
    private final AtomicInteger visits = new AtomicInteger();

    void recordVisit() {
        visits.incrementAndGet();
    }
}
```

## Rules summary

| ID | Rule | Page |
|----|------|------|
| R5.1 | Use an `ExecutorService`, not raw threads. Close it when done. On Java 21, a virtual-thread executor is cheap for I/O-bound work. | p.12 |
| R5.2 | Compose dependent async steps with `CompletableFuture`, not nested callbacks. | p.12 |
| R5.2a | Always say what happens when a step fails. Return the future so the caller can wait and react. | p.12 |
| R5.3 | Share as little mutable state as possible. Prefer immutable data (records, `final` fields) between threads. | p.13 |
| R5.3a | When state must be shared, use `java.util.concurrent` types, not hand-written locking. | p.13 |

## Related

- Failed async work is also covered by [§6.2](../s06-error-handling/README.md#62-do-not-ignore-failed-asynchronous-work-p15).

## Where this is explained in the repository

- [04 Java standards: concurrency summary](../../04-java-coding-standards/README.md#concurrency-summary-official-5-pp1213) (compiled version of §5.1)
- [04 Null handling and immutability](../../04-java-coding-standards/null-handling-immutability/README.md) (immutability, §5.3)
- [08 Errors, dependencies, reliability, performance](../../08-security-and-reliability/errors-dependencies-reliability-performance/README.md) (reliability use of §5)
- [04 Exception handling and logging](../../04-java-coding-standards/exception-handling-logging/README.md) (failed async work)

---

Back: [§4](../s04-functions/README.md) · Next: [§6 Error handling](../s06-error-handling/README.md)
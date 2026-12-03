# Errors, Dependencies, Reliability and Performance

> Back to [Security and reliability](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

This page mixes official rules with industry practice. Each item carries its label.

## 1. Errors that are safe and useful

### Official base (§6, pp.14-16)

🏢 **Official Amalitech (§6, p.14):** "Thrown exceptions are a good thing. They tell you the runtime has detected that something went wrong, stop the current operation, and carry a stack trace that shows where."

| Rule | Source |
|------|--------|
| Do not ignore caught exceptions. Catch only where you can do something useful, otherwise let it travel upwards | 🏢 §6.1, p.14 |
| Logging and carrying on is not handling | 🏢 §6.1, p.14 |
| Do not ignore failed asynchronous work (`CompletableFuture`) | 🏢 §6.2, p.15 |
| Add context when you rethrow, keep the original as the cause, never `RuntimeException("Error")` | 🏢 §6.3, p.15 |

Full text with examples: [section 11, §6](../../11-official-amalitech-reference/s06-error-handling/README.md). Java chapter: [Exception handling and logging](../../04-java-coding-standards/exception-handling-logging/README.md). Worked review: [Swallowed exceptions](../../09-practical-code-reviews/02-swallowed-exceptions/README.md).

### Security additions (✅ industry practice)

- ✅ **Two audiences, two messages.** The log gets the full exception, the cause and the context. The client gets a short, safe message and a correlation id.
- ✅ **Never send stack traces, SQL text, file paths or class names to clients.** They help attackers.
- ✅ **Fail closed.** If an authorisation check throws, deny access. Never treat "could not check" as "allowed".
- ✅ Translate exceptions at the boundary (controller or exception handler) in one place, so internal types never leak.

```java
import java.util.UUID;

record ErrorResponse(int status, String message, String correlationId) {}

class BookingNotFoundException extends RuntimeException {
    BookingNotFoundException(String bookingId) {
        super("Booking " + bookingId + " not found");
    }
}

class ErrorMapper {

    ErrorResponse toResponse(RuntimeException failure) {
        String correlationId = UUID.randomUUID().toString();
        if (failure instanceof BookingNotFoundException) {
            return new ErrorResponse(404, "Booking not found", correlationId);
        }
        if (failure instanceof IllegalArgumentException) {
            return new ErrorResponse(400, "The request was not valid", correlationId);
        }
        // Log the full failure here, with correlationId, then send nothing internal:
        return new ErrorResponse(500, "Something went wrong", correlationId);
    }
}
```

In Spring, this belongs in a `@RestControllerAdvice` class. The principle is the same.

> The `instanceof` chain above is short and sits at one boundary. If the list of exception types keeps growing, a map from exception type to status follows 🏢 OCP (§12.2, p.29); see [OCP](../../02-solid-principles/ocp/README.md).

## 2. Dependency management and supply chain

✅ Industry practice. The PDF has nothing on dependencies. The official links are 🏢 YAGNI (§2.2, p.5: do not add functionality until it is needed) and 🏢 DIP (§12.5, p.31: depend on abstractions, so a library can be swapped).

| Practice | Why |
|----------|-----|
| Add a dependency only when you need it | Each library is code you must trust and update (YAGNI) |
| Pin versions. Use Maven `dependencyManagement` or a Gradle version catalog | Repeatable builds |
| Do not use `LATEST` or open-ended ranges | A new release can break or compromise you |
| Run a vulnerability scan in CI (OWASP Dependency-Check, `mvn dependency:tree`, GitHub Dependabot, Snyk) | Known CVEs are found for you |
| Update regularly, in small steps | A big jump after two years is a project |
| Check licence, maintenance activity, and download source | Abandoned or typosquatted packages are a real attack |
| Commit lock files or use dependency verification | Detects tampered artifacts |
| Wrap third-party APIs behind your own interface | Easier to replace and to test (DIP) |
| Remove unused dependencies | Smaller attack surface |
| Keep the JDK on a supported release | Security patches |

```bash
mvn dependency:tree
mvn org.owasp:dependency-check-maven:check
```

## 3. Reliability

Reliability means the system keeps working, or fails in a controlled way, when things go wrong. Networks time out, databases restart and users send nonsense.

### 3.1 Always set timeouts

✅ A call with no timeout can hang a thread forever, then all threads. Set a connect timeout and a request timeout on every outbound call.

```java
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;

class RateClient {
    private static final Duration CONNECT_TIMEOUT = Duration.ofSeconds(2);
    private static final Duration REQUEST_TIMEOUT = Duration.ofSeconds(5);

    private final HttpClient client = HttpClient.newBuilder()
            .connectTimeout(CONNECT_TIMEOUT)
            .build();

    String fetch(URI uri) throws IOException, InterruptedException {
        HttpRequest request = HttpRequest.newBuilder(uri).timeout(REQUEST_TIMEOUT).GET().build();
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        if (response.statusCode() != 200) {
            throw new IOException("Rate service returned " + response.statusCode() + " for " + uri);
        }
        return response.body();
    }
}
```

🏢 The timeouts are named constants (§3.4, p.6) with a unit in the type (`Duration`), the same technique the PDF uses for `SESSION_TIMEOUT` (p.7).

### 3.2 Retry carefully

- ✅ Retry only **transient** failures (timeouts, 503), never validation errors (400).
- ✅ Retry only **idempotent** operations, or add an idempotency key so a repeated payment is not charged twice.
- ✅ Limit attempts and use **exponential backoff with jitter**, so many clients do not retry in lock-step.
- ✅ After the last attempt, **fail loudly**. This follows 🏢 §6.1 (p.14): do not carry on as if it succeeded.
- ✅ Preserve interruption: if you catch `InterruptedException`, call `Thread.currentThread().interrupt()` or rethrow.

```java
import java.time.Duration;
import java.util.concurrent.Callable;
import java.util.concurrent.ThreadLocalRandom;

class RetryingCall {
    private static final int MAX_ATTEMPTS = 3;
    private static final Duration BASE_DELAY = Duration.ofMillis(200);

    <T> T run(Callable<T> action) throws Exception {
        Exception lastFailure = null;
        for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
            try {
                return action.call();
            } catch (java.io.IOException e) {
                lastFailure = e;
                pauseBeforeRetry(attempt);
            }
        }
        throw new IllegalStateException("Gave up after " + MAX_ATTEMPTS + " attempts", lastFailure);
    }

    private void pauseBeforeRetry(int attempt) throws InterruptedException {
        long backoffMillis = BASE_DELAY.toMillis() * (1L << (attempt - 1));
        long jitterMillis = ThreadLocalRandom.current().nextLong(backoffMillis / 2 + 1);
        Thread.sleep(backoffMillis + jitterMillis);
    }
}
```

The final exception wraps the last failure with context, matching 🏢 §6.3 (p.15).

### 3.3 Release resources

✅ Use try-with-resources for anything `AutoCloseable` (streams, connections, statements). 🏢 The PDF's own example closes its `ExecutorService` this way (§5.1, p.12).

### 3.4 Concurrency (official §5)

🏢 **Official (§5, pp.12-13)**, the rules that most affect reliability:

| Rule | Why it matters for reliability |
|------|--------------------------------|
| Use an executor, not raw threads (§5.1, p.12) | Bounds how many threads run, and gives a clean shutdown |
| Compose async work and do not lose its failures (§5.2, p.12) | A silent failed download is a data gap nobody sees |
| Share as little mutable state as possible (§5.3, p.13) | Lost updates and races only appear under load |

Prefer immutable data between threads, and `java.util.concurrent` types for shared state. Official text and examples: [section 11, §5](../../11-official-amalitech-reference/s05-concurrency/README.md) and the [concurrency summary](../../04-java-coding-standards/README.md#concurrency-summary-official-5-pp1213).

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

class VisitStatistics {
    private final ConcurrentHashMap<String, AtomicInteger> visitsByPage = new ConcurrentHashMap<>();

    void recordVisit(String page) {
        visitsByPage.computeIfAbsent(page, ignored -> new AtomicInteger()).incrementAndGet();
    }

    int visitsTo(String page) {
        AtomicInteger visits = visitsByPage.get(page);
        return visits == null ? 0 : visits.get();
    }
}
```

### 3.5 Other reliability habits

- ✅ **Validate configuration at startup** and fail fast.
- ✅ **Health checks** for liveness and readiness (Spring Boot Actuator).
- ✅ **Idempotent consumers** for queues: a message may arrive twice.
- ✅ **Transactions** around operations that must succeed or fail together.
- ✅ **Graceful shutdown**: finish in-flight work, close executors.
- ✅ **Backups and restore drills.** An untested backup is a hope.
- ✅ **Immutable data** reduces surprises (🏢 §8, p.21; §5.3, p.13).

## 4. Performance

### Principles

- ✅ **Measure first.** Profile (JFR, VisualVM, async-profiler) before optimising. Most slowness sits in a few places, and they are rarely the ones you guess.
- ✅ **Choose the right algorithm and data structure before micro-tuning.** Going from O(n²) to O(n) beats any trick.
- 🏢 **KISS (§2.2, p.5) and readability over conciseness (§2.2, p.5):** clear code first. Optimise only where measurement shows a problem. Record why in a comment, because that is the "why" the code cannot express (§10.1, p.24).
- ✅ Set a performance budget (for example "95% of requests under 300 ms") so "fast enough" has a number.

### Common Java wins

| Problem | Fix |
|---------|-----|
| N+1 queries: one query per row in a loop | One query with a join, `IN (...)`, or JPA fetch join / batch size |
| Loading a whole table to filter in Java | Filter in SQL; add an index for the filter column |
| `String +=` in a loop | `StringBuilder`, or `String.join` / `Collectors.joining` |
| `list.contains` in a loop on a big list | Use a `HashSet` |
| Recompiling `Pattern` on every call | Make it a `static final` field |
| Boxing in hot loops | Primitive streams (`IntStream`) or primitive arrays |
| Unbounded caches | Bounded cache with eviction (Caffeine) |
| Unbounded queries | Pagination with a maximum page size |
| Blocking I/O on a few platform threads | Virtual threads on Java 21 (🏢 §5.1, p.12) |
| Reading large files fully into memory | Stream the file |

### Example: N+1 and set lookups

```java
import java.util.List;
import java.util.Set;
import java.util.stream.Collectors;

record Seat(String id, boolean taken) {}

class SeatReport {

    // BAD: O(n * m). Each seat scans the whole list of reserved ids.
    long countReservedSlow(List<Seat> seats, List<String> reservedIds) {
        long count = 0;
        for (Seat seat : seats) {
            if (reservedIds.contains(seat.id())) {
                count++;
            }
        }
        return count;
    }

    // GOOD: O(n + m). The set lookup is constant time.
    long countReserved(List<Seat> seats, List<String> reservedIds) {
        Set<String> reserved = Set.copyOf(reservedIds);
        return seats.stream().filter(seat -> reserved.contains(seat.id())).count();
    }

    String describe(List<Seat> seats) {
        return seats.stream().map(Seat::id).collect(Collectors.joining(", "));
    }
}
```

### Performance and the standard

- ✅ Do not give up readability for a gain you have not measured.
- 🏢 If a performance workaround makes code unusual, explain the reason in a comment (§10.1, p.24: comment the "why" for a non-obvious decision or workaround).
- 🏢 Performance changes need tests too, and coverage with real assertions (§9, p.22).
- ✅ Caching adds a new kind of bug (stale data). Decide the invalidation rule before you add a cache.

## Common mistakes

- ✅ Returning exception messages to the client.
- ✅ No timeout on an outbound call.
- ✅ Retrying a non-idempotent call.
- ✅ Catching `InterruptedException` and ignoring it.
- ✅ Optimising without a profile.
- ✅ Dependencies at `LATEST`, and never updating them.
- ✅ Raw `new Thread(...)` in production code (🏢 §5.1, p.12).

## Exercises

1. Which outbound calls in your project have no timeout? Add them.
2. Write the error response a user should see when the database is down, and the log line the on-call engineer should see.
3. Run a dependency scan on a project. Which finding is most urgent, and why?
4. Find a loop that calls a database or HTTP service per element. Rewrite it with a batch call.
5. Why must a retry have a limit, and why does the last failure need to be thrown?

---

Back: [Passwords, secrets, logging](../passwords-secrets-logging/README.md) · Next: [09 Practical code reviews](../../09-practical-code-reviews/README.md)

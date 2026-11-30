# Exception Handling and Logging

> Back to [Java standards](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official rules (§6, pp.14–16)

🏢 **Official Amalitech (§6, p.14):** "Thrown exceptions are a good thing. They tell you the runtime has detected that something went wrong, stop the current operation, and carry a stack trace that shows where."

| Rule | Source |
|------|--------|
| Do not ignore caught exceptions | 🏢 §6.1, p.14 |
| Logging an error and carrying on is not much better: the log line is easily lost, and the program continues as if the operation had succeeded | 🏢 §6.1, p.14 ("Changed in this edition") |
| Catch an exception only where you can do something useful with it. Otherwise, let it travel to a level that can. | 🏢 §6.1, p.14 |
| Do not ignore failed asynchronous work: return the future or handle the failure explicitly | 🏢 §6.2, p.15 |
| When you rethrow, keep the original as the cause and add what you were trying to do | 🏢 §6.3, p.15 |
| Never replace a specific exception with a generic `RuntimeException("Error")` | 🏢 §6.3, p.15 |

## 6.1 Do not ignore caught exceptions

### BAD (1): swallowed

```java
interface Bookings { void cancel(String id) throws BookingException; }

class BookingException extends Exception {}

class TicketServiceSwallow {
    private final Bookings bookings;

    TicketServiceSwallow(Bookings bookings) {
        this.bookings = bookings;
    }

    void cancel(String bookingId) {
        try {
            bookings.cancel(bookingId);
        } catch (BookingException e) {
            // ignore
        }
    }
}
```

### BAD (2): logged and carried on

```java
interface Bookings { void cancel(String id) throws BookingException; }

class BookingException extends Exception {}

class TicketServiceLogOnly {
    private final Bookings bookings;

    TicketServiceLogOnly(Bookings bookings) {
        this.bookings = bookings;
    }

    void cancel(String bookingId) {
        try {
            bookings.cancel(bookingId);
        } catch (BookingException e) {
            System.err.println("Cancel failed: " + e); // and the caller thinks it worked
        }
    }
}
```

### What is wrong?

In both cases the caller of `cancel` believes the booking was cancelled. 🏢 The PDF calls this out explicitly: "the program continues as if the operation had succeeded" (§6.1, p.14). (The PDF uses `log.error`; `System.err` is used here only to keep the snippet self-contained.)

### GOOD (1): rethrow with context and cause

```java
interface Bookings { void cancel(String id) throws BookingException; }

class BookingException extends Exception {}

class CancellationFailedException extends RuntimeException {
    CancellationFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}

class TicketService {
    private final Bookings bookings;

    TicketService(Bookings bookings) {
        this.bookings = bookings;
    }

    void cancel(String bookingId) {
        try {
            bookings.cancel(bookingId);
        } catch (BookingException e) {
            throw new CancellationFailedException(
                    "Could not cancel booking " + bookingId, e);
        }
    }
}
```

### GOOD (2): turn one expected failure into a result

```java
interface Bookings { void cancel(String id) throws BookingAlreadyUsedException; }

class BookingAlreadyUsedException extends Exception {}

record CancellationResult(String bookingId, boolean cancelled, String reason) {
    static CancellationResult cancelled(String bookingId) {
        return new CancellationResult(bookingId, true, "");
    }

    static CancellationResult refused(String bookingId, String reason) {
        return new CancellationResult(bookingId, false, reason);
    }
}

class TicketResultService {
    private final Bookings bookings;

    TicketResultService(Bookings bookings) {
        this.bookings = bookings;
    }

    CancellationResult cancel(String bookingId) {
        try {
            bookings.cancel(bookingId);
            return CancellationResult.cancelled(bookingId);
        } catch (BookingAlreadyUsedException e) {
            return CancellationResult.refused(bookingId, "Ticket already used");
        }
    }
}
```

🏢 (§6.1, p.15): "The first good example adds context and keeps the original cause. The second turns one specific, expected failure into a result the caller must deal with; any other exception still travels upwards."

## 6.2 Failed asynchronous work

```java
import java.util.concurrent.CompletableFuture;

// BAD: failure is silently turned into null and the caller gets nothing
class WeatherFeedBad {
    void refresh() {
        CompletableFuture.runAsync(this::download)
                .exceptionally(failure -> null);
    }

    private void download() {
    }
}

// GOOD: return the future and report the failure without hiding it
class WeatherFeed {
    CompletableFuture<Void> refresh() {
        return CompletableFuture.runAsync(this::download)
                .whenComplete((ignored, failure) -> {
                    if (failure != null) {
                        report("Weather refresh failed", failure);
                    }
                });
    }

    private void download() {
    }

    private void report(String message, Throwable failure) {
        System.err.println(message + ": " + failure);
    }
}
```

🏢 Official (§6.2, p.15): "A failure inside a CompletableFuture is only seen if someone looks for it."

## 6.3 Add context when you rethrow

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

class ScheduleLoadException extends RuntimeException {
    ScheduleLoadException(String message, Throwable cause) {
        super(message, cause);
    }
}

class ScheduleLoader {
    String load(Path file) {
        try {
            return Files.readString(file);
        } catch (IOException e) {
            throw new ScheduleLoadException("Could not read schedule from " + file, e);
        }
    }
}
```

The bad official form is `throw new RuntimeException("Error");`, which loses the cause and says nothing useful (§6.3, p.15).

## Logging (not covered by the PDF)

The PDF has no logging rules. Its only logging reference is as a **bad** example when used as a substitute for handling (§6.1). The rest is ✅ **Industry best practice**:

- Use a logging facade (SLF4J) and one backend. Do not use `System.out` in production code.
- Use levels deliberately: `ERROR` for failures that need action, `WARN` for recoverable issues, `INFO` for business events, `DEBUG` for diagnostics.
- Use parameterised messages: `log.info("Booking {} cancelled", bookingId)`. Do not concatenate strings.
- Log an exception **once**, at the layer that handles it. Logging and then rethrowing at every layer creates duplicate noise.
- Never log secrets, passwords or full card numbers.
- Pass the exception object so the stack trace is kept: `log.error("Cancel failed for {}", bookingId, e)`.

```java
// Illustrative only: needs the SLF4J library, so this block is not compiled by javac alone.
// class TicketHandler {
//     private static final Logger log = LoggerFactory.getLogger(TicketHandler.class);
//
//     void handle(String bookingId) {
//         try {
//             service.cancel(bookingId);
//         } catch (CancellationFailedException e) {
//             log.error("Cancel failed for {}", bookingId, e);   // handled here, at the boundary
//             throw e;                                           // or translate into an error response
//         }
//     }
// }
```

## Checked vs unchecked (not covered by the PDF)

- ✅ Use unchecked exceptions for programming errors and for failures callers cannot recover from. Use checked exceptions rarely, where the caller can realistically recover.
- ✅ The PDF's own domain exceptions (`CancellationFailedException`, `ScheduleLoadException`) are used with `throw new ...(msg, e)`. The PDF does not say whether they are checked.
- ✅ Do not catch `Exception` or `Throwable` unless you are at an application boundary.
- ✅ Use try-with-resources for `AutoCloseable` objects. The PDF itself uses it for `ExecutorService` (§5.1, p.12).

## Exercises

1. Find an empty `catch` block in your code. Decide: rethrow with context, convert to a result, or remove the `try`.
2. Replace `throw new RuntimeException("Error")` with a specific exception that keeps the cause.
3. Why is "log and continue" worse than "rethrow" for a method that returns `void`?
4. Write a test that checks `ScheduleLoader` throws `ScheduleLoadException` and that `getCause()` is an `IOException`.

---

Next: [Collections, streams, generics](../collections-streams-generics/README.md)

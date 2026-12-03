# §6 Error Handling (pp.14-16)

> Back to [Official reference](../README.md) · Previous: [§5](../s05-concurrency/README.md) · Next: [§7 Formatting](../s07-formatting/README.md)

**PDF pages:** 14-16

🏢 (p.14) "Thrown exceptions are a good thing. They tell you the runtime has detected that something went wrong, stop the current operation, and carry a stack trace that shows where."

## 6.1 Do not ignore caught exceptions (pp.14-15)

🏢 "Doing nothing with a caught exception means you can never fix or react to the failure. Logging it and carrying on is not much better: the log line is easily lost, and the program continues as if the operation had succeeded."

🏢 **Changed in this edition (p.14):** "the 2022 'good' example logged the error and continued." This edition shows that as a **bad** example. It needs sign-off (p.3).

BAD (1), ignored (p.14):

```java
// not compiled: PDF example (p.14), bookings omitted
class TicketService {
    void cancel(String bookingId) {
        try {
            bookings.cancel(bookingId);
        } catch (BookingException e) {
            // ignore
        }
    }
}
```

BAD (2), logged and carried on (p.14):

```java
// not compiled: PDF example (p.14), bookings and log omitted
class TicketService {
    void cancel(String bookingId) {
        try {
            bookings.cancel(bookingId);
        } catch (BookingException e) {
            log.error("Cancel failed", e); // and the caller thinks it worked
        }
    }
}
```

🏢 "Catch an exception only where you can do something useful with it. Otherwise, let it travel to a level that can."

GOOD (1), rethrow with context and cause (p.14):

```java
// not compiled: PDF example (p.14), bookings omitted
class TicketService {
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

GOOD (2), a result for one expected failure (p.15):

```java
// not compiled: PDF example (p.15), bookings omitted
class TicketService {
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

🏢 (p.15) "The first good example adds context and keeps the original cause. The second turns one specific, expected failure into a result the caller must deal with; any other exception still travels upwards."

## 6.2 Do not ignore failed asynchronous work (p.15)

🏢 "A failure inside a CompletableFuture is only seen if someone looks for it. Return the future to the caller, or handle the failure explicitly, as in §5.2."

BAD:

```java
// not compiled: PDF example (p.15)
class WeatherFeed {
    void refresh() {
        CompletableFuture.runAsync(this::download)
                .exceptionally(failure -> null);
    }
}
```

GOOD:

```java
// not compiled: PDF example (p.15), alerts omitted
class WeatherFeed {
    CompletableFuture<Void> refresh() {
        return CompletableFuture.runAsync(this::download)
                .whenComplete((ignored, failure) -> {
                    if (failure != null) {
                        alerts.report("Weather refresh failed", failure);
                    }
                });
    }
}
```

## 6.3 Add context when you rethrow (pp.15-16)

🏢 "When you wrap an exception, keep the original as the cause and add what you were trying to do. Never throw away the original exception, and never replace a specific exception with a generic RuntimeException('Error')."

BAD (p.15):

```java
// not compiled: PDF example (p.15), parser omitted
class ScheduleLoader {
    Schedule load(Path file) {
        try {
            return parser.parse(Files.readString(file));
        } catch (IOException e) {
            throw new RuntimeException("Error");
        }
    }
}
```

GOOD (p.16):

```java
// not compiled: PDF example (p.16), parser omitted
class ScheduleLoader {
    Schedule load(Path file) {
        try {
            return parser.parse(Files.readString(file));
        } catch (IOException e) {
            throw new ScheduleLoadException("Could not read schedule from " + file, e);
        }
    }
}
```

## Rules summary

| ID | Rule | Page |
|----|------|------|
| R6.0 | Thrown exceptions are a good thing: they stop the operation and carry a stack trace. | p.14 |
| R6.1 | Do not ignore caught exceptions. | p.14 |
| R6.1a | Logging and carrying on is not handling: the program continues as if the operation had succeeded. (Changed in this edition.) | p.14 |
| R6.1b | Catch an exception only where you can do something useful with it. Otherwise let it travel to a level that can. | p.14 |
| R6.1c | Either rethrow with context and the cause, or convert one specific, expected failure into a result. | pp.14-15 |
| R6.2 | Do not ignore failed asynchronous work. Return the future or handle the failure explicitly. | p.15 |
| R6.3 | When you rethrow, keep the original as the cause and add what you were trying to do. | p.15 |
| R6.3a | Never replace a specific exception with a generic `RuntimeException("Error")`. | p.15 |

## Where this is explained in the repository

- [04 Exception handling and logging](../../04-java-coding-standards/exception-handling-logging/README.md) (compiled examples of every case)
- [09 Case: swallowed exceptions](../../09-practical-code-reviews/02-swallowed-exceptions/README.md)
- [08 Errors, dependencies, reliability, performance](../../08-security-and-reliability/errors-dependencies-reliability-performance/README.md)
- [08 Passwords, secrets, logging](../../08-security-and-reliability/passwords-secrets-logging/README.md) (logging)

---

Back: [§5](../s05-concurrency/README.md) · Next: [§7 Formatting](../s07-formatting/README.md)
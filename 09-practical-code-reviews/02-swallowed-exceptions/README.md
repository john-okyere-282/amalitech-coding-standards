# Review Case 2: Swallowed Exceptions

> Back to [Practical code reviews](../README.md) · Previous: [Flag arguments](../01-flag-arguments/README.md) · Next: [Magic numbers](../03-magic-numbers/README.md)

| | |
|---|---|
| **Official rules** | 🏢 §6.1 Do not ignore caught exceptions (pp.14-15) · 🏢 §6.3 Add context when you rethrow (pp.15-16) · 🏢 §6 intro: thrown exceptions are a good thing (p.14) |
| **Smell** | Empty `catch`, or `catch` that only logs and carries on |
| **Difficulty** | Easy to spot, serious in effect |

## The code under review

Both versions come from the PDF (§6.1, p.14), made self-contained. The first ignores the exception. The second logs it.

```java
class BookingException extends Exception {}

interface Bookings {
    void cancel(String bookingId) throws BookingException;
}

class TicketServiceSilent {
    private final Bookings bookings;

    TicketServiceSilent(Bookings bookings) {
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

class TicketServiceLogsOnly {
    private final Bookings bookings;

    TicketServiceLogsOnly(Bookings bookings) {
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

(The PDF writes `log.error("Cancel failed", e)`. `System.err` stands in so the snippet compiles without a logging library.)

## What is wrong?

1. **`cancel` returns normally after a failure.** The caller shows "Booking cancelled" to the customer, who is still charged and still holds the seat.
2. **The first version destroys the evidence.** No log, no stack trace. Nobody can find out later why bookings are stuck.
3. **The second version leaves a log line and nothing else.** The PDF says: "the log line is easily lost, and the program continues as if the operation had succeeded" (§6.1, p.14).
4. **The method is lying.** Its name promises a cancellation. Its behaviour is "maybe".

## Principle violated

- 🏢 **§6.1, p.14:** "Doing nothing with a caught exception means you can never fix or react to the failure."
- 🏢 **§6.1, p.14:** "Catch an exception only where you can do something useful with it. Otherwise, let it travel to a level that can."
- 🏢 **§6.3, p.15:** if you wrap an exception, keep the original as the cause and add what you were trying to do.
- 🏢 **Changed in this edition (p.3, p.14):** the 2022 "good" example logged the error and continued. This edition shows that as a **bad** example.

## Why it is a problem

| Problem | Effect |
|---------|--------|
| Silent failure | Wrong data, double charges, support tickets that nobody can explain |
| No recovery path | The caller cannot retry, compensate or warn the user |
| Debugging cost | The first symptom appears far from the cause |
| Security | A failed permission or validation check that is swallowed may mean the action proceeds |

## How to fix it

Decide what a caller needs, then pick one of the two official forms:

1. **Cannot handle it here?** Rethrow with context and the original cause. Let it travel upwards.
2. **One specific failure is expected and the caller can act on it?** Return a result for that failure only. Anything else still travels upwards.

Then:

3. Narrow the `catch` to the exact exception you can handle. Do not catch `Exception`.
4. Log once, at the layer that finally handles the failure (for example the controller), not in every layer.
5. Add a test that proves the failure reaches the caller (🏢 §9, p.22: assertions that fail if the behaviour is wrong).

## Improved implementation

### Option A: rethrow with context and cause (official good example 1, p.14)

```java
class BookingException extends Exception {}

interface Bookings {
    void cancel(String bookingId) throws BookingException;
}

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

### Option B: a result for one expected failure (official good example 2, p.15)

```java
class BookingAlreadyUsedException extends Exception {}

interface Bookings {
    void cancel(String bookingId) throws BookingAlreadyUsedException;
}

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

What improved:

- Failure is visible to the caller in both forms.
- Option A keeps the cause, so the stack trace shows the root problem (§6.3).
- Option B makes the expected failure part of the method's contract, and everything else still propagates (§6.1).

### A related bad habit: generic wrapping (§6.3, p.15)

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

class ScheduleLoaderBad {
    String load(Path file) {
        try {
            return Files.readString(file);
        } catch (IOException e) {
            throw new RuntimeException("Error"); // no cause, no context
        }
    }
}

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

## Sample review comment

> **blocking.** `catch (BookingException e)` only logs, so the caller believes the cancellation worked (§6.1, p.14). Either wrap and rethrow with the booking id and the cause (§6.3, p.15), or return a `CancellationResult` for the one failure we expect. See the two good examples on pp.14-15.

## Try it yourself

1. Search your project for `catch` blocks with an empty body or only a log call. Fix three.
2. Write a test that makes `Bookings.cancel` throw and asserts that `TicketService.cancel` throws `CancellationFailedException` whose `getCause()` is the original exception.
3. Why is "log and rethrow at every layer" also a problem? (Hint: duplicate log entries; see [Exception handling and logging](../../04-java-coding-standards/exception-handling-logging/README.md).)
4. Read §6.2 (p.15). Where could a failure be lost in `CompletableFuture.runAsync(...).exceptionally(failure -> null)`?

---

Next: [Magic numbers](../03-magic-numbers/README.md)

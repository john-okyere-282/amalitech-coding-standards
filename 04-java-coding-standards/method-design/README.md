# Method Design

> Back to [Java standards](../README.md) · Detailed treatment: [Clean code: functions](../../01-clean-code/functions/README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

🏢 **Official Amalitech (§4, p.8):** In Java, functions are methods. The rules below come from §4 and §8.

## Checklist (official)

| # | Rule | Source |
|---|------|--------|
| 1 | Rarely longer than 20 lines | 🏢 §4.1, p.8 |
| 2 | Does one thing, and the name says what | 🏢 §4.2, p.9 |
| 3 | Few arguments: one or two ideal; avoid three or more; group related values into a record | 🏢 §4.3, p.10 |
| 4 | No side effects beyond what the name says | 🏢 §4.4, p.10 |
| 5 | No flag arguments: split into two methods | 🏢 §4.5, p.11 |
| 6 | Prefer instance methods to static methods, so behaviour can be replaced and tested | 🏢 §8, p.21 |
| 7 | Prefer several methods to one method told by a parameter which behaviour to select | 🏢 §8, p.21 |
| 8 | Names are verbs or verb phrases in lowerCamelCase | 🏢 §3.5, p.7 |
| 9 | Callers above callees | 🏢 §7.6, p.18; §11, p.26 |
| 10 | Do not catch an exception unless you can act on it | 🏢 §6.1, p.14 |

## Example that follows the checklist

```java
import java.math.BigDecimal;
import java.time.DayOfWeek;

record TicketRequest(DayOfWeek day, int seats) {}

class TicketPricer {
    private static final BigDecimal WEEKEND_SURCHARGE = new BigDecimal("10.00");

    private final BigDecimal basePrice;

    TicketPricer(BigDecimal basePrice) {
        this.basePrice = basePrice;
    }

    BigDecimal totalFor(TicketRequest request) {
        return priceFor(request.day()).multiply(BigDecimal.valueOf(request.seats()));
    }

    private BigDecimal priceFor(DayOfWeek day) {
        return isWeekend(day) ? basePrice.add(WEEKEND_SURCHARGE) : basePrice;
    }

    private boolean isWeekend(DayOfWeek day) {
        return day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY;
    }
}
```

- Rule 1: every method is under 5 lines.
- Rule 2: each name states its single job.
- Rule 3: one argument per method; related values grouped into the `TicketRequest` record.
- Rule 5: no boolean parameter.
- Rule 6: instance methods, with `basePrice` held in a field.
- Rule 9: `totalFor` is above `priceFor`, which is above `isWeekend`.

(Structure modelled on the PDF's `TicketPricer`, §7.2, p.17; the `TicketRequest` record is our addition, ✅.)

## Overloads vs flag arguments

🏢 The PDF's `CheckoutServer` (§7.8, p.20) has `serve(Socket)` and `serve(Socket, long timeoutMillis)`: a convenience overload that supplies a default and delegates.

```java
class Server {
    private static final long DEFAULT_TIMEOUT_MILLIS = 10_000;

    void serve(String socket) {
        serve(socket, DEFAULT_TIMEOUT_MILLIS);
    }

    void serve(String socket, long timeoutMillis) {
        System.out.println(socket + " " + timeoutMillis);
    }
}
```

✅ Overloads that delegate are fine. The PDF's rule is against a boolean that **selects between two behaviours** (§4.5).

## Return values

- ✅ **Industry best practice:** Return a value or a result type, not an error code. See §6.1 (🏢 p.15) for the result-object pattern (`CancellationResult`).
- ✅ Return the narrowest useful type (`List`, not `ArrayList`).
- ✅ Do not return `null` for "nothing": use `Optional` or an empty collection. See [null handling](../null-handling-immutability/README.md).

## Validation

- ✅ Validate inputs at the start of a public method and fail fast (`IllegalArgumentException`, `Objects.requireNonNull`). Guard clauses keep the main path unindented.
- ✅ Private methods can assume their callers have validated.

## Exercises

1. Run through the 10-point checklist on the longest method in your project. Which items fail?
2. Rewrite `void export(Report r, boolean toPdf)` as two methods.
3. Replace a five-parameter method with a record.
4. Write a unit test that shows a method has no side effects (the object is unchanged after the call).

---

Back to [Java standards](../README.md) · Next: [05 — Software architecture](../../05-software-architecture/README.md)

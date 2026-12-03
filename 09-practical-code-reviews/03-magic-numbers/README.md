# Review Case 3: Magic Numbers

> Back to [Practical code reviews](../README.md) · Previous: [Swallowed exceptions](../02-swallowed-exceptions/README.md) · Next: [God class and SRP](../04-god-class-srp/README.md)

| | |
|---|---|
| **Official rules** | 🏢 §3.4 Use searchable names: replace magic numbers with named constants (pp.6-7) · 🏢 §3.1 Descriptive, unambiguous names (p.6) · 🏢 §2.2 DRY (p.5) |
| **Smell** | Unexplained literals in logic |
| **Difficulty** | Easy |

## The code under review

The first class is the PDF's bad example (§3.4, p.6). The second is a typical variant from a pricing module.

```java
class SessionTimer {
    boolean hasExpired(long idleMillis) {
        return idleMillis > 1_800_000; // what is 1800000?
    }
}

class ParkingFee {
    double feeFor(int hours) {
        if (hours <= 2) {
            return 0;
        }
        double fee = (hours - 2) * 3.5;
        if (fee > 40) {
            fee = 40;
        }
        return fee * 1.15;
    }
}
```

## What is wrong?

1. **`1_800_000` has no meaning on its face.** The comment even asks the question. A reader has to work out that it is 30 minutes in milliseconds.
2. **Units are hidden.** Is the parameter milliseconds, seconds, or minutes? The method signature does not say.
3. **In `ParkingFee`, every number is a business rule.** `2` is the free period, `3.5` the hourly rate, `40` the daily cap, `1.15` the tax. Nothing says so.
4. **The same number may be repeated elsewhere.** If the timeout appears in three classes, changing it means a text search that also finds unrelated `30`s.
5. **`double` for money** is a separate defect (rounding errors). Industry practice is `BigDecimal` or integer minor units. It is noted again in the fix.

## Principle violated

- 🏢 **§3.4, p.6:** "Avoid magic numbers. Use searchable, named constants instead. Do not use single-letter names for constants: they cannot be found in a search."
- 🏢 **§3.4, p.7:** "`SESSION_TIMEOUT` can be used wherever it is needed, and if the timeout changes it changes in one place."
- 🏢 **§3.1, p.6:** "Do not use a comment to explain what a variable is for. If a name needs a comment, take the time to name it properly."
- 🏢 **§2.2 DRY, p.5:** one authoritative representation of each piece of knowledge.
- 🏢 **§3.5 table, p.7:** constants are `UPPER_SNAKE_CASE`, for example `MAX_PARTICIPANTS`.

## Why it is a problem

| Problem | Effect |
|---------|--------|
| Cannot be searched for | You cannot find "every place that uses the timeout" |
| Changes are risky | One of three copies gets missed, and the system disagrees with itself |
| Reviewers cannot check intent | Is `40` correct? Compared to what? |
| Units are lost | The classic 1,000-times errors between seconds and milliseconds |
| Tests are unclear | A test cannot refer to "the cap" and must repeat `40` |

## How to fix it

1. For each literal ask: "what does this number mean to the business?"
2. Give it a name that says that, in `UPPER_SNAKE_CASE`, as `private static final`.
3. Put the unit in the type when you can (`Duration`, `BigDecimal`) or in the name (`TIMEOUT_MILLIS`).
4. Keep the constant next to its only user. Share it in one place only when several classes really need the same rule.
5. Do not name constants after their value (`THIRTY`). Name them after their meaning.
6. Not every literal is magic. `0`, `1`, `-1` and `2` in obvious arithmetic (such as `index + 1` or `size / 2`) can stay.

## Improved implementation

```java
import java.math.BigDecimal;
import java.time.Duration;

class SessionTimer {
    private static final Duration SESSION_TIMEOUT = Duration.ofMinutes(30);

    boolean hasExpired(Duration idleTime) {
        return idleTime.compareTo(SESSION_TIMEOUT) > 0;
    }
}

class ParkingFee {
    private static final int FREE_HOURS = 2;
    private static final BigDecimal HOURLY_RATE = new BigDecimal("3.50");
    private static final BigDecimal DAILY_CAP = new BigDecimal("40.00");
    private static final BigDecimal TAX_MULTIPLIER = new BigDecimal("1.15");

    BigDecimal feeFor(int hours) {
        if (hours <= FREE_HOURS) {
            return BigDecimal.ZERO;
        }
        BigDecimal chargeableHours = BigDecimal.valueOf(hours - FREE_HOURS);
        BigDecimal fee = HOURLY_RATE.multiply(chargeableHours).min(DAILY_CAP);
        return fee.multiply(TAX_MULTIPLIER);
    }
}
```

What improved:

- `SessionTimer` matches the official good example (§3.4, p.7): the type `Duration` carries the unit, and the constant carries the meaning.
- Each rule in `ParkingFee` has a name. Changing the cap means editing one line.
- Money uses `BigDecimal` (✅ industry practice, not from the PDF).
- 🏢 §9 (p.22): tests can now be written against `FREE_HOURS`, `DAILY_CAP` and so on, with one concept per test.

## Related traps

| Smell | Fix |
|-------|-----|
| Magic strings: `"ADMIN"`, `"application/json"` | Constant or `enum` |
| A single-letter constant `static final int N = 5;` | Descriptive name (🏢 §3.4, p.6) |
| A comment explaining a number | Replace the number with a name (🏢 §3.1, p.6) |
| Constant defined in many places | One definition (🏢 DRY, §2.2, p.5) |
| Constant for a value that varies by environment | Configuration, not a constant |

## Sample review comment

> `idleMillis > 1_800_000` is a magic number (§3.4, p.6). Please introduce `SESSION_TIMEOUT = Duration.ofMinutes(30)` and take a `Duration` so the unit is explicit. Same for the rate and the cap in `ParkingFee`.

## Try it yourself

1. Find three literals in your code that are not `0` or `1`. Name them.
2. Replace the constant `private static final int N = 10;` with a name that states the meaning.
3. Why does `Duration.ofMinutes(30)` prevent a seconds-versus-milliseconds mistake?
4. Which official section tells you what case a constant name should use, and what is it?

---

Next: [God class and SRP](../04-god-class-srp/README.md)

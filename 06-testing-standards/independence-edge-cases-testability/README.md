# Independence, Edge Cases and Testability

> Back to [Testing](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official statements

- 🏢 **§9, p.22:** Tests must be **independent of every other test**, **fast**, and **repeatable: "the same result every time, in any environment."**
- 🏢 **§9, p.22:** "A single concept per test."
- 🏢 **§9, pp.22–23:** The official example covers boundaries: 31-day months, leap years, non-leap years.
- 🏢 **§12.5, p.31:** Injected dependencies let a class use "in a test, a fake, without any change to its code."
- 🏢 **§8, p.21:** "Prefer instance methods to static methods, so behaviour can be replaced and tested."
- 🏢 **§4.4, p.10:** Hidden side effects make code "surprising and hard to test."
- 🏢 **§4.3, p.10:** "with more than three, the combinations to test multiply quickly."

Everything else is ✅ **Industry best practice**.

## Independent tests

A test is independent if it passes or fails the same way **alone**, **in any order**, and **in parallel** with others.

### BAD: shared mutable state between tests

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import java.util.ArrayList;
import java.util.List;
import org.junit.jupiter.api.Test;

class SharedStateTest {
    private static final List<String> USERS = new ArrayList<>(); // shared across tests

    @Test
    void addsFirstUser() {
        USERS.add("ama");
        assertEquals(1, USERS.size());
    }

    @Test
    void addsSecondUser() {
        USERS.add("kofi");
        assertEquals(1, USERS.size()); // passes or fails depending on which test ran first
    }
}
```

### What is wrong?

Results depend on execution order. JUnit does not guarantee a method order, so a failure may appear on another machine. 🏢 This breaks "independent of every other test" and "repeatable... in any environment" (§9, p.22).

### GOOD: fresh state for every test

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import java.util.ArrayList;
import java.util.List;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

class IsolatedStateTest {
    private List<String> users;

    @BeforeEach
    void createEmptyList() {
        users = new ArrayList<>(); // JUnit creates a new test instance per test, and this runs before each
    }

    @Test
    void addsFirstUser() {
        users.add("ama");
        assertEquals(1, users.size());
    }

    @Test
    void addsSecondUser() {
        users.add("kofi");
        assertEquals(1, users.size());
    }
}
```

## Repeatable tests (time, randomness, environment)

🏢 **§9, p.22:** the same result every time, in any environment. Causes of non-repeatable tests (✅):

| Cause | Fix |
|-------|-----|
| `LocalDate.now()`, `Instant.now()` | Inject a `Clock` |
| `Random`, `UUID.randomUUID()` | Inject a seeded `Random` or a supplier |
| Default time zone or locale | Set explicitly in the code under test |
| Files in a shared folder | Use JUnit's `@TempDir` |
| Real network or database | Fake it (unit) or use a clean container (integration) |
| Thread timing, `Thread.sleep` | Use latches or `Awaitility`, never fixed sleeps |

```java
import java.time.Clock;
import java.time.LocalDate;

class Membership {
    private final Clock clock;
    private final LocalDate endDate;

    Membership(Clock clock, LocalDate endDate) {
        this.clock = clock;
        this.endDate = endDate;
    }

    boolean isActive() {
        return !LocalDate.now(clock).isAfter(endDate);
    }
}
```

```java
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.time.Clock;
import java.time.Instant;
import java.time.LocalDate;
import java.time.ZoneOffset;
import org.junit.jupiter.api.Test;

class MembershipTest {
    private static final LocalDate END = LocalDate.of(2030, 1, 31);

    private Clock clockOn(String isoInstant) {
        return Clock.fixed(Instant.parse(isoInstant), ZoneOffset.UTC);
    }

    @Test
    void isActiveOnTheLastDay() {
        assertTrue(new Membership(clockOn("2030-01-31T12:00:00Z"), END).isActive());
    }

    @Test
    void isNotActiveTheDayAfter() {
        assertFalse(new Membership(clockOn("2030-02-01T00:00:00Z"), END).isActive());
    }
}

// Stub so this block compiles. Membership is the class shown above.
class Membership {
    private final Clock clock;
    private final LocalDate endDate;
    Membership(Clock clock, LocalDate endDate) { this.clock = clock; this.endDate = endDate; }
    boolean isActive() { return !LocalDate.now(clock).isAfter(endDate); }
}
```

The two tests above also show **boundary testing** (see next section).

## Edge cases

🏢 The official example tests boundaries: 31-day months, leap years, and non-leap years (§9, pp.22–23). Each is its own test with its own name.

✅ Edge cases to consider for any method:

| Category | Examples |
|----------|----------|
| Boundaries | first and last valid value, one below, one above (`59`, `60`, `61`) |
| Empty | empty string, empty list, zero |
| Null | `null` argument (if your method allows it; decide and test the contract) |
| Large | maximum `int`, very long strings, large collections |
| Negative | negative numbers, dates in the past |
| Duplicates | same item twice |
| Ordering | already sorted, reverse sorted |
| Time | leap years, month ends, daylight-saving shifts, midnight |
| Failure | collaborator throws, returns nothing |

```java
class Grade {
    String letterFor(int score) {
        if (score < 0 || score > 100) {
            throw new IllegalArgumentException("Score must be 0..100: " + score);
        }
        if (score >= 70) {
            return "A";
        }
        if (score >= 50) {
            return "B";
        }
        return "F";
    }
}
```

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

import org.junit.jupiter.api.Test;

class GradeTest {
    private final Grade grade = new Grade();

    @Test
    void seventyIsTheLowestA() {
        assertEquals("A", grade.letterFor(70));
    }

    @Test
    void sixtyNineIsB() {
        assertEquals("B", grade.letterFor(69));
    }

    @Test
    void fiftyIsTheLowestB() {
        assertEquals("B", grade.letterFor(50));
    }

    @Test
    void fortyNineFails() {
        assertEquals("F", grade.letterFor(49));
    }

    @Test
    void rejectsNegativeScore() {
        assertThrows(IllegalArgumentException.class, () -> grade.letterFor(-1));
    }

    @Test
    void rejectsScoreAboveHundred() {
        assertThrows(IllegalArgumentException.class, () -> grade.letterFor(101));
    }
}

// Stub so this block compiles. Grade is the class shown above.
class Grade {
    String letterFor(int score) {
        if (score < 0 || score > 100) {
            throw new IllegalArgumentException("Score must be 0..100: " + score);
        }
        return score >= 70 ? "A" : score >= 50 ? "B" : "F";
    }
}
```

Six boundary tests, each with one concept (🏢 §9, p.22), and together they cover every branch (🏢 §9, p.22).

### Parameterised tests (✅)

When the same behaviour needs many inputs, a parameterised test keeps "single concept" without repeating code. Needs `junit-jupiter-params`.

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class GradeParameterizedTest {
    private final Grade grade = new Grade();

    @ParameterizedTest
    @CsvSource({"100,A", "70,A", "69,B", "50,B", "49,F", "0,F"})
    void mapsScoreToLetter(int score, String expectedLetter) {
        assertEquals(expectedLetter, grade.letterFor(score));
    }
}

// Stub so this block compiles. Grade is the class shown above.
class Grade {
    String letterFor(int score) {
        if (score < 0 || score > 100) {
            throw new IllegalArgumentException("Score must be 0..100: " + score);
        }
        return score >= 70 ? "A" : score >= 50 ? "B" : "F";
    }
}
```

## Designing for testability

A hard-to-test class is usually badly coupled. ✅ Use test pain as design feedback.

| Smell when testing | Cause | Official rule that helps |
|--------------------|-------|--------------------------|
| Need a real database to test a rule | Business logic mixed with persistence | SRP §12.1 p.28, DIP §12.5 p.31 |
| Cannot control the time | Direct `now()` calls | DIP §12.5 p.31 |
| Test needs 8 arguments | Long parameter list | §4.3 p.10 |
| Method changes hidden state | Side effects | §4.4 p.10 |
| Static calls cannot be replaced | Static methods | §8 p.21 |
| Boolean flags multiply test cases | Flag arguments | §4.5 p.11 |
| Need to test private methods | Class does too much | SRP §12.1; extract a class |
| Subclass tests duplicate parent tests | Inheritance misused | Composition, §2.2 p.5 |

## Fast tests

🏢 **§9, p.22:** tests must be fast. ✅ Practical points:

- A unit test should take milliseconds. Do not start a Spring context or a database in a unit test.
- Keep slow integration tests in a separate group, run on every merge request but not on every save.
- If the suite is slow, people stop running it. Then 🏢 "every deployment is a guess" (§9, p.22).

## Review checklist

| Question | Source |
|----------|--------|
| Does every test have an assertion that would fail if the behaviour were wrong? | 🏢 §9 p.22 |
| Does each test cover a single concept and say so in its name? | 🏢 §9 p.22 |
| Can each test run alone and in any order? | 🏢 §9 p.22 |
| Is the result the same on every machine and every day? | 🏢 §9 p.22 |
| Are all statements and branches covered? | 🏢 §9 p.22 |
| Have surviving mutants (PIT) been looked at? | 🏢 §9 p.22 (recommended) |
| Does the project have a documented testing methodology? | 🏢 §9 p.23 |
| Were the tests reviewed in a peer review? | 🏢 §13 p.32 |
| Are test doubles used only at real boundaries? | ✅ industry |

## Exercises

1. Run your tests in random order (JUnit 5: `junit.jupiter.testmethod.order.default` or the Surefire `runOrder=random`). Which tests fail? Make them independent.
2. Find a class that calls `LocalDate.now()` directly. Inject a `Clock` and write two boundary tests.
3. For `Grade.letterFor`, add a test for `100` and `0` and decide whether they are needed for branch coverage.
4. Take a method with a boolean flag and write the test count before and after splitting it in two (🏢 §4.5).

---

Back to [Testing](../README.md) · Back to the [repository README](../../README.md)

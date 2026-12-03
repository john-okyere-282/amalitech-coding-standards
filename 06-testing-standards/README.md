# 06 — Testing Standards

> Companion notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## The official testing standard (§9, pp.22–23)

🏢 **Official Amalitech (§9, p.22):** "Testing is central to how we deliver. Without enough tests, every deployment is a guess that nothing has broken."

### The coverage requirement

🏢 **Official Amalitech (§9, p.22):** "AmaliTech requires **100% coverage of statements and branches**. This is how we reach high confidence and developer peace of mind."

### Coverage is not enough: meaningful assertions

🏢 **Official Amalitech (§9, p.22), "Changed in this edition":**

- Coverage shows which code ran during the tests, not whether the tests checked the result.
- A test with no meaningful assertion still counts towards coverage.
- **Every test must make an assertion that would fail if the behaviour it covers were wrong.**
- A suite that reaches 100% without such assertions does not meet this standard.
- **Mutation testing (for example PIT) is a practical way to check this.**

### Qualities every test must have

🏢 **Official Amalitech (§9, p.22):** In addition to coverage, tests must be:

| Quality | Official wording |
|---------|------------------|
| Clean | "quick and dirty is not accepted at AmaliTech" |
| Readable | "a test that is hard to read is not acceptable" |
| Clear | "it states what it is testing, in its name" |
| Simple | (listed) |
| Independent | "of every other test" |
| Fast | (listed) |
| Repeatable | "the same result every time, in any environment" |

### Single concept per test

🏢 **Official Amalitech (§9, p.22):** "As part of our principle of simplicity, AmaliTech follows 'a single concept per test'. Several assertions about the same behaviour are fine (JUnit 5's `assertAll` groups them); testing several behaviours in one test is not."

### Methodology document

🏢 **Official Amalitech (§9, p.23):** "Before a project begins, the testers and the project team document the testing methodology, covering manual, unit, integration and regression testing, and the tools to be used. The agreed methodology must be followed throughout the project."

## What the PDF does *not* say

The PDF does not specify: a test framework (it only mentions JUnit 5's `assertAll` and PIT as examples), a mocking library, the Arrange-Act-Assert pattern, test naming format, test pyramid ratios, or a code-coverage tool. Those are ✅ **Industry best practice** in the chapters below, and are labelled as such.

## Chapters

| Chapter | Content | Official anchor |
|---------|---------|-----------------|
| [Unit and integration tests](./unit-integration/README.md) | Definitions, when to use each, test pyramid | §9 p.23 (methodology covers unit, integration, regression) |
| [Naming and Arrange-Act-Assert](./naming-aaa/README.md) | How to name and structure tests | §9 p.22 ("states what it is testing, in its name"; single concept) |
| [Coverage and mocking](./coverage-mocking/README.md) | 100% statement and branch coverage, PIT, test doubles | §9 p.22 |
| [Independence, edge cases, testability](./independence-edge-cases-testability/README.md) | Independent and repeatable tests, boundaries, design for testing | §9 p.22; §12.5 p.31 |

## The official example

🏢 The PDF's own example splits one multi-behaviour test into three single-concept tests (§9, pp.22–23):

```java
import java.time.LocalDate;

class DateShifter {
    static LocalDate addDays(LocalDate date, int days) {
        return date.plusDays(days);
    }
}
```

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import java.time.LocalDate;
import org.junit.jupiter.api.Test;

class DateShifterTest {
    @Test
    void handlesThirtyOneDayMonths() {
        assertEquals(LocalDate.of(2015, 1, 31),
                DateShifter.addDays(LocalDate.of(2015, 1, 1), 30));
    }

    @Test
    void handlesLeapYears() {
        assertEquals(LocalDate.of(2016, 2, 29),
                DateShifter.addDays(LocalDate.of(2016, 2, 1), 28));
    }

    @Test
    void handlesNonLeapYears() {
        assertEquals(LocalDate.of(2015, 3, 1),
                DateShifter.addDays(LocalDate.of(2015, 2, 1), 28));
    }
}

// Stub so this block compiles. DateShifter is the class shown above.
class DateShifter {
    static LocalDate addDays(LocalDate date, int days) { return date.plusDays(days); }
}
```

The `DateShifter` class is not shown in the PDF; the version above is ✅ our minimal implementation so the tests compile. The bad version put all three assertions in one `handlesDateBoundaries` test, which breaks "single concept per test".

> Compile note: the test blocks need JUnit 5 on the classpath (`junit-jupiter-api`). They are not runnable with plain `javac`.

## Standards at a glance

| Rule | Label |
|------|-------|
| 100% statement and branch coverage | 🏢 §9 p.22 |
| Every test asserts something that would fail if the behaviour were wrong | 🏢 §9 p.22 |
| Mutation testing (PIT) is a practical check | 🏢 §9 p.22 |
| Single concept per test; `assertAll` is fine for one behaviour | 🏢 §9 p.22 |
| Tests are clean, readable, clear, simple, independent, fast, repeatable | 🏢 §9 p.22 |
| Document the testing methodology before the project starts | 🏢 §9 p.23 |
| Peer review for every iteration; team lead reviews the final PR | 🏢 §13 p.32 |
| Arrange-Act-Assert structure | ✅ industry |
| Test naming pattern | ✅ industry |
| Mockito for test doubles | ✅ industry |
| Testcontainers for integration tests | ✅ industry |

Back: [05 Software architecture](../05-software-architecture/README.md)

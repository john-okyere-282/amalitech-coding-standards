# §9 Test-Driven Development (pp.22-23)

> Back to [Official reference](../README.md) · Previous: [§8](../s08-objects-and-data-structures/README.md) · Next: [§10 Commenting](../s10-commenting/README.md)

**PDF pages:** 22-23

🏢 (p.22) "Testing is central to how we deliver. Without enough tests, every deployment is a guess that nothing has broken."

## The coverage rule (p.22)

🏢 "AmaliTech requires **100% coverage of statements and branches**. This is how we reach high confidence and developer peace of mind."

🏢 **Changed in this edition (p.22):** "Coverage shows which code ran during the tests, not whether the tests checked the result. A test with no meaningful assertion still counts towards coverage. Every test must make an assertion that would fail if the behaviour it covers were wrong; a suite that reaches 100% without such assertions does not meet this standard. Mutation testing (for example PIT) is a practical way to check this." This change keeps the 100% target and needs sign-off (p.3).

## Qualities every test must have (p.22)

"In addition to coverage, tests must be:"

| ID | Quality | Official wording |
|----|---------|------------------|
| R9.2a | Clean | "quick and dirty is not accepted at AmaliTech." |
| R9.2b | Readable | "a test that is hard to read is not acceptable." |
| R9.2c | Clear | "it states what it is testing, in its name." |
| R9.2d | Simple | |
| R9.2e | Independent | "of every other test." |
| R9.2f | Fast | |
| R9.2g | Repeatable | "the same result every time, in any environment." |

## A single concept per test (pp.22-23)

🏢 "As part of our principle of simplicity, AmaliTech follows 'a single concept per test'. Several assertions about the same behaviour are fine (JUnit 5's assertAll groups them); testing several behaviours in one test is not."

BAD (p.22): one test, three behaviours.

```java
// not compiled: PDF example (p.22), JUnit and DateShifter omitted
class DateShifterTest {
    @Test
    void handlesDateBoundaries() {
        assertEquals(LocalDate.of(2015, 1, 31),
                DateShifter.addDays(LocalDate.of(2015, 1, 1), 30));
        assertEquals(LocalDate.of(2016, 2, 29),
                DateShifter.addDays(LocalDate.of(2016, 2, 1), 28));
        assertEquals(LocalDate.of(2015, 3, 1),
                DateShifter.addDays(LocalDate.of(2015, 2, 1), 28));
    }
}
```

GOOD (p.23): one concept per test, each named for what it checks.

```java
// not compiled: PDF example (p.23), JUnit and DateShifter omitted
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
```

## Testing methodology (p.23)

🏢 **Note (p.23):** "Before a project begins, the testers and the project team document the testing methodology, covering manual, unit, integration and regression testing, and the tools to be used. The agreed methodology must be followed throughout the project."

## Rules summary

| ID | Rule | Page |
|----|------|------|
| R9.1 | 100% coverage of statements and branches. | p.22 |
| R9.1a | Every test makes an assertion that would fail if the covered behaviour were wrong. Coverage without such assertions does not meet the standard. (Changed in this edition.) | p.22 |
| R9.1b | Mutation testing (for example PIT) is a practical check for R9.1a. | p.22 |
| R9.2 | Tests are clean, readable, clear, simple, independent, fast and repeatable. | p.22 |
| R9.3 | A single concept per test. Several assertions on one behaviour are fine (`assertAll`). | pp.22-23 |
| R9.4 | The testing methodology (manual, unit, integration, regression, tools) is documented before the project begins, and followed. | p.23 |

## Where this is explained in the repository

- [06 Testing standards](../../06-testing-standards/README.md)
- [06 Coverage and mocking](../../06-testing-standards/coverage-mocking/README.md) (R9.1, R9.1a, R9.1b)
- [06 Naming and AAA](../../06-testing-standards/naming-aaa/README.md) (R9.2c, R9.3)
- [06 Independence, edge cases, testability](../../06-testing-standards/independence-edge-cases-testability/README.md) (R9.2e, R9.2f, R9.2g)
- [06 Unit and integration tests](../../06-testing-standards/unit-integration/README.md) (R9.4)
- [09 Case: new-ing dependencies](../../09-practical-code-reviews/06-new-ing-dependencies-dip/README.md) (a test with a fake)

---

Back: [§8](../s08-objects-and-data-structures/README.md) · Next: [§10 Commenting](../s10-commenting/README.md)
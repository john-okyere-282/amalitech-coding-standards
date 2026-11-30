# Reusability, Maintainability, Scalability, Testability

> Back to [Core principles](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

These four are quality goals. The principles in this section are the means of reaching them.

## What the PDF says about each

| Goal | Official statement | Source |
|------|--------------------|--------|
| Reusability | 🏢 The handbook sets out rules for code that is "clean, readable, reusable, easy to refactor and efficient, with few or no errors." | §1, p.4 |
| Maintainability | 🏢 "Providing clients with robust, efficient and maintainable software is central" and writing clean, understandable and maintainable code "is a skill every AmaliTech software engineer must master." SOLID makes software "easier to maintain and extend as a project grows." | §1, p.4; §12, p.28 |
| Testability | 🏢 Tests are central to delivery. Required: 100% statement and branch coverage, meaningful assertions. Prefer instance methods "so behaviour can be replaced and tested." | §9, pp.22–23; §8, p.21 |
| Scalability | The PDF does **not** use the word "scalability". Its only related content is the concurrency chapter (§5, pp.12–13), which covers executors, composing async work and sharing little mutable state. | §5, pp.12–13 |

All other content on this page is ✅ **Industry best practice**.

## Reusability

- ✅ Code is reusable when it has a clear purpose, few dependencies and no hidden assumptions.
- 🏢 §2.2 (p.5) DRY: a single authoritative representation is what other code reuses.
- 🏢 §4.3 (p.10) few parameters and §4.4 (p.10) no side effects make methods easy to call from anywhere.
- ✅ Reuse by composition (call a collaborator) rather than inheritance. See [composition](../composition-over-inheritance/README.md).
- ✅ Do not design for reuse before there is a second user (🏢 YAGNI, §2.2).

## Maintainability

- ✅ Maintainable code is cheap to understand and cheap to change. 🏢 §2.1 (p.5): it "can be read and enhanced by a developer other than its original author".
- 🏢 Names (§3), small functions (§4), formatting (§7) and comments policy (§10) are the day-to-day tools.
- 🏢 §10.2 (p.24): history belongs in version control, not in the source.
- 🏢 §13 (p.32): peer review each iteration and a team lead as quality reviewer before the final pull request merges.

## Testability

- 🏢 §9, p.22: tests must be clean, readable, clear, simple, independent of every other test, fast and repeatable.
- 🏢 §12.5, p.31: inject abstractions so a fake can replace the real thing.
- 🏢 §4.4, p.10: no hidden side effects, so a method can be called in a test without surprises.
- ✅ Hard-to-test code is usually tightly coupled code. Treat a painful test as feedback about the design.

```java
import java.time.Clock;
import java.time.Duration;
import java.time.Instant;

// Testable: time is injected, so a test can fix it.
class TokenExpiry {
    private static final Duration LIFETIME = Duration.ofHours(1);

    private final Clock clock;

    TokenExpiry(Clock clock) {
        this.clock = clock;
    }

    boolean isExpired(Instant issuedAt) {
        return clock.instant().isAfter(issuedAt.plus(LIFETIME));
    }
}
```

## Scalability

The PDF gives no scalability rules. These points are ✅ **Industry best practice**:

- Scalability means the system can handle more load by adding resources, or can grow its codebase and team without slowing down.
- **Code scalability:** low coupling and clear boundaries let more people work in parallel ([architecture](../../05-software-architecture/README.md)).
- **Runtime scalability:** avoid shared mutable state and unbounded thread creation. The PDF's concurrency rules help here:
  - 🏢 §5.1 (p.12): use an executor, not raw threads. Virtual threads make an executor per task cheap for I/O waiting work (Java 21).
  - 🏢 §5.3 (p.13): share as little mutable state as possible; prefer immutable objects; use `java.util.concurrent` types.
- ✅ Measure before optimising. Do not guess where the bottleneck is.

```java
import java.util.concurrent.atomic.AtomicInteger;

// 🏢 official shape (§5.3, p.13)
class VisitCounter {
    private final AtomicInteger visits = new AtomicInteger();

    void recordVisit() {
        visits.incrementAndGet();
    }

    int total() {
        return visits.get();
    }
}
```

## How the principles map to the goals

| Principle | Reusability | Maintainability | Scalability | Testability |
|-----------|:-----------:|:---------------:|:-----------:|:-----------:|
| DRY | ✔ | ✔ | | |
| KISS | | ✔ | | ✔ |
| YAGNI | | ✔ | | |
| Composition over inheritance | ✔ | ✔ | | ✔ |
| Encapsulation | ✔ | ✔ | | ✔ |
| Separation of concerns | ✔ | ✔ | ✔ | ✔ |
| High cohesion, low coupling | ✔ | ✔ | ✔ | ✔ |
| SOLID | ✔ | ✔ | ✔ | ✔ |

The table is ✅ a study aid (our judgement), not part of the PDF.

## Exercises

1. Pick a class in your project and score each of the four goals from 1 to 5. What is the cheapest change that raises the lowest score?
2. Make `TokenExpiry` testable with a fixed clock, and write a test for the boundary instant.
3. Identify one place where mutable shared state limits scalability. Which official rule (§5.3) applies?
4. Why does the PDF say a test that reaches 100% coverage without assertions "does not meet this standard" (§9, p.22)?

---

Back to [Core principles index](../README.md) · Next: [04 — Java coding standards](../../04-java-coding-standards/README.md)

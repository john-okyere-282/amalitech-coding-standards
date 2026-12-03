# §8 Objects and Data Structures (p.21)

> Back to [Official reference](../README.md) · Previous: [§7](../s07-formatting/README.md) · Next: [§9 Test-driven development](../s09-test-driven-development/README.md)

**PDF pages:** 21 · **Changed in this edition:** none called out. The records guidance is Java-specific, as are the examples.

🏢 (p.21) "AmaliTech engineers are required to follow these guidelines:"

## Rules (p.21)

| ID | Rule (official wording) |
|----|-------------------------|
| R8.1 | **Hide internal structure.** Keep fields private and expose behaviour, not data. |
| R8.2 | **Use plain data carriers** (in Java, records) for data that has no behaviour of its own. |
| R8.3 | **Avoid hybrids:** a class that is half object (behaviour) and half data structure (public fields or getters and setters for everything). |
| R8.4 | **Classes should be small and do one thing.** |
| R8.5 | **Keep the number of instance variables small.** |
| R8.6 | **A base class should know nothing about its subclasses.** |
| R8.7 | **Prefer several methods to one method** that is told, through a parameter, which behaviour to select. |
| R8.8 | **Prefer instance methods to static methods,** so behaviour can be replaced and tested. |

All eight rules are on p.21.

## Example (p.21)

BAD: public fields and a static helper that reaches into them.

```java
// not compiled: PDF example (p.21), imports omitted
class Membership {
    public LocalDate startDate;
    public int months;
    public boolean frozen;
}

class MembershipChecker {
    static boolean isActive(Membership membership, LocalDate today) {
        return !membership.frozen
                && !today.isAfter(membership.startDate.plusMonths(membership.months));
    }
}
```

GOOD: private fields, and behaviour next to the data.

```java
// not compiled: PDF example (p.21), imports omitted
final class Membership {
    private final LocalDate startDate;
    private final Period length;
    private boolean frozen;

    Membership(LocalDate startDate, Period length) {
        this.startDate = startDate;
        this.length = length;
    }

    boolean isActiveOn(LocalDate date) {
        return !frozen && !date.isAfter(startDate.plus(length));
    }

    void freeze() {
        frozen = true;
    }
}
```

## Where this is explained in the repository

| Rule | File |
|------|------|
| R8.1 Hide internal structure | [03 Encapsulation](../../03-core-engineering-principles/encapsulation/README.md), [04 Access modifiers](../../04-java-coding-standards/access-modifiers/README.md) |
| R8.2 Records | [04 Null handling and immutability](../../04-java-coding-standards/null-handling-immutability/README.md) |
| R8.3 Hybrids | [03 Encapsulation](../../03-core-engineering-principles/encapsulation/README.md) |
| R8.4, R8.5 Small classes | [02 SRP](../../02-solid-principles/srp/README.md), [09 Case: God class](../../09-practical-code-reviews/04-god-class-srp/README.md), [03 Cohesion and coupling](../../03-core-engineering-principles/cohesion-coupling/README.md) |
| R8.6 Base class | [02 LSP](../../02-solid-principles/lsp/README.md), [03 Composition over inheritance](../../03-core-engineering-principles/composition-over-inheritance/README.md) |
| R8.7 Several methods, not a selector parameter | [09 Case: flag arguments](../../09-practical-code-reviews/01-flag-arguments/README.md), [09 Case: if-else chain](../../09-practical-code-reviews/05-if-else-chain-ocp/README.md) |
| R8.8 Instance over static | [05 Dependency injection](../../05-software-architecture/dependency-injection/README.md), [09 Case: new-ing dependencies](../../09-practical-code-reviews/06-new-ing-dependencies-dip/README.md) |

---

Back: [§7](../s07-formatting/README.md) · Next: [§9 Test-driven development](../s09-test-driven-development/README.md)
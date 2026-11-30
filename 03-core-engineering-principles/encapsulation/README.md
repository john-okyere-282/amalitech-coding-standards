# Encapsulation

> Back to [Core principles](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## What the PDF says

The PDF does not list encapsulation under §2.2 as a principle, but §8 (p.21) sets mandatory rules that are encapsulation in practice. 🏢 **Official Amalitech (§8, p.21):** "AmaliTech engineers are required to follow these guidelines":

- 🏢 Hide internal structure. Keep fields private and expose behaviour, not data.
- 🏢 Use plain data carriers (in Java, records) for data that has no behaviour of its own.
- 🏢 Avoid hybrids: a class that is half object (behaviour) and half data structure (public fields, or getters and setters for everything).
- 🏢 Classes should be small and do one thing.
- 🏢 Keep the number of instance variables small.
- 🏢 A base class should know nothing about its subclasses.
- 🏢 Prefer several methods to one method that is told, through a parameter, which behaviour to select.
- 🏢 Prefer instance methods to static methods, so behaviour can be replaced and tested.

## In simple English

A vending machine hides its coins and motors. You press a button (behaviour), and you cannot reach in and take the money. A class should do the same: callers use methods, they do not reach into fields.

## Why it matters

- ✅ **Industry best practice:** The class can protect its own rules (for example "a frozen membership is not active"). Public fields let anyone break them.
- ✅ **Industry best practice:** You can change the internal representation without changing callers.

## BAD

The official bad example (§8, p.21), self-contained:

```java
import java.time.LocalDate;

class MembershipBad {
    public LocalDate startDate;
    public int months;
    public boolean frozen;
}

class MembershipChecker {
    static boolean isActive(MembershipBad membership, LocalDate today) {
        return !membership.frozen
                && !today.isAfter(membership.startDate.plusMonths(membership.months));
    }
}
```

### What is wrong?

Fields are public. Any code can set `months` to a negative number or flip `frozen`. The rule "is this membership active?" lives outside the class, in a static helper, so the data and its behaviour are separated. 🏢 The PDF tells you to avoid hybrids with public fields, and to prefer instance methods to static ones so behaviour can be replaced and tested (§8, p.21).

## GOOD

The official good example (§8, p.21):

```java
import java.time.LocalDate;
import java.time.Period;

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

### What improved?

- 🏢 Fields are private; the class exposes behaviour (`isActiveOn`, `freeze`), not raw data (§8).
- 🏢 The rule moved into the class and is an instance method, so it can be replaced and tested.
- ✅ `startDate` and `length` are `final`, so the object cannot be put into an inconsistent state after construction. The PDF's example does this, and the benefit is our explanation.

## Objects vs data structures

| Kind | Use | Official guidance |
|------|-----|-------------------|
| Object | Hides data, exposes behaviour | 🏢 §8 p.21 |
| Plain data carrier | No behaviour of its own: use a `record` | 🏢 §8 p.21 |
| Hybrid | Half and half: avoid | 🏢 §8 p.21 |

```java
// A data carrier: a record is the official choice (§8, p.21)
record DialogSpec(String title, String body) {}
```

## Getters and setters are not encapsulation

- 🏢 **Official Amalitech (§8, p.21):** Avoid "getters and setters for everything".
- ✅ **Industry best practice:** Ask "tell, don't ask": instead of `if (account.getBalance() > amount) account.setBalance(...)`, write `account.withdraw(amount)` and let the class enforce the rule.

```java
class Account {
    private long balanceInCents;

    Account(long balanceInCents) {
        this.balanceInCents = balanceInCents;
    }

    void withdraw(long amountInCents) {
        if (amountInCents <= 0 || amountInCents > balanceInCents) {
            throw new IllegalArgumentException("Invalid withdrawal");
        }
        balanceInCents -= amountInCents;
    }

    long balanceInCents() {
        return balanceInCents;
    }
}
```

## Exercises

1. Find a class with public fields in your project. Make them private and move the behaviour in.
2. Identify a "hybrid" class: lots of getters/setters plus some logic. Which logic belongs inside?
3. Which fields in `Membership` can be `final`, and which cannot? Why?
4. Convert a plain data class with only getters/setters into a `record`.

---

Next: [Separation of concerns](../separation-of-concerns/README.md)

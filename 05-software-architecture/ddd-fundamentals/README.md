# Domain-Driven Design (DDD) Fundamentals

> Back to [Architecture](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Status

⚠️ The PDF does not mention Domain-Driven Design. Everything below is ✅ **Industry best practice** (Eric Evans, *Domain-Driven Design*, 2003; Vaughn Vernon, *Implementing Domain-Driven Design*, 2013).

Official rules that fit DDD's tactical building blocks:

- 🏢 §8, p.21: hide internal structure; keep fields private and expose behaviour, not data. Avoid hybrids. Use records for plain data.
- 🏢 §3.1–3.2, pp.6: names should be descriptive and not misleading. DDD's "ubiquitous language" asks for the same, using the business's words.
- 🏢 §12.1, p.28: one reason to change per class.

## Core ideas in simple English

| Term | Meaning | Java shape |
|------|---------|-----------|
| Ubiquitous language | Developers and domain experts use the same words, and the code uses those words | Class and method names such as `Booking`, `cancel`, `Refund` |
| Entity | An object with an identity that persists as its data changes | Class with an `id`, mutable through behaviour methods |
| Value object | Defined by its values, no identity, immutable | `record` |
| Aggregate | A cluster of entities and value objects treated as one unit for changes; has one root | Root class that guards the invariants |
| Repository | Collection-like interface to load and save aggregates | Interface in the domain, implementation outside |
| Domain service | A business operation that does not naturally belong to one entity | Stateless class with domain logic |
| Domain event | A fact that happened in the domain | `record SeatReserved(...)` |
| Bounded context | A boundary within which one model and one language apply | Module or service |

## Value object: a record

🏢 Records are the official choice for plain data (§8, p.21).

```java
import java.util.Currency;

record Money(long amountInMinorUnits, Currency currency) {
    Money {
        if (amountInMinorUnits < 0) {
            throw new IllegalArgumentException("Amount must not be negative");
        }
        java.util.Objects.requireNonNull(currency, "currency is required");
    }

    Money plus(Money other) {
        requireSameCurrency(other);
        return new Money(amountInMinorUnits + other.amountInMinorUnits, currency);
    }

    private void requireSameCurrency(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("Currency mismatch");
        }
    }
}
```

Why: `long` or `double` alone cannot say which currency, or forbid negatives. A `Money` type carries the rule. (✅ This avoids "primitive obsession".)

## Entity and aggregate root

```java
import java.util.ArrayList;
import java.util.List;

final class Booking {
    private final String id;
    private final int capacity;
    private final List<String> attendees = new ArrayList<>();
    private boolean cancelled;

    Booking(String id, int capacity) {
        this.id = id;
        this.capacity = capacity;
    }

    String id() {
        return id;
    }

    // The aggregate root enforces the invariant: attendees never exceed capacity
    void addAttendee(String name) {
        if (cancelled) {
            throw new IllegalStateException("Booking is cancelled");
        }
        if (attendees.size() >= capacity) {
            throw new IllegalStateException("Booking is full");
        }
        attendees.add(name);
    }

    void cancel() {
        cancelled = true;
    }

    int attendeeCount() {
        return attendees.size();
    }

    // identity-based equality: two Booking objects with the same id are the same booking
    @Override
    public boolean equals(Object other) {
        return other instanceof Booking booking && booking.id.equals(id);
    }

    @Override
    public int hashCode() {
        return id.hashCode();
    }
}
```

- 🏢 The fields are private and the behaviour is exposed (§8, p.21).
- ✅ Callers cannot reach `attendees` and add past the capacity, because there is no getter that returns the live list.

## Repository

```java
import java.util.Optional;

interface BookingRepository {
    Optional<Booking> findById(String id);
    void save(Booking booking);
}

// Stub so this block compiles. The full Booking aggregate is shown above.
final class Booking {}
```

✅ The interface lives with the domain; the JPA, JDBC or in-memory implementation lives in infrastructure. 🏢 This is DIP (§12.5, p.31).

## Bounded contexts

✅ In a large system the word "Customer" means different things to Sales (leads, discounts) and to Support (tickets, SLA). One shared `Customer` class tries to satisfy both and satisfies neither. Give each context its own model and translate at the boundary. See [composition and boundaries](../composition-boundaries/README.md).

## When to use DDD (✅)

- Use the tactical parts (value objects, small aggregates, repositories) in any project with real business rules.
- Use strategic parts (bounded contexts, context maps) when many teams or large domains are involved.
- Skip heavy DDD for simple CRUD. 🏢 KISS and YAGNI, §2.2, p.5.

## Common mistakes (✅)

| Mistake | Effect |
|---------|--------|
| Entities that are only getters and setters | Rules leak into services. 🏢 PDF warns against such hybrids (§8, p.21). |
| Huge aggregates | Locking and performance problems; keep aggregates small |
| Referencing other aggregates by object | Reference by id instead |
| Skipping the domain experts | The language never becomes shared |

## Exercises

1. Pick a domain term from your project. Is the class name the same as the word the business uses?
2. Replace a `String email` field with an `Email` record that validates in its constructor.
3. Find one invariant ("never more than N", "never negative") and place it inside the class that owns the data.
4. Draw a boundary between two meanings of the same word in a system you know.

---

Next: [Composition and boundaries](../composition-boundaries/README.md)

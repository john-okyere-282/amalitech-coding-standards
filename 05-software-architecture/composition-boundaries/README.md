# Composition and Boundaries

> Back to [Architecture](../README.md) · Related: [Composition over inheritance](../../03-core-engineering-principles/composition-over-inheritance/README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Status

🏢 **Official Amalitech:**

- §2.2, p.5: "Composition over inheritance: design types around what they do, not what they are. Prefer holding a collaborator to extending a class."
- §11.1, p.26: organise packages by feature or by layer, and keep to the choice.
- §12.4, pp.30–31 (ISP) and §12.5, p.31 (DIP): narrow interfaces, depend on abstractions.
- §8, p.21: hide internal structure; a base class knows nothing about its subclasses.

Everything about module boundaries, public APIs and anti-corruption layers is ✅ **Industry best practice**; the PDF does not mention them.

## Composition at architecture scale

Objects are composed from collaborators. Applications are composed from modules. The same rule applies: **hold a narrow interface to what you need; do not reach inside.**

```java
import java.util.List;

interface PricingService {
    long priceInCents(String sku, int quantity);
}

interface StockService {
    boolean isAvailable(String sku, int quantity);
}

class CheckoutFlow {
    private final PricingService pricing;
    private final StockService stock;

    CheckoutFlow(PricingService pricing, StockService stock) {
        this.pricing = pricing;
        this.stock = stock;
    }

    long total(List<String> skus) {
        long total = 0;
        for (String sku : skus) {
            if (!stock.isAvailable(sku, 1)) {
                throw new IllegalStateException("Out of stock: " + sku);
            }
            total += pricing.priceInCents(sku, 1);
        }
        return total;
    }
}
```

`CheckoutFlow` composes two collaborators through small interfaces. It does not know how pricing or stock are implemented, or whether they are in-process or remote.

## What is a boundary?

A boundary is a line that code on one side may cross only through a defined interface. Examples:

| Boundary | Defined by (✅) |
|----------|----------------|
| Class | `private` members |
| Package / feature | Package-private classes plus a small public API |
| Module | Java module (`module-info.java`) or a separate Gradle/Maven module |
| Service | Network API |
| Bounded context (DDD) | Separate model, with translation at the edge |

🏢 The PDF's boundary rule at class level: "Keep fields private and expose behaviour, not data" (§8, p.21).

## Keep boundaries narrow

```java
// A feature's public face: one interface and one factory. Everything else stays package-private.
interface Bookings {
    String book(String customerId, String eventId);
}

final class BookingsFactory {
    private BookingsFactory() {
    }

    static Bookings create() {
        return new DefaultBookings(); // DefaultBookings is package-private and hidden
    }
}

class DefaultBookings implements Bookings {
    public String book(String customerId, String eventId) {
        return customerId + ":" + eventId;
    }
}
```

✅ Other features depend on `Bookings` only. They cannot depend on `DefaultBookings` if it is package-private in a separate package.

(Here all three types share one file for the example. In real code, each public type has its own file. 🏢 One top-level class per file, §11.1, p.26.)

## Translate at the edge (✅ anti-corruption layer)

When your code consumes another team's API or a legacy system, do not let their model spread through your domain. Convert at the boundary.

```java
record ExternalCustomerDto(String cust_nm, String cust_stat) {}

record Customer(String name, boolean active) {}

class CustomerTranslator {
    Customer toDomain(ExternalCustomerDto dto) {
        return new Customer(dto.cust_nm(), "A".equals(dto.cust_stat()));
    }
}
```

🏢 In your own code, naming follows the PDF's rules (lowerCamelCase fields, §3.5, p.7). The `cust_nm` snake-case names appear here only to represent a foreign API you do not control. Translating them stops their style from leaking into your domain.

## Dependency direction between modules (✅)

- Depend on stable abstractions, not on volatile details (🏢 DIP, §12.5).
- No cycles between packages or modules. If A depends on B, B must not depend on A.
- Shared "common" modules grow without limit. Share only well-defined types.

## Composition vs inheritance at module level (✅)

| Inheritance-like (avoid) | Composition-like (prefer) |
|--------------------------|---------------------------|
| Module extends a "base application" and overrides | Module is wired to others by interfaces |
| Everything depends on a shared `BaseService` | Each service holds the collaborators it needs |
| Behaviour hidden in a superclass chain | Behaviour visible in constructor parameters |

## Exercises

1. List the public classes in one of your packages. Which could be package-private?
2. Find a package cycle in your project (IDEs and tools like jdeps can show them). Break it with an interface.
3. Write a translator for a legacy DTO in your system.
4. Which official rule says a base class should know nothing about its subclasses, and what does it imply for module boundaries?

---

Back to [Architecture](../README.md) · Next: [06 — Testing standards](../../06-testing-standards/README.md)

# Unit and Integration Tests

> Back to [Testing](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## What the PDF says

- 🏢 **§9, p.22:** AmaliTech requires 100% coverage of statements and branches. Tests must be clean, readable, clear, simple, independent, fast and repeatable.
- 🏢 **§9, p.23:** The team documents a testing methodology before the project begins, "covering manual, unit, integration and regression testing, and the tools to be used". It must be followed throughout.

The PDF does not define the terms "unit test" or "integration test", give ratios, or choose tools. Definitions below are ✅ **Industry best practice**.

## Unit test (✅)

Tests one small piece (a class or a method) in isolation. Collaborators are replaced by fakes or mocks. Runs in milliseconds, no network or disk.

🏢 This fits the official qualities **fast**, **independent** and **repeatable** (§9, p.22) naturally.

```java
class Discount {
    private static final int SENIOR_AGE = 60;

    int percentFor(int age) {
        return age >= SENIOR_AGE ? 20 : 0;
    }
}
```

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.Test;

class DiscountTest {
    private final Discount discount = new Discount();

    @Test
    void seniorsGetTwentyPercent() {
        assertEquals(20, discount.percentFor(60));
    }

    @Test
    void youngerCustomersGetNoDiscount() {
        assertEquals(0, discount.percentFor(59));
    }
}

// Stub so this block compiles. Discount is the class shown above.
class Discount {
    int percentFor(int age) { return age >= 60 ? 20 : 0; }
}
```

This pair covers both branches of the conditional (🏢 statement and branch coverage, §9, p.22) and each assertion would fail if the logic were wrong (🏢 meaningful assertions, §9, p.22).

## Integration test (✅)

Tests several pieces working together, or a piece with a real external system (database, message broker, HTTP server). Checks that the wiring and the contracts between parts work.

| Aspect | Unit | Integration |
|--------|------|-------------|
| Scope | One class | Several classes or a real dependency |
| Speed | Milliseconds | Seconds |
| External systems | Replaced with fakes | Real (or realistic) |
| Failure tells you | Which method is wrong | That parts do not work together |
| Count | Many | Fewer |

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

interface ProductRepository {
    void save(String name);
    Optional<String> find(String name);
}

class InMemoryProductRepository implements ProductRepository {
    private final List<String> names = new ArrayList<>();

    public void save(String name) {
        names.add(name);
    }

    public Optional<String> find(String name) {
        return names.stream().filter(name::equals).findFirst();
    }
}

class CatalogService {
    private final ProductRepository repository;

    CatalogService(ProductRepository repository) {
        this.repository = repository;
    }

    boolean register(String name) {
        if (repository.find(name).isPresent()) {
            return false;
        }
        repository.save(name);
        return true;
    }
}
```

```java
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

import org.junit.jupiter.api.Test;

// Service + repository wired together (no mocks)
class CatalogIntegrationTest {
    @Test
    void registeringTheSameProductTwiceIsRejected() {
        CatalogService service = new CatalogService(new InMemoryProductRepository());

        assertTrue(service.register("pen"));
        assertFalse(service.register("pen"));
    }
}

// Stubs so this block compiles. These types are shown above.
interface ProductRepository {
    void save(String name);
    java.util.Optional<String> find(String name);
}
class InMemoryProductRepository implements ProductRepository {
    private final java.util.List<String> names = new java.util.ArrayList<>();
    public void save(String name) { names.add(name); }
    public java.util.Optional<String> find(String name) { return names.stream().filter(name::equals).findFirst(); }
}
class CatalogService {
    private final ProductRepository repository;
    CatalogService(ProductRepository repository) { this.repository = repository; }
    boolean register(String name) {
        if (repository.find(name).isPresent()) { return false; }
        repository.save(name);
        return true;
    }
}
```

✅ In a real project the repository would be a JPA or JDBC class and the test would use a real database in a container (for example Testcontainers). An in-memory fake as above is a lightweight "narrow integration" test.

## Regression tests

🏢 The PDF names regression testing in the methodology (§9, p.23). ✅ Industry practice: when a bug is found, write a test that fails because of it, fix it, and keep the test. The same bug then cannot return unnoticed.

## Test pyramid (✅)

```text
        /\          few: end-to-end (slow, brittle)
       /  \
      /----\        some: integration
     /      \
    /--------\      many: unit (fast, focused)
```

The PDF does not give ratios. Many fast unit tests plus a smaller number of integration tests is the common guide.

## Where tests live (✅)

- Maven/Gradle default: `src/test/java`, mirroring the package of the class under test.
- Unit tests: `*Test`. Integration tests: `*IT` or `*IntegrationTest`, run by a separate build phase (Maven Failsafe) so the fast unit suite stays fast. 🏢 "Fast" is an official requirement (§9, p.22).

## Choosing between them

| Question | Use |
|----------|-----|
| Does this branch of logic work? | Unit |
| Do these two classes agree on their contract? | Integration |
| Does my SQL really return what I expect? | Integration with a real database |
| Does the whole feature work from the outside? | End-to-end, sparingly |

## Exercises

1. Write unit tests for both branches of `Discount.percentFor`, then check that each assertion would fail if `>=` became `>`. (That is the mutation idea behind PIT, 🏢 §9 p.22.)
2. Add a unit test for `CatalogService.register` using a hand-written fake that records `save` calls.
3. Write a regression test for a bug you fixed recently.
4. Who must agree the testing methodology, and when? (🏢 §9, p.23.)

---

Next: [Naming and AAA](../naming-aaa/README.md)

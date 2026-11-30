# Null Handling and Immutability

> Back to [Java standards](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## What the PDF says

The PDF has no chapter on null handling. Related official statements:

| Statement | Source |
|-----------|--------|
| Prefer immutable objects (records, `final` fields) for data passed between threads. | 🏢 §5.3, p.13 |
| Use plain data carriers (records) for data without behaviour. | 🏢 §8, p.21 |
| Constants are `static final` and **deeply immutable**. | 🏢 §3.5, p.7 |
| `List.copyOf(rules)` is used in a constructor to hold an immutable copy. | 🏢 §12.2, p.29 (example) |
| `Optional<String>` is the return type of `RegistrationRule.check`; `Optional.empty()` means "no problem". | 🏢 §12.2, p.29 (example) |
| Null checks appear in the examples, for example `if (user == null || ...)` and `page == null ? notFound(...)`. | 🏢 §4.1 p.8, §7.6 p.19 (examples only, no rule) |
| `final class Membership` with `private final` fields. | 🏢 §8, p.21 (example) |

The PDF does **not** state a null policy (no "never return null" or "use Optional everywhere"). The rules below are ✅ **Industry best practice**.

## Null handling

### Prefer not returning null (✅)

```java
import java.util.List;
import java.util.Optional;

class UserDirectory {
    private final List<String> names = List.of("Ama", "Kofi");

    // BAD: caller must remember to check
    String findBad(String prefix) {
        for (String name : names) {
            if (name.startsWith(prefix)) {
                return name;
            }
        }
        return null;
    }

    // GOOD: absence is part of the type
    Optional<String> find(String prefix) {
        return names.stream().filter(name -> name.startsWith(prefix)).findFirst();
    }

    // GOOD: empty collection instead of null
    List<String> findAll(String prefix) {
        return names.stream().filter(name -> name.startsWith(prefix)).toList();
    }
}
```

### Validate at the boundary (✅)

```java
import java.util.Objects;

class Customer {
    private final String name;

    Customer(String name) {
        this.name = Objects.requireNonNull(name, "name is required");
    }

    String name() {
        return name;
    }
}
```

Fail fast in the constructor, and the rest of the class does not need null checks.

### Optional guidelines (✅)

| Do | Do not |
|----|--------|
| Use `Optional` as a **return type** to show "may be absent" | Use `Optional` for fields or parameters |
| Use `map`, `orElse`, `orElseThrow`, `ifPresent` | Call `get()` without checking |
| Return `Optional.empty()` | Return `null` from a method that returns `Optional` |

```java
import java.util.Optional;

class OptionalUse {
    String greeting(Optional<String> name) {
        return "Hello " + name.map(String::trim).orElse("guest");
    }
}
```

(Passing `Optional` as a parameter is shown here only to compile an example of its methods. ✅ Prefer an overload or a nullable parameter documented at the boundary.)

### Safe string comparison

🏢 The PDF itself uses `"Valid Password".equals(phrase)` (§4.4, p.10): put the known non-null literal on the left so a null `phrase` does not throw.

## Immutability

### Why (✅ industry; 🏢 the concurrency reason is official, §5.3, p.13)

- An immutable object can be shared freely between threads.
- It cannot be left half-updated. There are no setters to call in the wrong order.
- It can be a map key or a cached value safely.

### Records for data

🏢 **Official Amalitech (§8, p.21):** use records for plain data carriers.

```java
import java.time.LocalDate;
import java.util.List;

record Booking(String id, LocalDate date, List<String> seats) {
    Booking {
        if (id == null || id.isBlank()) {
            throw new IllegalArgumentException("id is required");
        }
        seats = List.copyOf(seats); // a record holding a List needs a defensive copy
    }
}
```

✅ A record is *shallowly* immutable. If a component is a mutable object (a `List`, a `Date`), copy it in the compact constructor as above.

### Final class with final fields

```java
import java.time.LocalDate;
import java.time.Period;

final class Subscription {
    private final LocalDate start;
    private final Period length;

    Subscription(LocalDate start, Period length) {
        this.start = start;
        this.length = length;
    }

    Subscription extendedBy(Period extra) {
        return new Subscription(start, length.plus(extra)); // returns a new object
    }

    LocalDate endsOn() {
        return start.plus(length);
    }
}
```

### Immutable collections

```java
import java.util.List;
import java.util.Map;
import java.util.Set;

class Immutables {
    static final List<String> DAYS = List.of("MON", "TUE");
    static final Set<String> ROLES = Set.of("ADMIN", "USER");
    static final Map<String, Integer> LIMITS = Map.of("free", 3, "pro", 30);
}
```

- ✅ `List.of`, `Set.of`, `Map.of` reject `null` elements, and throw `UnsupportedOperationException` on mutation.
- 🏢 Only these immutable collections are properly named `UPPER_SNAKE_CASE` constants, because the PDF says constants must be "deeply immutable" (§3.5, p.7).

## When mutable is fine

- ✅ Local variables and builders that do not escape the method.
- 🏢 The PDF's own `Membership` has a mutable `frozen` field changed by `freeze()` (§8, p.21): behaviour-bearing objects may change state when the change is controlled by their own methods.

## Exercises

1. Replace a method that returns `null` with `Optional` or an empty collection. Update the callers.
2. Convert a data class with getters and setters into a record. Add a compact constructor that validates.
3. Why is `record R(List<String> items)` not truly immutable without a copy?
4. Which official section says to prefer immutable objects between threads?

---

Next: [Method design](../method-design/README.md)

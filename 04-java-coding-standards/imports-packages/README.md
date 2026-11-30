# Imports and Packages

> Back to [Java standards](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official rules

All from 🏢 **Official Amalitech (§11.1, p.26)**, which adopts the Google Java Style Guide for Java-specific rules:

| Rule | Source |
|------|--------|
| One top-level class per file, named after the class | 🏢 §11.1 p.26 |
| File order: licence (if any), `package` statement, imports, then the class | 🏢 §11.1 p.26 |
| Package names: lower case, reversed domain, no underscores | 🏢 §11.1 p.26, §3.5 p.7 |
| Organise packages by feature or by layer as the project team agrees, and keep to the choice | 🏢 §11.1 p.26 |
| No wildcard imports | 🏢 §11.1 p.26 |
| Static imports and other imports in two separate blocks, each in ASCII order | 🏢 §11.1 p.26 |

🏢 The PDF also says (p.3) that its examples omit imports to stay short. Real files must have them.

## File layout example

```java
package com.amalitech.cinema.pricing;

import java.math.BigDecimal;
import java.time.DayOfWeek;

class TicketPricer {
    private static final BigDecimal WEEKEND_SURCHARGE = new BigDecimal("10.00");

    private final BigDecimal basePrice;

    TicketPricer(BigDecimal basePrice) {
        this.basePrice = basePrice;
    }

    BigDecimal priceFor(DayOfWeek day) {
        return isWeekend(day) ? basePrice.add(WEEKEND_SURCHARGE) : basePrice;
    }

    private boolean isWeekend(DayOfWeek day) {
        return day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY;
    }
}
```

The official version (§7.2, p.17) declares the class `public`; it is shown package-private here only so the snippet compiles in any file name. In a real project, a `public` class lives in a file with the same name (🏢 §11.1: "named after the class").

## Wildcards

```java
// BAD (§11.1): wildcard import
import java.util.*;

class WildcardBad {
    List<String> names = new ArrayList<>();
}
```

```java
// GOOD: explicit imports, ASCII order
import java.util.ArrayList;
import java.util.List;

class WildcardGood {
    List<String> names = new ArrayList<>();
}
```

**What is wrong with wildcards?** 🏢 They are forbidden by the PDF. ✅ Reasons from industry experience: readers cannot see where a class comes from, and two wildcard imports can collide (`java.util.*` and `java.awt.*` both contain `List`).

## Static imports

🏢 **Official Amalitech (§11.1, p.26):** Static imports go in a separate block from other imports; each block in ASCII order.

```java
import static java.util.stream.Collectors.toList;

import java.util.List;

class StaticImports {
    List<Integer> doubled(List<Integer> numbers) {
        return numbers.stream().map(n -> n * 2).collect(toList());
    }
}
```

The order of the two blocks is not stated in the PDF. ✅ The Google Java Style Guide (which §11.1 adopts) puts the static block first, then a blank line, then the non-static block, as shown above. Configure your formatter to match and stay consistent.

## Package layout

- 🏢 **Official Amalitech (§3.5, p.7):** `com.amalitech.booking`, `com.amalitech.booking.seating`.
- 🏢 **Official Amalitech (§11.1, p.26):** organise **by feature or by layer**; the team decides and keeps to it.

| Style | Looks like | ✅ Trade-off |
|-------|-----------|--------------|
| By feature | `booking/`, `payment/`, `user/` each with its own controller, service, repository | Related code is together. Easier to extract a module. |
| By layer | `controller/`, `service/`, `repository/` | Familiar. Related code is spread across the tree. |

✅ **Industry best practice:** Prefer package-private classes inside a feature package so only a small public API is visible. This is encapsulation applied to packages (see [access modifiers](../access-modifiers/README.md)).

## Avoid

- ✅ Cyclic dependencies between packages.
- ✅ A package named `util`, `common` or `misc` that collects unrelated code. (🏢 Related: noise words in §3.5, p.7.)
- ✅ Unused imports (the IDE can optimise imports on save).

## Exercises

1. Replace every wildcard import in a file with explicit imports. Which classes did you actually use?
2. Choose "by feature" or "by layer" for a small project and write the decision in its README (the PDF requires the team to agree and keep to it).
3. Why does the PDF say "one top-level class per file"? What would break if two public classes shared a file?
4. Configure your IDE to fail on unused imports and wildcard imports.

---

Next: [Access modifiers](../access-modifiers/README.md)

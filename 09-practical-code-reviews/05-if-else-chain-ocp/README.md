# Review Case 5: If-Else Chain and the Open-Closed Principle

> Back to [Practical code reviews](../README.md) · Previous: [God class and SRP](../04-god-class-srp/README.md) · Next: [new-ing dependencies and DIP](../06-new-ing-dependencies-dip/README.md)

| | |
|---|---|
| **Official rules** | 🏢 §12.2 OCP (p.29) · 🏢 §8 "Prefer several methods to one method that is told, through a parameter, which behaviour to select" (p.21) · 🏢 §4.2 One thing (p.9) · 🏢 §3.4 Magic numbers (p.6) |
| **Smell** | A chain of `if / else if` or a `switch` on a type or code that grows with every feature |
| **Difficulty** | Medium |

## The code under review

A delivery cost calculator that grows with every new delivery type.

```java
class DeliveryCostBad {
    double costFor(String type, double weightKg) {
        if (type.equals("STANDARD")) {
            return 5 + weightKg * 0.5;
        } else if (type.equals("EXPRESS")) {
            return 15 + weightKg * 1.2;
        } else if (type.equals("PICKUP")) {
            return 0;
        } else {
            throw new IllegalArgumentException("Unknown delivery type " + type);
        }
    }
}
```

The PDF shows the same shape for validation rules (§12.2, p.29): `RegistrationValidator.validate` checks the email, then the age, and a comment says "every new rule means editing this method".

## What is wrong?

1. **Every new delivery type means editing `costFor`.** Working, tested code is reopened each time, and each edit can break the other branches.
2. **The type is a string.** A typo (`"EXPRES"`) fails only at run time.
3. **The method does more than one thing as it grows.** It knows every price list (🏢 §4.2, p.9).
4. **Magic numbers** (`5`, `0.5`, `15`, `1.2`) have no names (§3.4, p.6).
5. **The chain gets copied.** The same `if` ladder tends to reappear in the invoice, the label printer and the report. Adding a type then means finding all of them.
6. **Tests grow with the chain.** Each branch needs its own cases in the same class.

## Principle violated

- 🏢 **§12.2, p.29:** "Software entities (classes, modules, methods) should be open for extension but closed for modification: you can add new behaviour without changing code that already works."
- 🏢 **§8, p.21:** prefer several methods to one that is told which behaviour to select.
- 🏢 **§4.2, p.9** and **§3.4, p.6**, as above.

## Why it is a problem

| Problem | Effect |
|---------|--------|
| Frequent edits to a central method | Regressions in existing behaviour, merge conflicts |
| Knowledge is scattered | The same chain exists in several classes |
| Hard to test in isolation | One huge method with many branches |
| Hard to extend from outside | A plugin or another team cannot add a type without editing your class |

## How to fix it

1. Identify what **varies**: here, how a delivery type computes its cost.
2. Put that behaviour behind an interface, `DeliveryOption`, with one method.
3. Write one small class (or enum constant) per type. Each owns its constants.
4. The calculator receives the available options through its constructor (🏢 DIP, §12.5, p.31) and no longer knows any type by name.
5. A new type is a new class. Nothing existing changes. (Pattern: Strategy.)
6. If the set of types is **fixed and closed** (for example `sealed` interface with a handful of cases), a `switch` over a sealed type is also acceptable, because the compiler forces you to update it. Choose the strategy approach when the set is open or grows often.

## Improved implementation

```java
import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

interface DeliveryOption {
    String code();

    BigDecimal costFor(BigDecimal weightKg);
}

class StandardDelivery implements DeliveryOption {
    private static final BigDecimal BASE_FEE = new BigDecimal("5.00");
    private static final BigDecimal PER_KG = new BigDecimal("0.50");

    @Override
    public String code() {
        return "STANDARD";
    }

    @Override
    public BigDecimal costFor(BigDecimal weightKg) {
        return BASE_FEE.add(PER_KG.multiply(weightKg));
    }
}

class ExpressDelivery implements DeliveryOption {
    private static final BigDecimal BASE_FEE = new BigDecimal("15.00");
    private static final BigDecimal PER_KG = new BigDecimal("1.20");

    @Override
    public String code() {
        return "EXPRESS";
    }

    @Override
    public BigDecimal costFor(BigDecimal weightKg) {
        return BASE_FEE.add(PER_KG.multiply(weightKg));
    }
}

class PickupDelivery implements DeliveryOption {
    @Override
    public String code() {
        return "PICKUP";
    }

    @Override
    public BigDecimal costFor(BigDecimal weightKg) {
        return BigDecimal.ZERO;
    }
}

class DeliveryCostCalculator {
    private final List<DeliveryOption> options;

    DeliveryCostCalculator(List<DeliveryOption> options) {
        this.options = List.copyOf(options);
    }

    BigDecimal costFor(String code, BigDecimal weightKg) {
        return find(code)
                .orElseThrow(() -> new IllegalArgumentException("Unknown delivery type " + code))
                .costFor(weightKg);
    }

    private Optional<DeliveryOption> find(String code) {
        return options.stream().filter(option -> option.code().equals(code)).findFirst();
    }
}
```

Adding a type is now an addition only:

```java
import java.math.BigDecimal;

class DroneDelivery implements DeliveryOption {
    private static final BigDecimal FLAT_FEE = new BigDecimal("25.00");

    @Override
    public String code() {
        return "DRONE";
    }

    @Override
    public BigDecimal costFor(BigDecimal weightKg) {
        return FLAT_FEE;
    }
}

interface DeliveryOption {
    String code();

    BigDecimal costFor(BigDecimal weightKg);
}
```

`DeliveryCostCalculator` is unchanged. Only the place that builds the list (for example the application wiring) passes `new DroneDelivery()` too.

What improved:

- The calculator is **closed for modification, open for extension** (🏢 §12.2).
- Each class has one job and named constants (🏢 §4.2, §3.4, SRP §12.1).
- Each pricing rule is tested by itself.
- An unknown code still fails loudly (🏢 §6.1, p.14: no silent fallback).

### The official variant: validation rules

This is the PDF's good example (§12.2, p.29), made self-contained.

```java
import java.util.List;
import java.util.Optional;

record Registration(String email, int age) {}

interface RegistrationRule {
    Optional<String> check(Registration registration);
}

class RegistrationValidator {
    private final List<RegistrationRule> rules;

    RegistrationValidator(List<RegistrationRule> rules) {
        this.rules = List.copyOf(rules);
    }

    List<String> validate(Registration registration) {
        return rules.stream()
                .map(rule -> rule.check(registration))
                .flatMap(Optional::stream)
                .toList();
    }
}

class MinimumAgeRule implements RegistrationRule {
    private static final int MINIMUM_AGE = 16;

    @Override
    public Optional<String> check(Registration registration) {
        return registration.age() < MINIMUM_AGE
                ? Optional.of("Members must be at least " + MINIMUM_AGE)
                : Optional.empty();
    }
}
```

"A new rule is a new class passed to the validator; `RegistrationValidator` itself does not change." (§12.2, p.29)

## When not to apply OCP

- ✅ Two branches that will never change: an `if` is simpler. 🏢 KISS and YAGNI (§2.2, p.5).
- ✅ Do not build an interface for a variation that has not happened yet. Refactor when the second or third case appears.

## Sample review comment

> `costFor` is an `if / else if` ladder over a `String` type, and each new delivery option will reopen it (§12.2, p.29). Please introduce a `DeliveryOption` interface with one implementation per type and inject the list into the calculator. Name the fee constants (§3.4).

## Try it yourself

1. Add a `SameDayDelivery` option to the improved design. Which existing classes change?
2. Write a test that `DeliveryCostCalculator` rejects an unknown code. Which official section explains why it must not silently return zero?
3. Rewrite the chain with a `sealed interface` and a `switch` expression. Compare it with the strategy approach.
4. Find an `if / else if` or `switch` on a type in your code. Is the set of types open or closed?

---

Next: [new-ing dependencies and DIP](../06-new-ing-dependencies-dip/README.md)

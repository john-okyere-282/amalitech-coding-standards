# O — Open-Closed Principle (OCP)

> Back to [SOLID](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official statement

🏢 **Official Amalitech (§12.2, p.29):** Software entities (classes, modules, methods) should be open for extension but closed for modification: you can add new behaviour without changing code that already works.

## In simple English

Think of a power strip. You can plug in a new device without opening the wall and rewiring the building. In code, a new requirement should usually mean *adding* a new class, not *editing* a method that already works and has been tested.

## Why it matters

- ✅ **Industry best practice:** Every edit to working code risks breaking it. Adding code beside it is safer.
- ✅ **Industry best practice:** Tested code stays tested. Only the new class needs new tests.
- 🏢 **Official Amalitech (§12.2, p.29):** "Every new rule means editing this method" is the problem the official example points out.

## BAD

The official bad example (§12.2, p.29), made self-contained:

```java
import java.util.ArrayList;
import java.util.List;

record Registration(String email, int age) {}

class RegistrationValidatorBad {
    List<String> validate(Registration registration) {
        List<String> problems = new ArrayList<>();
        if (registration.email() == null || !registration.email().contains("@")) {
            problems.add("A valid email address is required");
        }
        if (registration.age() < 16) {
            problems.add("Members must be at least 16");
        }
        // every new rule means editing this method
        return problems;
    }
}
```

### What is wrong?

Each new rule (phone number, country, terms accepted) adds another `if` here. The method keeps growing. Every change re-tests all existing rules, and two developers adding different rules edit the same lines and cause merge conflicts.

## GOOD

The official good example (§12.2, p.29): each rule is a class that implements a small interface, and the validator receives the list of rules.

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

    public Optional<String> check(Registration registration) {
        return registration.age() < MINIMUM_AGE
                ? Optional.of("Members must be at least " + MINIMUM_AGE)
                : Optional.empty();
    }
}

class EmailRule implements RegistrationRule {
    public Optional<String> check(Registration registration) {
        String email = registration.email();
        return email == null || !email.contains("@")
                ? Optional.of("A valid email address is required")
                : Optional.empty();
    }
}

class RegistrationDemo {
    public static void main(String[] args) {
        RegistrationValidator validator =
                new RegistrationValidator(List.of(new EmailRule(), new MinimumAgeRule()));
        System.out.println(validator.validate(new Registration("bad", 12)));
    }
}
```

### What improved?

- 🏢 "A new rule is a new class passed to the validator; `RegistrationValidator` itself does not change" (§12.2, p.29).
- 🏢 `List.copyOf(rules)` makes the validator hold its own immutable copy. (The PDF uses it; the reason is ✅ our explanation: a caller cannot change the rules afterwards.)
- ✅ Each rule can be tested alone.
- ✅ `EmailRule` and `MinimumAgeRule` above are our additions; the PDF shows only `MinimumAgeRule`.

## Practical example: shipping cost

✅ **Industry best practice** (not from the PDF). A `switch` on a type in a pricing class must be edited for each new courier. Use a strategy interface instead.

```java
import java.util.List;

interface ShippingPolicy {
    boolean appliesTo(String destination);
    double costFor(double weightKg);
}

class LocalShipping implements ShippingPolicy {
    public boolean appliesTo(String destination) { return "LOCAL".equals(destination); }
    public double costFor(double weightKg) { return 5.0 + weightKg; }
}

class InternationalShipping implements ShippingPolicy {
    public boolean appliesTo(String destination) { return "INTL".equals(destination); }
    public double costFor(double weightKg) { return 20.0 + 4 * weightKg; }
}

class ShippingCalculator {
    private final List<ShippingPolicy> policies;

    ShippingCalculator(List<ShippingPolicy> policies) {
        this.policies = List.copyOf(policies);
    }

    double cost(String destination, double weightKg) {
        return policies.stream()
                .filter(policy -> policy.appliesTo(destination))
                .findFirst()
                .orElseThrow(() -> new IllegalArgumentException("Unknown destination " + destination))
                .costFor(weightKg);
    }
}
```

Adding "EXPRESS" shipping means writing `ExpressShipping` and registering it. `ShippingCalculator` does not change.

## When not to apply OCP

- 🏢 **Official Amalitech (§2.2, p.5):** YAGNI says do not add functionality until it is needed, and KISS says avoid unnecessary complexity.
- ✅ **Industry best practice:** Do not create an interface for a rule that has only one variant and no sign of another. Wait for the second case, then refactor ("rule of three"). OCP is a response to *observed* change.

## Exercises

1. Add a `PasswordLengthRule` to the GOOD example without editing `RegistrationValidator`.
2. Find a `switch` on a type or enum in your code that grows each sprint. Replace it with an interface and implementations.
3. What does OCP cost you? Name one disadvantage and say when it is not worth paying.
4. Write a test that passes an empty rule list into `RegistrationValidator` and asserts the result is empty.

---

Next: [LSP](../lsp/README.md)

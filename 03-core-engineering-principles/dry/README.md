# DRY — Do Not Repeat Yourself

> Back to [Core principles](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official statement

🏢 **Official Amalitech (§2.2, p.5):** DRY: do not repeat yourself. Every piece of knowledge must have a single, unambiguous, authoritative representation in the codebase.

## In simple English

If a rule exists, write it once. When it changes, you change it once. If the same rule is copied into three places, someone will update two and forget the third.

## Why it matters

- 🏢 **Official Amalitech (§3.4, p.7):** A named constant "can be used wherever it is needed, and if the timeout changes it changes in one place."
- ✅ **Industry best practice:** Duplicate logic is a common source of "fixed it here, still broken there" bugs.

## BAD

```java
class InvoiceBad {
    double totalForRetail(double net) {
        return net + net * 0.125; // VAT/levy
    }

    double totalForWholesale(double net) {
        return net * 0.9 + net * 0.9 * 0.125; // same levy repeated
    }
}
```

### What is wrong?

The tax rate `0.125` appears twice as a magic number (🏢 §3.4 forbids magic numbers). If the rate changes, both methods must be found and edited, and nothing connects them.

## GOOD

```java
class Invoice {
    private static final double LEVY_RATE = 0.125;
    private static final double WHOLESALE_FACTOR = 0.9;

    double totalForRetail(double net) {
        return withLevy(net);
    }

    double totalForWholesale(double net) {
        return withLevy(net * WHOLESALE_FACTOR);
    }

    private double withLevy(double amount) {
        return amount + amount * LEVY_RATE;
    }
}
```

### What improved?

One constant holds the rate and one method holds the rule. 🏢 This matches "single, unambiguous, authoritative representation".

(Floating-point is used only to keep the example short. ✅ For real money, use `BigDecimal`, as the PDF's `TicketPricer` does in §7.2, p.17.)

## DRY applies to more than code

- ✅ **Industry best practice:** Business rules in both Java and SQL, validation in both UI and API, and documentation that copies code are all DRY violations. Pick one authoritative place.
- ✅ **Industry best practice:** Test data and test setup can be extracted into helper methods or builders.

## When NOT to remove duplication

- ✅ **Industry best practice:** Two code blocks that look alike but change for different reasons are not the same knowledge. Merging them couples unrelated features, and the shared method grows flags to serve both. 🏢 §4.5 (p.11) says to avoid flag arguments.
- 🏢 **Official Amalitech (§2.2, p.5):** KISS: "can this be written in a simpler way?" A clever shared abstraction that nobody can follow is a bad trade.

## Practical example: shared validation

```java
class EmailRules {
    static boolean isValid(String email) {
        return email != null && email.contains("@") && !email.startsWith("@");
    }
}

class RegistrationForm {
    boolean accepts(String email) {
        return EmailRules.isValid(email);
    }
}

class NewsletterSignup {
    boolean accepts(String email) {
        return EmailRules.isValid(email);
    }
}
```

✅ Note: the PDF says to prefer instance methods to static ones so behaviour can be replaced and tested (🏢 §8, p.21). A static helper is fine for a pure, rarely-changing rule like this, but if the rule needs configuration or may be swapped, make it an instance and inject it.

## Exercises

1. Search for a literal that appears in two files. Replace with one constant.
2. Find two nearly identical methods. Do they change for the same reason? Decide whether to merge them.
3. Where else can a rule be duplicated outside Java code (database, front end, docs)?
4. Convert `EmailRules` to an instance class behind an interface and inject it.

---

Next: [KISS](../kiss/README.md)

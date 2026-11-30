# Cohesion and Coupling

> Back to [Core principles](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Status in the PDF

🏢 The PDF does **not** define cohesion or coupling. Related official rules:

- 🏢 **§8, p.21:** classes should be small and do one thing; keep the number of instance variables small; a base class should know nothing about its subclasses.
- 🏢 **§12.1, p.28 (SRP):** one reason to change (high cohesion).
- 🏢 **§12.5, p.31 (DIP):** depend on abstractions (low coupling).
- 🏢 **§7.4, p.18:** keep closely related concepts vertically close.

Definitions and the rest of this page are ✅ **Industry best practice**.

## In simple English

- **Cohesion** is how well the parts of one class belong together. High cohesion: everything in the class serves one purpose.
- **Coupling** is how much one class depends on others. Low coupling: you can change one class without breaking many others.

Aim for **high cohesion, low coupling**.

## Why it matters

- ✅ High cohesion makes a class easy to name and to understand.
- ✅ Low coupling makes changes local and tests simple.
- 🏢 §12 (p.28) says SOLID leads to software that is easier to maintain and extend as a project grows. High cohesion and low coupling are what that looks like in practice.

## BAD: low cohesion

```java
class Utils {
    static String formatDate(java.time.LocalDate date) { return date.toString(); }
    static double convertCurrency(double amount, double rate) { return amount * rate; }
    static boolean isValidEmail(String email) { return email.contains("@"); }
    static void sendSms(String number, String text) { System.out.println("SMS " + number); }
}
```

### What is wrong?

Four unrelated jobs under a vague name. 🏢 The PDF lists `Manager`, `Data`, `Info` as noise words (§3.5, p.7); `Utils` is the same kind of non-name (✅ our extension). Any change in SMS code causes a recompile and re-review of date code.

## GOOD: high cohesion

```java
import java.time.LocalDate;

class DateFormatter {
    String format(LocalDate date) {
        return date.toString();
    }
}

class CurrencyConverter {
    double convert(double amount, double rate) {
        return amount * rate;
    }
}

class EmailValidator {
    boolean isValid(String email) {
        return email != null && email.contains("@");
    }
}

interface SmsSender {
    void send(String number, String text);
}
```

## BAD: tight coupling

```java
class PaymentServiceBad {
    private final StripeClient client = new StripeClient(); // concrete, hard-wired

    void charge(double amount) {
        client.chargeCard(amount);
        System.out.println(client.lastReceiptNumber);        // reaches into a field
    }
}

class StripeClient {
    String lastReceiptNumber;

    void chargeCard(double amount) {
        lastReceiptNumber = "R-" + amount;
    }
}
```

### What is wrong?

`PaymentServiceBad` creates the concrete class itself and reads its internal field. A change in `StripeClient` (rename the field, change the constructor) breaks the service.

## GOOD: loose coupling

```java
interface PaymentGateway {
    String charge(double amount); // returns a receipt number
}

class PaymentService {
    private final PaymentGateway gateway;

    PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    String charge(double amount) {
        return gateway.charge(amount);
    }
}
```

🏢 `PaymentGateway` is also an example name in the PDF's naming table (§3.5, p.7). The design here is ✅ ours.

## Types of coupling (✅ industry), worst to best

| Kind | Meaning |
|------|---------|
| Content | One class reads or writes another's internals (the `lastReceiptNumber` case) |
| Common | Shared global mutable state |
| Control | A flag from one class tells another what to do (🏢 §4.5, p.11 says avoid flag arguments) |
| Data | Classes share only simple values through method parameters |
| Message / interface | Classes communicate through narrow interfaces |

## Metrics (✅ industry; the PDF sets none)

- LCOM (lack of cohesion of methods) and "number of fields used by each method".
- Afferent/efferent coupling (who depends on me / who I depend on).
- Tools such as SonarQube and IDE inspections can report them.

## Exercises

1. Find a class named `Util`, `Helper` or `Manager`. Split it by purpose.
2. Count the other concrete classes a service creates with `new`. Replace with injected interfaces.
3. Which official rule (§8) is about a coupling problem between a class and its child classes?
4. Draw the dependency arrows between the classes in your last feature. Which arrows point from high-level logic to low-level details?

---

Next: [Reusability, maintainability, scalability, testability](../reusability-maintainability-scalability-testability/README.md)

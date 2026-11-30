# S — Single Responsibility Principle (SRP)

> Back to [SOLID](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official statement

🏢 **Official Amalitech (§12.1, p.28):** A class should have one, and only one, reason to change: it should have one job.

Related official rules:

- 🏢 §4.2, p.9: a method should do one thing.
- 🏢 §4.5, p.11: a flag argument "contradicts the single-responsibility principle".
- 🏢 §8, p.21: classes should be small and do one thing.

## In simple English

A class is like an employee with one job title. A cashier takes payments. A cashier who also cooks, cleans and does payroll will be the person everybody interrupts. In code, if two different people (for example "the security team" and "the UI team") might ask you to change the same class for different reasons, the class has too many jobs.

## Why it matters

- ✅ **Industry best practice:** Fewer reasons to change means fewer merge conflicts and less accidental breakage.
- ✅ **Industry best practice:** Small, focused classes are easy to name, test and reuse.
- 🏢 **Official Amalitech (§12, p.28):** The principles make software easier to maintain and extend as a project grows.

## BAD

This is the official bad example (§12.1, p.28), made self-contained. `UserSettings` changes settings **and** checks credentials.

```java
class Settings {}

class User {
    boolean hasValidSession() { return true; }
    boolean isLocked() { return false; }
    void apply(Settings settings) { System.out.println("Applied"); }
}

class UserSettingsBad {
    private final User user;

    UserSettingsBad(User user) {
        this.user = user;
    }

    void changeSettings(Settings settings) {
        if (verifyCredentials()) {
            user.apply(settings);
        }
    }

    private boolean verifyCredentials() {
        return user.hasValidSession() && !user.isLocked();
    }
}
```

### What is wrong?

`UserSettingsBad` has two reasons to change: how settings are applied, and how credentials are verified. If the security rules change (for example "locked users and expired sessions"), you edit a settings class. The verification code is also private, so no other class can reuse it, and you cannot test it without going through `changeSettings`.

## GOOD

The official good example (§12.1, p.28) moves verification into `UserAuth`.

```java
class Settings {}

class User {
    boolean hasValidSession() { return true; }
    boolean isLocked() { return false; }
    void apply(Settings settings) { System.out.println("Applied"); }
}

class UserAuth {
    boolean verifyCredentials(User user) {
        return user.hasValidSession() && !user.isLocked();
    }
}

class UserSettings {
    private final User user;
    private final UserAuth auth;

    UserSettings(User user, UserAuth auth) {
        this.user = user;
        this.auth = auth;
    }

    void changeSettings(Settings settings) {
        if (auth.verifyCredentials(user)) {
            user.apply(settings);
        }
    }
}
```

### What improved?

- 🏢 Each class has one job (§12.1).
- ✅ `UserAuth` can be unit tested alone and reused by other classes.
- ✅ A security change touches `UserAuth` only.
- ✅ `UserAuth` is passed in through the constructor, which also prepares for [DIP](../dip/README.md).

## Practical example: order processing

✅ **Industry best practice** example (not from the PDF). An `OrderService` that validates, calculates price, saves to the database and sends email has four reasons to change.

```java
import java.util.List;

record Order(String id, List<Double> itemPrices) {}

interface OrderRepository { void save(Order order); }
interface ReceiptMailer { void send(Order order, double total); }

class OrderValidator {
    void validate(Order order) {
        if (order.itemPrices().isEmpty()) {
            throw new IllegalArgumentException("Order has no items");
        }
    }
}

class PriceCalculator {
    double totalOf(Order order) {
        return order.itemPrices().stream().mapToDouble(Double::doubleValue).sum();
    }
}

class OrderService {
    private final OrderValidator validator;
    private final PriceCalculator calculator;
    private final OrderRepository repository;
    private final ReceiptMailer mailer;

    OrderService(OrderValidator validator, PriceCalculator calculator,
                 OrderRepository repository, ReceiptMailer mailer) {
        this.validator = validator;
        this.calculator = calculator;
        this.repository = repository;
        this.mailer = mailer;
    }

    void place(Order order) {
        validator.validate(order);
        double total = calculator.totalOf(order);
        repository.save(order);
        mailer.send(order, total);
    }
}
```

`OrderService` now only coordinates. It has one job: running the "place order" steps in order. (Note: it is acceptable for a coordinator class to know several collaborators. Its single reason to change is "the place-order workflow changes".)

## Common mistakes

- ✅ Splitting too far: one class per method is not SRP, it is noise. 🏢 KISS (§2.2, p.5) still applies.
- ✅ Confusing "one method" with "one responsibility". A class can have many methods that serve one purpose.
- ✅ Using names like `Helper`, `Manager`, `Util`. 🏢 The PDF lists `Manager` as a noise word (§3.5, p.7).

## Exercises

1. Look at the class `ReportGenerator` that loads data, formats HTML and writes a file. List its reasons to change and split it.
2. Take your largest class. Write one sentence describing what it does. If the sentence contains "and", split it.
3. In the GOOD example above, add a unit test for `UserAuth` that needs no `UserSettings`.
4. Which official method rule (§4.x) is SRP applied to a single method?

---

Next: [OCP](../ocp/README.md)

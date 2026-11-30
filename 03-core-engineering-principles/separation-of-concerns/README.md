# Separation of Concerns

> Back to [Core principles](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Status in the PDF

🏢 The PDF does **not** use the phrase "separation of concerns". These official rules are closely related:

- 🏢 **§12.1, p.28:** SRP, a class has one job and one reason to change.
- 🏢 **§4.2, p.9:** a method does one thing.
- 🏢 **§4.4, p.10:** keep checking and session start-up separate and "let the caller decide".
- 🏢 **§11.1, p.26:** organise packages by feature or by layer as the project team agrees, and keep to the choice.
- 🏢 **§7.2, p.17:** separate concepts vertically with blank lines.

Everything else on this page is ✅ **Industry best practice**.

## In simple English

Keep different kinds of work in different places: reading input, business rules, saving data, and showing results. A change to how data is displayed should not make you open the file that calculates tax.

## Why it matters

- ✅ Each concern can change, be tested, and be replaced on its own.
- ✅ Different people can work on different concerns without conflicts.
- ✅ It is the base idea behind [layered architecture](../../05-software-architecture/layered-mvc-csr/README.md).

## BAD: everything in one method

```java
import java.util.Scanner;

class CheckoutBad {
    void run() {
        Scanner in = new Scanner(System.in);
        System.out.print("Price: ");
        double price = Double.parseDouble(in.nextLine());   // input
        double total = price + price * 0.125;                 // business rule
        System.out.println("INSERT INTO sales VALUES (" + total + ")"); // "storage"
        System.out.println("Total is GHS " + total);          // presentation
    }
}
```

### What is wrong?

Input, rule, storage and display are fused. You cannot test the tax rule without simulating a keyboard. You cannot reuse it from a web endpoint. Building SQL by string concatenation is also unsafe (✅ use parameterised queries).

## GOOD: separate concerns

```java
import java.util.ArrayList;
import java.util.List;

class TaxCalculator {
    private static final double LEVY_RATE = 0.125;

    double totalWithLevy(double price) {
        return price + price * LEVY_RATE;
    }
}

interface SaleStore {
    void save(double total);
}

class InMemorySaleStore implements SaleStore {
    final List<Double> totals = new ArrayList<>();

    public void save(double total) {
        totals.add(total);
    }
}

class CheckoutService {
    private final TaxCalculator calculator;
    private final SaleStore store;

    CheckoutService(TaxCalculator calculator, SaleStore store) {
        this.calculator = calculator;
        this.store = store;
    }

    double checkout(double price) {
        double total = calculator.totalWithLevy(price);
        store.save(total);
        return total;
    }
}

class CheckoutConsole {
    private final CheckoutService service;

    CheckoutConsole(CheckoutService service) {
        this.service = service;
    }

    String show(double price) {
        return "Total is GHS " + service.checkout(price);
    }
}
```

### What improved?

- ✅ `TaxCalculator` is pure and trivially testable.
- ✅ Storage is behind an interface and can be swapped (🏢 DIP, §12.5, p.31).
- ✅ The console class presents. The service decides. Neither knows how the other works.

## Concerns you will meet often

| Concern | Typical home (✅ industry) |
|---------|---------------------------|
| Presentation / transport | Controller, view, REST resource |
| Business rules | Service, domain classes |
| Persistence | Repository, DAO |
| Cross-cutting (logging, security, transactions) | Filters, aspects, decorators |
| Configuration | Config classes, env |

🏢 The PDF lets the project team choose the layout: "Organise packages by feature or by layer as the project team agrees, and keep to the choice" (§11.1, p.26).

## Exercises

1. Take a controller method that contains SQL or business rules. Move each concern to its proper class.
2. List the concerns in your last pull request. Did it mix more than one in one class?
3. Explain how separation of concerns helps meet the official testing rule "independent of every other test" (§9, p.22).
4. Describe the difference between SRP (§12.1) and separation of concerns in your own words.

---

Next: [Cohesion and coupling](../cohesion-coupling/README.md)

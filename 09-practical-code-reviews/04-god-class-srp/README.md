# Review Case 4: God Class and the Single Responsibility Principle

> Back to [Practical code reviews](../README.md) · Previous: [Magic numbers](../03-magic-numbers/README.md) · Next: [If-else chain and OCP](../05-if-else-chain-ocp/README.md)

| | |
|---|---|
| **Official rules** | 🏢 §12.1 SRP (p.28) · 🏢 §8 Classes should be small and do one thing; keep instance variables few (p.21) · 🏢 §4.1 Functions should be small (pp.8-9) · 🏢 §4.2 One thing (p.9) · 🏢 §3.5 Noise words such as `Manager` (p.7) |
| **Smell** | One class with many unrelated jobs |
| **Difficulty** | Medium |

## The code under review

An `OrderManager` validates, prices, stores and notifies. (The name is not accidental: 🏢 §3.5, p.7 lists `Manager` as a noise word.)

```java
import java.util.ArrayList;
import java.util.List;

record Order(String id, String customerEmail, List<Double> itemPrices) {}

class OrderManager {
    private final List<Order> database = new ArrayList<>();

    void placeOrder(Order order) {
        // validate
        if (order.itemPrices().isEmpty()) {
            throw new IllegalArgumentException("Order has no items");
        }
        if (order.customerEmail() == null || !order.customerEmail().contains("@")) {
            throw new IllegalArgumentException("Bad email");
        }
        // price
        double total = 0;
        for (double price : order.itemPrices()) {
            total += price;
        }
        if (total > 500) {
            total = total * 0.9;
        }
        // save
        database.add(order);
        // notify
        System.out.println("To: " + order.customerEmail());
        System.out.println("Your order " + order.id() + " total: " + total);
    }
}
```

## What is wrong?

`OrderManager` has four reasons to change:

| Job | Who asks for a change |
|-----|-----------------------|
| Validation rules | Product owner ("emails must be unique") |
| Pricing and discounts | Finance ("10% off above 500") |
| Storage | Platform team ("move from list to PostgreSQL") |
| Notification | Marketing ("send HTML receipts") |

Consequences:

1. **A pricing change edits the same method as a storage change.** Two developers working on different tickets collide in merge conflicts.
2. **Nothing can be tested alone.** To check the discount, you must also run validation, storage and printing.
3. **Nothing can be reused.** The pricing code is trapped in `placeOrder`.
4. **`placeOrder` already mixes four levels of abstraction** and will keep growing. It breaks the "rarely longer than 20 lines" guidance (§4.1, p.8) as soon as another rule arrives.
5. **The in-memory `database` field** hard-wires the storage choice (see [Case 6](../06-new-ing-dependencies-dip/README.md)).

## Principle violated

- 🏢 **§12.1, p.28:** "A class should have one, and only one, reason to change: it should have one job."
- 🏢 **§8, p.21:** "Classes should be small and do one thing." "Keep the number of instance variables small."
- 🏢 **§4.2, p.9:** "A method should do one thing, and its name should say what that thing is."
- 🏢 **§4.1, p.8:** methods rarely longer than 20 lines.
- 🏢 **§3.5, p.7:** `Manager` is a noise word that adds no information to a name.

Also 🏢 §3.4 (p.6): `500` and `0.9` are magic numbers. Fix them too.

## Why it is a problem

- **Merge conflicts and regressions.** Everyone edits the same file for different reasons.
- **Slow, fragile tests.** Each test needs the whole world.
- **Fear of change.** Nobody dares to touch the class that "does everything".
- **Growth.** Each new feature lands in the class that already exists, so it only gets bigger.

## How to fix it

1. List the jobs. Use the table above: validate, price, store, notify, coordinate.
2. For each job, create a class with a name that describes it (`OrderValidator`, `PriceCalculator`, ...). Avoid `Manager`, `Helper`, `Util`.
3. Define small interfaces for the parts that leave the process (storage, notification), so they can be replaced and faked.
4. Leave `OrderService` as a **coordinator**: it calls the collaborators in order and contains no rules of its own. One reason to change: the order-placing workflow.
5. Give each constant a name (§3.4).
6. Inject the collaborators through the constructor (🏢 DIP §12.5, p.31).
7. Move or write tests for each new class.

## Improved implementation

```java
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

record Order(String id, String customerEmail, List<BigDecimal> itemPrices) {}

class OrderValidator {
    void validate(Order order) {
        if (order.itemPrices().isEmpty()) {
            throw new IllegalArgumentException("Order has no items");
        }
        if (order.customerEmail() == null || !order.customerEmail().contains("@")) {
            throw new IllegalArgumentException("A valid email address is required");
        }
    }
}

class PriceCalculator {
    private static final BigDecimal DISCOUNT_THRESHOLD = new BigDecimal("500");
    private static final BigDecimal DISCOUNT_MULTIPLIER = new BigDecimal("0.90");

    BigDecimal totalOf(Order order) {
        BigDecimal subtotal = order.itemPrices().stream()
                .reduce(BigDecimal.ZERO, BigDecimal::add);
        return subtotal.compareTo(DISCOUNT_THRESHOLD) > 0
                ? subtotal.multiply(DISCOUNT_MULTIPLIER)
                : subtotal;
    }
}

interface OrderRepository {
    void save(Order order);
}

interface ReceiptSender {
    void send(Order order, BigDecimal total);
}

class OrderService {
    private final OrderValidator validator;
    private final PriceCalculator calculator;
    private final OrderRepository repository;
    private final ReceiptSender receipts;

    OrderService(OrderValidator validator, PriceCalculator calculator,
                 OrderRepository repository, ReceiptSender receipts) {
        this.validator = validator;
        this.calculator = calculator;
        this.repository = repository;
        this.receipts = receipts;
    }

    void place(Order order) {
        validator.validate(order);
        BigDecimal total = calculator.totalOf(order);
        repository.save(order);
        receipts.send(order, total);
    }
}

class InMemoryOrderRepository implements OrderRepository {
    private final List<Order> orders = new ArrayList<>();

    @Override
    public void save(Order order) {
        orders.add(order);
    }
}

class ConsoleReceiptSender implements ReceiptSender {
    @Override
    public void send(Order order, BigDecimal total) {
        System.out.println("To: " + order.customerEmail());
        System.out.println("Your order " + order.id() + " total: " + total);
    }
}
```

What improved:

- Each class has one job and one reason to change (🏢 §12.1).
- `place` is five lines and reads like the workflow it implements (🏢 §4.1, §4.2).
- `PriceCalculator` can be tested with no database and no printing.
- The storage and notification choices are interfaces, so a database repository or an email sender can be added without editing `OrderService` (🏢 OCP, §12.2, p.29, and DIP, §12.5, p.31).
- Constants are named (🏢 §3.4).

⚠ **Not a rule to split everything.** A coordinator that knows four collaborators is fine. One class per method is noise, and 🏢 KISS (§2.2, p.5) still applies. See [SRP](../../02-solid-principles/srp/README.md).

## Sample review comment

> `OrderManager.placeOrder` validates, prices, stores and prints. That is four reasons to change (§12.1, p.28), and `Manager` is a noise word (§3.5, p.7). Please extract `OrderValidator`, `PriceCalculator`, an `OrderRepository` and a `ReceiptSender`, and keep `OrderService` as the coordinator. Also name `500` and `0.9` (§3.4).

## Try it yourself

1. Write one sentence describing your biggest class. If it contains "and", list the jobs.
2. Add a new rule, "VIP customers get free delivery", to the improved design. Which classes change? Is that fewer than in the original?
3. Write a unit test for `PriceCalculator` for an order of exactly 500 and one of 500.01.
4. Compare with the official example (§12.1, p.28): `UserSettings` and `UserAuth`. What is the same, and what is different?

---

Next: [If-else chain and OCP](../05-if-else-chain-ocp/README.md)

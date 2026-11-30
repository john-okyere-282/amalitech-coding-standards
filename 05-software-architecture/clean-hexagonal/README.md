# Clean and Hexagonal Architecture

> Back to [Architecture](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Status

⚠️ The PDF does not mention clean architecture or hexagonal architecture (ports and adapters). 🏢 The official rule they build on is DIP: "Depend on abstractions, not on concrete classes. High-level modules should not depend on low-level modules; both should depend on abstractions" (§12.5, p.31). Everything else here is ✅ **Industry best practice**.

## The idea in simple English

Put your business rules in the middle. Everything technical (web, database, email, message queue) sits outside and plugs into the middle through small interfaces. The middle never imports anything from the outside.

```text
        +--------------------- outside ----------------------+
        |  REST controller   CLI    Scheduler     (driving)   |
        |        \            |          /                    |
        |         v           v         v                     |
        |      +-------- application core --------+           |
        |      |  use cases  +  domain model       |           |
        |      |  (interfaces = "ports")           |           |
        |      +-------------^--------------------+           |
        |         ^           |          ^                      |
        |        /            |           \                     |
        |  JPA repository   SMTP mailer   HTTP client (driven)  |
        +---------------------------------------------------+
```

- **Port:** an interface owned by the core. Inbound ports are use cases the core offers. Outbound ports are things the core needs (store orders, send mail).
- **Adapter:** an implementation of a port using a technology.
- **Dependency rule:** source-code dependencies point inward only. 🏢 This is the DIP (§12.5).

Hexagonal architecture (Alistair Cockburn) and Clean Architecture (Robert C. Martin) express the same rule with different pictures. 🏢 The PDF cites Robert C. Martin for SOLID (§12, p.28) and for "Clean code" (§1, p.4), but does not cite his Clean Architecture book.

## Example

```java
import java.util.ArrayList;
import java.util.List;

// ---- core: domain ----
record Order(String id, long totalInCents) {}

// ---- core: outbound ports (owned by the core) ----
interface OrderStore {
    void save(Order order);
}

interface ReceiptSender {
    void send(Order order);
}

// ---- core: inbound port ----
interface PlaceOrder {
    void place(Order order);
}

// ---- core: use case ----
class PlaceOrderUseCase implements PlaceOrder {
    private final OrderStore store;
    private final ReceiptSender sender;

    PlaceOrderUseCase(OrderStore store, ReceiptSender sender) {
        this.store = store;
        this.sender = sender;
    }

    public void place(Order order) {
        if (order.totalInCents() <= 0) {
            throw new IllegalArgumentException("Order total must be positive");
        }
        store.save(order);
        sender.send(order);
    }
}

// ---- adapters (outside) ----
class InMemoryOrderStore implements OrderStore {
    final List<Order> saved = new ArrayList<>();

    public void save(Order order) {
        saved.add(order);
    }
}

class ConsoleReceiptSender implements ReceiptSender {
    public void send(Order order) {
        System.out.println("Receipt for " + order.id());
    }
}

class RestOrderAdapter {
    private final PlaceOrder placeOrder; // depends on the inbound port only

    RestOrderAdapter(PlaceOrder placeOrder) {
        this.placeOrder = placeOrder;
    }

    int post(String id, long total) {
        try {
            placeOrder.place(new Order(id, total));
            return 201;
        } catch (IllegalArgumentException e) {
            return 400;
        }
    }
}

class HexDemo {
    public static void main(String[] args) {
        PlaceOrder useCase = new PlaceOrderUseCase(new InMemoryOrderStore(), new ConsoleReceiptSender());
        System.out.println(new RestOrderAdapter(useCase).post("A1", 5000)); // 201
    }
}
```

What this shows:

- ✅ Nothing in the core refers to HTTP, SQL or SMTP. It could be tested with the in-memory adapters and no framework.
- 🏢 `PlaceOrderUseCase` depends on `OrderStore` and `ReceiptSender`, which are abstractions (§12.5).
- ✅ `HexDemo.main` is the "composition root": the one place that chooses real implementations.

## Suggested package layout (✅)

```text
com.amalitech.shop
  domain/          Order, Money ...            (no framework imports)
  application/     PlaceOrder, OrderStore ...  (ports and use cases)
  adapter/
    web/           RestOrderAdapter
    persistence/   JpaOrderStore
    messaging/     SmtpReceiptSender
  config/          wiring (composition root)
```

🏢 This is "by layer" at the top and "by feature" inside if you choose to split further. The PDF allows either (§11.1, p.26).

## When it is worth it (✅)

- Business rules are complex or change often.
- The same core must be reached from several entry points (REST, CLI, queue).
- You want fast unit tests for the core with no database.

When it is not: a small CRUD service. 🏢 KISS and YAGNI (§2.2, p.5) apply. A three-layer design is simpler and sufficient.

## Common mistakes (✅)

| Mistake | Why it hurts |
|---------|--------------|
| Putting `@Entity` or framework annotations in the domain | Core now depends on the outside |
| A port per method of a library | Interface mirrors the library instead of the core's need |
| One interface per class "for DIP" | Noise; 🏢 YAGNI |
| Adapters calling each other | Bypasses the core |

## Exercises

1. Add a `JpaOrderStore` adapter (pseudo-code is fine). Which core classes change? (Answer should be none.)
2. Write a unit test of `PlaceOrderUseCase` using the in-memory store. Test both branches of the `if`.
3. Identify an outbound dependency in your service that has no port. Define one.
4. Redraw the diagram for a service you know. Where do the arrows point?

---

Next: [Dependency injection](../dependency-injection/README.md)

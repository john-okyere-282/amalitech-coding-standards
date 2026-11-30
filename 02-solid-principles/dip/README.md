# D — Dependency Inversion Principle (DIP)

> Back to [SOLID](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official statement

🏢 **Official Amalitech (§12.5, p.31):** Depend on abstractions, not on concrete classes. High-level modules should not depend on low-level modules; both should depend on abstractions.

Related official rule: 🏢 §8, p.21, "Prefer instance methods to static methods, so behaviour can be replaced and tested."

## In simple English

A lamp has a plug, not a wire soldered into the wall. The lamp (high-level) depends on the *socket shape* (abstraction), and any power source that fits the socket works. In code, your business class should depend on an interface. Someone else decides which real class to plug in.

## Why it matters

- 🏢 **Official Amalitech (§12.5, p.31):** The dependency can be an HTTP requester, a WebSocket requester or, in a test, a fake, without any change to the class's code.
- ✅ **Industry best practice:** Business logic can be unit tested without a database, network or clock.
- ✅ **Industry best practice:** Swapping a library or vendor changes one class, not every caller.

## BAD

The official bad example (§12.5, p.31), self-contained:

```java
import java.util.List;

class HttpInventoryRequester {
    void requestItem(String item) {
        System.out.println("HTTP request for " + item);
    }
}

class InventoryTrackerBad {
    // hard-wired to one implementation
    private final HttpInventoryRequester requester = new HttpInventoryRequester();

    void requestItems(List<String> items) {
        items.forEach(requester::requestItem);
    }
}
```

### What is wrong?

`InventoryTrackerBad` creates its own `HttpInventoryRequester` with `new`. You cannot replace it, so a unit test would make a real HTTP call. If the team moves to WebSockets, the tracker's code must be edited, which also breaks [OCP](../ocp/README.md).

## GOOD

The official good example (§12.5, p.31): an interface, with the implementation passed in through the constructor.

```java
import java.util.ArrayList;
import java.util.List;

interface InventoryRequester {
    void requestItem(String item);
}

class InventoryTracker {
    private final InventoryRequester requester;

    InventoryTracker(InventoryRequester requester) {
        this.requester = requester;
    }

    void requestItems(List<String> items) {
        items.forEach(requester::requestItem);
    }
}

class HttpInventoryRequester implements InventoryRequester {
    public void requestItem(String item) {
        System.out.println("HTTP request for " + item);
    }
}

class FakeInventoryRequester implements InventoryRequester {
    final List<String> requested = new ArrayList<>();

    public void requestItem(String item) {
        requested.add(item);
    }
}

class InventoryDemo {
    public static void main(String[] args) {
        FakeInventoryRequester fake = new FakeInventoryRequester();
        new InventoryTracker(fake).requestItems(List.of("pen", "ink"));
        System.out.println(fake.requested); // [pen, ink]
    }
}
```

### What improved?

- 🏢 "Because the dependency is passed in, the tracker can use an HTTP requester, a WebSocket requester or, in a test, a fake, without any change to its code" (§12.5, p.31).
- ✅ `FakeInventoryRequester` and the `main` method are our additions to show the test benefit.
- ✅ Passing dependencies through the constructor is called constructor injection. More in [dependency injection](../../05-software-architecture/dependency-injection/README.md).

## DIP is not the same as dependency injection

- ✅ **Industry best practice:** *DIP* is a design rule: which direction the source-code dependency points. *Dependency injection* is a technique for supplying the dependency. *A DI framework* (Spring, Guice) automates the technique. You can follow DIP with plain constructors and no framework.
- ✅ **Industry best practice:** Define the interface in the module that **uses** it (the high-level module), not in the module that implements it.

## Practical example: a clock

✅ **Industry best practice** (not from the PDF). Code that calls `LocalDate.now()` directly is hard to test. Inject a `Clock`.

```java
import java.time.Clock;
import java.time.LocalDate;
import java.time.ZoneOffset;

class SubscriptionBad {
    boolean isExpired(LocalDate endDate) {
        return LocalDate.now().isAfter(endDate); // result depends on the day you run it
    }
}

class Subscription {
    private final Clock clock;

    Subscription(Clock clock) {
        this.clock = clock;
    }

    boolean isExpired(LocalDate endDate) {
        return LocalDate.now(clock).isAfter(endDate);
    }
}

class SubscriptionDemo {
    public static void main(String[] args) {
        Clock fixed = Clock.fixed(java.time.Instant.parse("2030-01-01T00:00:00Z"), ZoneOffset.UTC);
        System.out.println(new Subscription(fixed).isExpired(LocalDate.of(2029, 12, 31))); // true
    }
}
```

This also supports the official test requirement that tests be repeatable: 🏢 "the same result every time, in any environment" (§9, p.22).

## Exercises

1. Find a `new` of a database, HTTP or email class inside a business class. Extract an interface and inject it.
2. Write the `WebSocketInventoryRequester` mentioned in the PDF as an exercise and plug it into `InventoryTracker`. What did you not have to change?
3. Where would you put the `InventoryRequester` interface: next to `InventoryTracker` or next to `HttpInventoryRequester`? Why?
4. Name one risk of overusing DIP (hint: an interface for every class).

---

Next: [03 — Core engineering principles](../../03-core-engineering-principles/README.md)

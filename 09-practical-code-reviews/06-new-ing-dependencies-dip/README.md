# Review Case 6: `new`-ing Dependencies and the Dependency Inversion Principle

> Back to [Practical code reviews](../README.md) · Previous: [If-else chain and OCP](../05-if-else-chain-ocp/README.md)

| | |
|---|---|
| **Official rules** | 🏢 §12.5 DIP (p.31) · 🏢 §2.2 Composition over inheritance (p.5) · 🏢 §8 Prefer instance methods to static methods so behaviour can be replaced and tested (p.21) · 🏢 §9 Tests must be independent, fast and repeatable (p.22) |
| **Smell** | A class creates its own collaborators with `new`, or calls static singletons |
| **Difficulty** | Medium |

## The code under review

The bad example is the PDF's (§12.5, p.31), made self-contained. `InventoryTracker` builds its own HTTP client.

```java
import java.util.List;

class HttpInventoryRequester {
    void requestItem(String item) {
        // opens a network connection to the inventory service
        System.out.println("HTTP request for " + item);
    }
}

class InventoryTracker {
    // hard-wired to one implementation
    private final HttpInventoryRequester requester = new HttpInventoryRequester();

    void requestItems(List<String> items) {
        items.forEach(requester::requestItem);
    }
}
```

## What is wrong?

1. **A high-level class depends on a low-level one.** `InventoryTracker` (the business step) knows about `HttpInventoryRequester` (a transport detail).
2. **The dependency is created inside the class.** Nobody outside can change it.
3. **Tests need the network.** Any test of `requestItems` fires real HTTP calls. It is slow, flaky and cannot run offline. That breaks "Fast" and "Repeatable" (🏢 §9, p.22).
4. **Switching to WebSocket or a message queue** means editing `InventoryTracker`, which also breaks OCP (🏢 §12.2, p.29).
5. **The `final` field is not a defence.** It stops reassignment, not the hard wiring.

## Principle violated

- 🏢 **§12.5, p.31:** "Depend on abstractions, not on concrete classes. High-level modules should not depend on low-level modules; both should depend on abstractions."
- 🏢 **§2.2, p.5:** "Composition over inheritance: design types around what they do, not what they are. Prefer holding a collaborator to extending a class."
- 🏢 **§8, p.21:** "Prefer instance methods to static methods, so behaviour can be replaced and tested." The same reasoning applies to static singletons (`Mailer.getInstance()`) and `static` helpers that talk to the outside world.

## Why it is a problem

| Problem | Effect |
|---------|--------|
| Cannot unit test without the real service | No fast feedback; tests are skipped |
| Cannot reuse with another transport | Copy-paste of the class |
| Changes in the low-level class ripple upwards | Compile errors across the business code |
| Configuration is hidden | Where does the URL or credential come from? Nobody knows |

## How to fix it

1. Define an interface named for what the **business** needs: `InventoryRequester` with `requestItem(String)`. It lives with the high-level code and speaks in its terms, not in HTTP terms.
2. Make the concrete classes implement it.
3. Change `InventoryTracker` to receive an `InventoryRequester` through its **constructor** (constructor injection) and store it in a `final` field.
4. Create the real object once, at the edge of the application (the `main` method or the DI container, such as Spring).
5. In tests, pass a **fake** or a mock.

## Improved implementation

```java
import java.util.List;

interface InventoryRequester {
    void requestItem(String item);
}

class HttpInventoryRequester implements InventoryRequester {
    @Override
    public void requestItem(String item) {
        System.out.println("HTTP request for " + item);
    }
}

class WebSocketInventoryRequester implements InventoryRequester {
    @Override
    public void requestItem(String item) {
        System.out.println("WebSocket message for " + item);
    }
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

class Application {
    public static void main(String[] args) {
        // The caller chooses the implementation (§12.5, p.31):
        InventoryTracker tracker = new InventoryTracker(new WebSocketInventoryRequester());
        tracker.requestItems(List.of("keyboard", "monitor"));
    }
}
```

"Because the dependency is passed in, the tracker can use an HTTP requester, a WebSocket requester or, in a test, a fake, without any change to its code." (§12.5, p.31)

### A test with a fake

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

class RecordingRequester implements InventoryRequester {
    final List<String> requested = new ArrayList<>();

    @Override
    public void requestItem(String item) {
        requested.add(item);
    }
}

class InventoryTrackerCheck {
    // With JUnit 5 this is a @Test method named requestsEveryItemOnce.
    static void requestsEveryItemOnce() {
        RecordingRequester fake = new RecordingRequester();

        new InventoryTracker(fake).requestItems(List.of("keyboard", "monitor"));

        if (!fake.requested.equals(List.of("keyboard", "monitor"))) {
            throw new AssertionError("Expected both items to be requested, got " + fake.requested);
        }
    }

    public static void main(String[] args) {
        requestsEveryItemOnce();
        System.out.println("ok");
    }
}
```

The test is quick, needs no network, and gives the same result every time (🏢 §9, p.22). It makes an assertion that fails if the behaviour is wrong, as 🏢 §9 requires. See [06 Testing standards](../../06-testing-standards/README.md) for mocking with Mockito.

What improved:

- `InventoryTracker` depends only on an abstraction (🏢 §12.5).
- Swapping the transport is a one-line change at the call site.
- The tracker is testable with no network.
- The dependency is visible in the constructor signature.

## Related forms of the same smell

| Smell | Fix |
|-------|-----|
| `new Database()` inside a method | Inject an interface |
| `Mailer.getInstance().send(...)` | Inject a `Mailer` |
| `static` utility that calls a web service | Instance method on an injected class (🏢 §8, p.21) |
| `LocalDate.now()` inside business logic | Inject a `java.time.Clock` |
| Field injection (`@Autowired` on private field) | Constructor injection |
| Inheriting from a concrete class to reuse it | Hold it as a field (🏢 §2.2, p.5) |

✅ **Industry best practice:** do not invent an interface for every class. Use one where there is a real boundary: I/O, time, randomness, or a variation you actually have. Pure value objects and simple helpers do not need one (🏢 YAGNI, §2.2, p.5). See [DIP](../../02-solid-principles/dip/README.md) and [Dependency injection](../../05-software-architecture/dependency-injection/README.md).

## Sample review comment

> `InventoryTracker` creates its own `HttpInventoryRequester` (§12.5, p.31), so we cannot test it without the network or switch to WebSocket. Please introduce an `InventoryRequester` interface and pass it through the constructor.

## Try it yourself

1. Find a class in your project that uses `new` for a service or repository. Inject it instead.
2. Replace `LocalDate.now()` in a class with an injected `Clock`. Write a test that sets the date.
3. Which test properties from §9 (p.22) are impossible while the real HTTP client is hard-wired?
4. Where in your application should the real implementations be created?

---

Back: [Practical code reviews](../README.md) · Next: [10 Engineering checklists](../../10-engineering-checklists/README.md)

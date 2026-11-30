# Dependency Injection

> Back to [Architecture](../README.md) · Related: [DIP](../../02-solid-principles/dip/README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Status

🏢 **Official Amalitech (§12.5, p.31):** "Because the dependency is passed in, the tracker can use an HTTP requester, a WebSocket requester or, in a test, a fake, without any change to its code." The official example passes the dependency through the constructor and notes "The caller chooses the implementation".

🏢 The PDF does **not** mention DI frameworks (Spring, Guice, Jakarta CDI) and does not require one. Everything about frameworks and injection styles below is ✅ **Industry best practice**.

## Simple English

A class should not build the things it needs. It should ask for them. Someone else (the caller, or a framework) hands them in.

## Three terms (✅)

| Term | Meaning |
|------|---------|
| Dependency inversion (DIP) | Design rule: depend on abstractions. 🏢 §12.5 |
| Dependency injection (DI) | Technique: pass dependencies in from outside |
| DI container / framework | Tool that creates objects and injects them for you |

You can follow DIP and DI with `new` and constructors only.

## Injection styles (✅)

| Style | How | Verdict |
|-------|-----|---------|
| Constructor | `Service(Repo repo)` | Preferred. 🏢 Same as the PDF's example. Fields can be `final`; the object is complete after construction. |
| Setter | `setRepo(Repo repo)` | Avoid for required dependencies. The object can be used before it is ready. |
| Field (annotation on a private field) | `@Autowired private Repo repo;` | Avoid. Hides dependencies, cannot be `final`, and is awkward to test without the framework. |

## Example: constructor injection and manual wiring

```java
import java.util.List;

interface Notifier {
    void notify(String user, String message);
}

class EmailNotifier implements Notifier {
    public void notify(String user, String message) {
        System.out.println("EMAIL to " + user + ": " + message);
    }
}

class SmsNotifier implements Notifier {
    public void notify(String user, String message) {
        System.out.println("SMS to " + user + ": " + message);
    }
}

class ReminderService {
    private final Notifier notifier;

    ReminderService(Notifier notifier) {
        this.notifier = notifier;
    }

    void remindAll(List<String> users) {
        users.forEach(user -> notifier.notify(user, "Your booking is tomorrow"));
    }
}

// The composition root: the only place that knows the concrete classes.
class Application {
    public static void main(String[] args) {
        ReminderService service = new ReminderService(new EmailNotifier());
        service.remindAll(List.of("ama", "kofi"));
    }
}
```

In a test you would pass a fake `Notifier` that records the calls. 🏢 The PDF's testing rules (independent, fast, repeatable, §9, p.22) are easier to meet because the service does not send real email.

## With a framework (✅)

In Spring, the container acts as the composition root:

```java
// Illustrative only: requires Spring, so this block is a comment and is not compiled.
// @Service
// class ReminderService {
//     private final Notifier notifier;
//
//     ReminderService(Notifier notifier) {  // single constructor: no annotation needed
//         this.notifier = notifier;
//     }
// }
```

The class is the same. Only the wiring moved. A good sign: the business class has no import from the framework except the stereotype annotation, and still works with `new ReminderService(fake)` in a test.

## Anti-patterns (✅)

| Anti-pattern | Why it hurts |
|--------------|--------------|
| `new ConcreteService()` inside business classes | Hard-wired (🏢 the PDF's bad DIP example, §12.5, p.31) |
| Service locator (`Registry.get(Notifier.class)`) | Hides dependencies; hard to see what a class needs |
| Static singletons for collaborators | Cannot be replaced in tests. 🏢 §8, p.21: prefer instance methods to static methods |
| Constructor with 8 parameters | Class does too much. 🏢 §4.3 (p.10) says few arguments; §12.1 (p.28) SRP |
| Interface for every class | 🏢 YAGNI (§2.2, p.5) |
| Injecting the container itself | Becomes a service locator |

## Exercises

1. Convert a class that calls `new SmtpClient()` into one that receives a `Notifier` in the constructor.
2. Write a fake `Notifier` that records messages, and test `ReminderService.remindAll` with it.
3. A constructor takes seven dependencies. Which official rules suggest a redesign?
4. Explain to a teammate, in one sentence, the difference between DIP and DI.

---

Next: [DDD fundamentals](../ddd-fundamentals/README.md)

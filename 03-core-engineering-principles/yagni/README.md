# YAGNI — You Are Not Going To Need It

> Back to [Core principles](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official statement

🏢 **Official Amalitech (§2.2, p.5):** YAGNI: you are not going to need it. Do not add functionality until it is needed.

## In simple English

Do not build for a future that may never arrive. Features you guess at cost time to write, test and maintain, and they are often wrong when the real need comes.

## Why it matters

- ✅ **Industry best practice:** Unused code still has to be read, compiled, tested and secured.
- ✅ **Industry best practice:** Guesses about future requirements are usually wrong. When the real requirement arrives, your speculative design may be in the way.
- 🏢 **Official Amalitech (§10.2, p.24):** Dead code is "not accepted". Speculative code that nothing calls becomes dead code.

## BAD

```java
import java.util.List;

// Requirement: print a customer's name.
// Speculative design: "we might add XML and JSON later".
interface Exporter {
    String export(Customer customer);
}

abstract class AbstractExporter implements Exporter {
    protected abstract String format(Customer customer);

    public String export(Customer customer) {
        return format(customer);
    }
}

class PlainTextExporter extends AbstractExporter {
    protected String format(Customer customer) {
        return customer.name();
    }
}

class ExporterRegistry {
    private final List<Exporter> exporters;

    ExporterRegistry(List<Exporter> exporters) {
        this.exporters = exporters;
    }

    Exporter byIndex(int i) {
        return exporters.get(i);
    }
}

record Customer(String name) {}
```

### What is wrong?

Four types and a registry for one output format. Nothing uses the registry. The abstract class has one subclass.

## GOOD

```java
record Customer(String name) {}

class CustomerPrinter {
    String print(Customer customer) {
        return customer.name();
    }
}
```

### What improved?

It does what was asked. When a second format is really needed, extract an interface then. Modern IDEs make that refactoring a few clicks.

## YAGNI does not mean "ignore design"

- ✅ **Industry best practice:** Keep the code easy to change (small methods, clear names, tests). That is how you stay safe *without* guessing.
- ✅ **Industry best practice:** YAGNI is about **features and flexibility**, not about quality. Do not skip tests, error handling, or security because "we don't need them yet".
- 🏢 **Official Amalitech (§9, p.22):** 100% coverage is required. YAGNI does not remove that.

## YAGNI and SOLID

- 🏢 **Official Amalitech (§12, p.28):** SOLID is "strongly encouraged".
- ✅ **Industry best practice:** Apply OCP and DIP where change is observed or testability needs it, not for every class. A class with one implementation and no test need rarely deserves an interface.

## Practical example: configuration

✅ **Industry best practice** (not from the PDF). Need: one timeout value. Do not add a configuration framework, hot reload and a database-backed settings table. Use a named constant (🏢 §3.4, p.7) or one property. Move on when a second setting needs a different lifetime.

```java
import java.time.Duration;

class HttpClientSettings {
    static final Duration CONNECT_TIMEOUT = Duration.ofSeconds(5);
}
```

## Exercises

1. Find an interface in your code with one implementation and no tests that need to replace it. Is it needed?
2. List three methods in a project that no one calls. Delete them (they are in git history, 🏢 §10.2).
3. Explain the difference between YAGNI and "being lazy about tests".
4. A teammate says "we will need multi-currency later". Write a reply that respects YAGNI while keeping the code easy to change (hint: a `Money` value type).

---

Next: [Composition over inheritance](../composition-over-inheritance/README.md)

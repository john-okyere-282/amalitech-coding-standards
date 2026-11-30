# Access Modifiers

> Back to [Java standards](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## What the PDF says

The PDF has no section titled "access modifiers". These official rules apply:

- 🏢 **§8, p.21:** "Hide internal structure. Keep fields private and expose behaviour, not data."
- 🏢 **§8, p.21:** "Avoid hybrids: a class that is half object (behaviour) and half data structure (public fields...)."
- 🏢 **§3.5, p.7:** member prefixes such as `m_` and `_` are not used. The modifier, not the name, shows visibility.
- 🏢 **§4.1, pp.8–9:** the good `PasswordService` example makes its helper methods `private`.
- 🏢 **§8, p.21:** the good `Membership` example is a `final class` with private fields.
- 🏢 **§11.1, p.26:** one top-level class per file.

The rest is ✅ **Industry best practice**.

## The four levels

| Modifier | Visible to | Typical use (✅ industry) |
|----------|-----------|--------------------------|
| `private` | the same class | fields, helper methods |
| *(none)* package-private | the same package | feature-internal classes and methods |
| `protected` | the package and subclasses | members designed for subclassing (use rarely) |
| `public` | everyone | the deliberate API of a module |

## Rule of thumb: the narrowest scope that works

- ✅ Start `private`. Widen only when another class needs access.
- ✅ Prefer package-private for classes inside a feature package. The package's public API is then small.
- 🏢 **§8, p.21:** fields are private (this is mandatory in the PDF).
- ✅ Avoid `protected` fields. They let subclasses depend on parent internals. 🏢 §8 (p.21) already says a base class should know nothing about its subclasses, and §12.3 (pp.29–30) shows `protected` fields in the `Rectangle` example that makes `Square` break LSP.

## BAD

```java
class OrderBad {
    public double total;            // anyone can set a negative total
    protected int itemCount;        // subclasses and the whole package see it
    public java.util.List<String> items = new java.util.ArrayList<>();
}
```

### What is wrong?

Callers can bypass every rule: set `total` to anything, add items without updating `itemCount`. The class cannot protect itself.

## GOOD

```java
import java.util.ArrayList;
import java.util.List;

final class Order {
    private final List<String> items = new ArrayList<>();

    void addItem(String item) {
        if (item == null || item.isBlank()) {
            throw new IllegalArgumentException("item is required");
        }
        items.add(item);
    }

    int itemCount() {
        return items.size();
    }

    List<String> items() {
        return List.copyOf(items); // callers get a copy, not the internal list
    }
}
```

### What improved?

- 🏢 Fields are private; behaviour is exposed (§8).
- ✅ `itemCount` cannot disagree with `items`, because it is derived.
- ✅ The getter returns an immutable copy, so callers cannot modify the internal list ("defensive copy").
- ✅ `final class` stops subclasses from weakening the rules. The PDF's `Membership` is `final` too (§8, p.21).

## `public` on interface members and records

- ✅ Interface methods are implicitly `public`. Implementations must declare `public`, as in the PDF's `MinimumAgeRule.check` (§12.2, p.29).
- ✅ Record components are exposed through accessor methods automatically. Records suit plain data carriers (🏢 §8, p.21).

## Utility and helper methods

- 🏢 **§8, p.21:** prefer instance methods to static methods, so behaviour can be replaced and tested.
- ✅ A `private static` helper that is pure (no state, no I/O) is fine. A `public static` method that calls a database or the clock is hard to replace in tests.

## Exercises

1. Find a class with a `public` field. Make it `private`. What breaks? Fix the callers by moving logic into the class.
2. Which of your classes can be package-private instead of public?
3. List the `protected` members in your code. Does each have a subclass that needs it?
4. Why does returning `List.copyOf(items)` protect the class? What does it cost?

---

Next: [Exception handling and logging](../exception-handling-logging/README.md)

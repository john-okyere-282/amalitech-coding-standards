# Composition over Inheritance

> Back to [Core principles](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official statement

🏢 **Official Amalitech (§2.2, p.5):** Composition over inheritance: design types around what they do, not what they are. Prefer holding a collaborator to extending a class.

Related official rules:

- 🏢 §8, p.21: "A base class should know nothing about its subclasses."
- 🏢 §12.3, pp.29–30: LSP. Every subclass must be usable wherever its parent is expected. The `Square extends Rectangle` example shows inheritance going wrong.
- 🏢 §12.5, p.31: depend on abstractions. Composition with an interface is how DIP is done in practice.

## In simple English

Inheritance says "a Dog **is an** Animal". Composition says "a Car **has an** Engine". When you inherit, you get everything the parent has, including things you did not want, and you are stuck with the parent's design. When you compose, you pick the parts you need and can swap them.

## Why it matters

- ✅ **Industry best practice:** Subclasses are tightly coupled to the parent. A change in the parent can break every child (the "fragile base class" problem).
- ✅ **Industry best practice:** Java has single inheritance only. You can use composition to combine many behaviours.
- ✅ **Industry best practice:** Composed parts can be replaced in tests.

## BAD

Inheritance used only to reuse code:

```java
import java.util.ArrayList;

// A "Stack" that extends ArrayList to reuse storage
class StackBad<T> extends ArrayList<T> {
    void push(T item) {
        add(item);
    }

    T pop() {
        return remove(size() - 1);
    }
}

class StackBadDemo {
    public static void main(String[] args) {
        StackBad<String> stack = new StackBad<>();
        stack.push("a");
        stack.push("b");
        stack.add(0, "oops"); // inherited method breaks the stack's contract
        System.out.println(stack);
    }
}
```

### What is wrong?

A stack should only allow push and pop at the top. Because `StackBad` *is an* `ArrayList`, callers can insert in the middle. It also breaks [LSP](../../02-solid-principles/lsp/README.md) thinking: the type promises list behaviour that a stack should refuse.

## GOOD

```java
import java.util.ArrayList;
import java.util.List;

class Stack<T> {
    private final List<T> items = new ArrayList<>();

    void push(T item) {
        items.add(item);
    }

    T pop() {
        if (items.isEmpty()) {
            throw new IllegalStateException("Stack is empty");
        }
        return items.remove(items.size() - 1);
    }

    int size() {
        return items.size();
    }
}
```

### What improved?

- 🏢 The class holds a collaborator (`items`) instead of extending it (§2.2).
- ✅ Only the operations you choose are exposed. The storage can later change to `ArrayDeque` without callers noticing.
- 🏢 Fields are private and behaviour is exposed (§8, p.21).

## Practical example: pluggable behaviour

✅ **Industry best practice** (not from the PDF). Instead of `PremiumOrder extends Order` and `GiftOrder extends Order`, hold a `PricingPolicy`.

```java
interface PricingPolicy {
    double apply(double subtotal);
}

class StandardPricing implements PricingPolicy {
    public double apply(double subtotal) { return subtotal; }
}

class PremiumPricing implements PricingPolicy {
    public double apply(double subtotal) { return subtotal * 0.9; }
}

class Order {
    private final double subtotal;
    private final PricingPolicy pricing;

    Order(double subtotal, PricingPolicy pricing) {
        this.subtotal = subtotal;
        this.pricing = pricing;
    }

    double total() {
        return pricing.apply(subtotal);
    }
}
```

The pricing rule can change at run time or in a test without creating a new subclass of `Order`.

## When inheritance is fine

- ✅ **Industry best practice:** A true, stable "is-a" relationship where the child honours the parent's contract, and the parent was designed for extension. Sealed hierarchies of records (as in the PDF's `Shape`, §12.3, p.30) are a safe form because the parent is an interface with no inherited state.
- ✅ **Industry best practice:** Implementing interfaces is not the problem. Extending concrete classes for convenience is.

## Exercises

1. Find a class that extends another only to reuse a few methods. Rewrite it using a field.
2. Explain how composition helps you follow DIP (§12.5).
3. Replace `PremiumOrder extends Order` with the `PricingPolicy` approach and add a `HolidayPricing` without touching `Order`.
4. Why does the PDF's `Shape` example use an interface instead of `Square extends Rectangle`?

---

Next: [Encapsulation](../encapsulation/README.md)

# L — Liskov Substitution Principle (LSP)

> Back to [SOLID](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official statement

🏢 **Official Amalitech (§12.3, p.29):** Every subclass must be usable wherever its parent class is expected, without the caller noticing a difference.

Related official rule: 🏢 §8, p.21, "A base class should know nothing about its subclasses."

## In simple English

If a recipe says "use any pan", every pan you hand over must work. A pan with no bottom is still shaped like a pan, but it breaks the recipe. In code, if a method accepts a `Rectangle`, then any subclass of `Rectangle` must behave the way a `Rectangle` promises. If a subclass surprises the caller, inheritance was the wrong tool.

## Why it matters

- ✅ **Industry best practice:** Code that takes a parent type should not need `instanceof` checks to survive its children.
- ✅ **Industry best practice:** Polymorphism is only useful if all implementations honour the same contract.
- 🏢 **Official Amalitech (§2.2, p.5):** "Composition over inheritance" gives a way out when subclassing breaks the contract.

## BAD

The official bad example (§12.3, p.30). The PDF notes that it puts short members on one line to fit the page; here they are expanded.

```java
class Rectangle {
    protected int width;
    protected int height;

    void setWidth(int width) {
        this.width = width;
    }

    void setHeight(int height) {
        this.height = height;
    }

    int area() {
        return width * height;
    }
}

class Square extends Rectangle {
    @Override
    void setWidth(int width) {
        this.width = width;
        this.height = width;
    }

    @Override
    void setHeight(int height) {
        this.width = height;
        this.height = height;
    }
}

class Renderer {
    int areaOfFourByFive(Rectangle rectangle) {
        rectangle.setWidth(4);
        rectangle.setHeight(5);
        return rectangle.area(); // 25 for a Square, not 20
    }
}
```

### What is wrong?

`Renderer` assumes that for a `Rectangle`, setting width does not change height. `Square` breaks that assumption. A `Square` is a square in geometry, but as a *mutable object with independent setters* it is not substitutable for a `Rectangle`. The caller sees 25 instead of 20 and cannot know why without reading `Square`.

## GOOD

The official good example (§12.3, p.30): a sealed interface and two immutable records.

```java
sealed interface Shape permits Rectangle, Square {
    int area();
}

record Rectangle(int width, int height) implements Shape {
    public int area() {
        return width * height;
    }
}

record Square(int side) implements Shape {
    public int area() {
        return side * side;
    }
}

class ShapeDemo {
    public static void main(String[] args) {
        Shape[] shapes = {new Rectangle(4, 5), new Square(4)};
        for (Shape shape : shapes) {
            System.out.println(shape.area());
        }
    }
}
```

### What improved?

- 🏢 "Square no longer pretends to be a Rectangle with different rules. Both are Shapes, and any code that works with a Shape works with either" (§12.3, p.30).
- ✅ Records are immutable, so there are no setters to override incorrectly.
- ✅ `sealed` lists the permitted implementations, so the compiler knows the full set.

## Signs of an LSP violation (✅ industry practice)

| Sign | Example |
|------|---------|
| Subclass throws where the parent did not | `override void save() { throw new UnsupportedOperationException(); }` |
| Subclass does nothing where the parent did something | Empty override of `close()` |
| Subclass needs stronger inputs than the parent | Parent accepts negatives, child rejects them |
| Subclass returns weaker results than the parent | Parent never returns `null`, child does |
| Callers use `instanceof` | `if (shape instanceof Square)` |

## Practical example: payment methods

✅ **Industry best practice** (not from the PDF).

```java
interface PaymentMethod {
    boolean canRefund();
    void pay(double amount);
}

class CardPayment implements PaymentMethod {
    public boolean canRefund() { return true; }
    public void pay(double amount) { System.out.println("Card paid " + amount); }
}

class CashPayment implements PaymentMethod {
    public boolean canRefund() { return false; }
    public void pay(double amount) { System.out.println("Cash paid " + amount); }
}

class Cashier {
    void refund(PaymentMethod method, double amount) {
        if (!method.canRefund()) {
            throw new IllegalStateException("This payment method cannot be refunded");
        }
        System.out.println("Refunded " + amount);
    }
}
```

If the base type had a `refund()` method that `CashPayment` overrode with `throw new UnsupportedOperationException()`, callers would fail at run time. The contract above makes the limitation visible with `canRefund()`. (An even stronger design splits refundable payments into a separate interface: see [ISP](../isp/README.md).)

## Exercises

1. Explain in two sentences why `Square extends Rectangle` fails when both are mutable but works better with records.
2. Find an `instanceof` check in your code. Does the parent type need to change?
3. A `ReadOnlyList` extends `ArrayList` and throws on `add`. Which part of §12.3 does it break? How would you redesign it (hint: composition, §2.2)?
4. Write a test that passes every `Shape` through the same code path and checks only the contract, `area() >= 0`.

---

Next: [ISP](../isp/README.md)

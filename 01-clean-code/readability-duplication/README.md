# Readability and Duplication

> Back to [Clean Code](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Readability

- 🏢 **Official Amalitech (§2.2, p.5), "Favour readability":** A machine can read your code; make sure a person can too. When working with others, prefer readability over conciseness.
- 🏢 **Official Amalitech (§2.1, p.5):** Clean code can be read and enhanced by a developer other than its original author.
- 🏢 **Official Amalitech (§2.2, p.5), "Practise consistency":** If you decide to do something a certain way, do it that way throughout the project. If you must depart from the choice, explain why in a comment.

### Readability beats cleverness

```java
import java.util.List;

class SumBad {
    // terse, but the reader must decode it
    static int f(List<Integer> l) {
        return l.stream().filter(x -> x % 2 == 0).mapToInt(x -> x * x).sum();
    }
}

class SumGood {
    static int sumOfSquaresOfEvenNumbers(List<Integer> numbers) {
        return numbers.stream()
                .filter(SumGood::isEven)
                .mapToInt(SumGood::square)
                .sum();
    }

    private static boolean isEven(int number) {
        return number % 2 == 0;
    }

    private static int square(int number) {
        return number * number;
    }
}
```

**What is wrong with the first version?** The logic is identical, but `f`, `l` and `x` hide the intent (§3.1, §3.5 table) and everything is on one line. The second version names every step. 🏢 The principle is official (§2.2). The specific rewrite is ✅ our example.

### Practical readability habits

| Habit | Label |
|-------|-------|
| Name the intent, not the mechanism (§3) | 🏢 §3.1, p.6 |
| One method, one thing (§4.2) | 🏢 §4.2, p.9 |
| Keep lines short (100 column limit) | 🏢 §11.1, p.26 |
| Prefer positive conditions (`isActive` over `!isInactive`) | ✅ Industry best practice |
| Use early returns (guard clauses) to avoid deep nesting | ✅ Industry best practice |
| Avoid more than about three nesting levels | ✅ Industry best practice |

### Guard clauses (✅ industry practice)

```java
class DiscountBad {
    int discount(Integer age) {
        int result = 0;
        if (age != null) {
            if (age >= 60) {
                result = 20;
            } else {
                if (age < 18) {
                    result = 10;
                }
            }
        }
        return result;
    }
}

class DiscountGood {
    private static final int SENIOR_AGE = 60;
    private static final int MINOR_AGE = 18;
    private static final int SENIOR_PERCENT = 20;
    private static final int MINOR_PERCENT = 10;

    int discountPercent(Integer age) {
        if (age == null) {
            return 0;
        }
        if (age >= SENIOR_AGE) {
            return SENIOR_PERCENT;
        }
        if (age < MINOR_AGE) {
            return MINOR_PERCENT;
        }
        return 0;
    }
}
```

## Duplication (DRY)

- 🏢 **Official Amalitech (§2.2, p.5), DRY:** Do not repeat yourself. Every piece of knowledge must have a single, unambiguous, authoritative representation in the codebase.
- 🏢 **Official Amalitech (§3.4, p.7):** A named constant means that when the value changes, it changes in one place. This is DRY applied to values.

More on DRY: [03 DRY](../../03-core-engineering-principles/dry/README.md).

### Duplicated logic

```java
// BAD: same rule written twice
class PriceBad {
    double studentPrice(double base) {
        return base - base * 20 / 100;
    }

    double seniorPrice(double base) {
        return base - base * 20 / 100;
    }
}

// GOOD: one authoritative representation
class PriceGood {
    private static final int DISCOUNT_PERCENT = 20;

    double studentPrice(double base) {
        return discounted(base);
    }

    double seniorPrice(double base) {
        return discounted(base);
    }

    private double discounted(double base) {
        return base - base * DISCOUNT_PERCENT / 100;
    }
}
```

### Warning: not all similar code is duplication

- ✅ **Industry best practice:** DRY is about duplicated *knowledge*, not duplicated *text*. Two methods that look alike today but change for different reasons should stay separate. Merging them couples unrelated features.
- ✅ **Industry best practice:** The "rule of three": tolerate one repeat, extract on the third.
- 🏢 **Official Amalitech (§2.2, p.5):** KISS also applies. "Can this be written in a simpler way?" An abstraction that is harder to read than the repetition it replaces is not an improvement.

## Exercises

1. Search a project for a number that appears in two or more places. Replace with one constant.
2. Rewrite a method with three nested `if` blocks using guard clauses.
3. Give one example of two similar methods that you should **not** merge. Explain why in terms of reasons to change.
4. Choose a clever one-liner you wrote. Would a teammate understand it in 10 seconds? If not, expand it.

---

Next: [Code smells and refactoring](../code-smells-refactoring/README.md)

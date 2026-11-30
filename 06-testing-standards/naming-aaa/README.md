# Test Naming and Arrange-Act-Assert

> Back to [Testing](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## What the PDF says

- 🏢 **§9, p.22:** tests must be **clear**: "it states what it is testing, in its name."
- 🏢 **§9, p.22:** tests must be readable, simple and clean.
- 🏢 **§9, p.22:** "a single concept per test". Several assertions about the *same behaviour* are fine (`assertAll`); testing several behaviours in one test is not.
- 🏢 **§9, pp.22–23:** the official example uses method names `handlesThirtyOneDayMonths`, `handlesLeapYears`, `handlesNonLeapYears`.

The PDF does not give a naming pattern or the Arrange-Act-Assert (AAA) structure. Those are ✅ **Industry best practice** below.

## Naming

The official requirement is that the name tells you what is tested. The official examples use plain camelCase sentences with no `test` prefix.

### BAD names

```java
class NamingBad {
    void test1() { }
    void testDiscount() { }
    void handlesDateBoundaries() { }  // the PDF's bad example: three behaviours in one
}
```

- `test1`: says nothing (🏢 §9, p.22 "clear").
- `testDiscount`: which behaviour? Which case?
- `handlesDateBoundaries`: names several behaviours, a sign of breaking "single concept per test".

### Good patterns (✅ industry; choose one and be consistent, 🏢 §2.2 p.5 "practise consistency")

| Pattern | Example |
|---------|---------|
| `behaviour` / `behaviourWhenCondition` | `handlesLeapYears`, `rejectsNegativeAmount` |
| `method_condition_expectedResult` | `withdraw_amountAboveBalance_throwsInsufficientFunds` |
| `shouldDoXWhenY` | `shouldRefuseCancellationWhenTicketUsed` |
| JUnit 5 `@DisplayName("...")` | `@DisplayName("A used ticket cannot be cancelled")` |

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

class Wallet {
    private long balance;

    Wallet(long balance) {
        this.balance = balance;
    }

    void withdraw(long amount) {
        if (amount > balance) {
            throw new IllegalArgumentException("Insufficient funds");
        }
        balance -= amount;
    }

    long balance() {
        return balance;
    }
}

class WalletTest {
    @Test
    void withdrawalReducesBalance() {
        Wallet wallet = new Wallet(100);

        wallet.withdraw(30);

        assertEquals(70, wallet.balance());
    }

    @Test
    @DisplayName("Withdrawing more than the balance is rejected")
    void rejectsWithdrawalAboveBalance() {
        Wallet wallet = new Wallet(100);

        assertThrows(IllegalArgumentException.class, () -> wallet.withdraw(101));
    }
}
```

## Arrange-Act-Assert (✅)

Every test has three parts, separated by blank lines (🏢 the PDF encourages vertical openness between concepts, §7.2, p.17):

1. **Arrange:** set up the object and inputs.
2. **Act:** call the one thing under test.
3. **Assert:** check the result.

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.Test;

class Cart {
    private int total;

    void add(int price) {
        total += price;
    }

    int total() {
        return total;
    }
}

class CartTest {
    @Test
    void totalIsSumOfItemPrices() {
        // Arrange
        Cart cart = new Cart();
        cart.add(10);
        cart.add(15);

        // Act
        int total = cart.total();

        // Assert
        assertEquals(25, total);
    }
}
```

(Some teams drop the `// Arrange` comments and rely on blank lines. 🏢 The PDF's comment rule (§10.1, p.24) discourages comments that only restate the code, so blank lines alone are enough once the team knows the pattern.)

### One Act per test

If you have two "Act" steps, you likely have two concepts. 🏢 Split them (§9, p.22).

## Single concept vs many assertions

🏢 **Official Amalitech (§9, p.22):** "Several assertions about the same behaviour are fine (JUnit 5's `assertAll` groups them)."

```java
import static org.junit.jupiter.api.Assertions.assertAll;
import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.Test;

record FullName(String first, String last) {
    static FullName parse(String text) {
        String[] parts = text.split(" ", 2);
        return new FullName(parts[0], parts[1]);
    }
}

class FullNameTest {
    @Test
    void parsesFirstAndLastName() {
        FullName name = FullName.parse("Ama Mensah");

        assertAll(
                () -> assertEquals("Ama", name.first()),
                () -> assertEquals("Mensah", name.last()));
    }
}
```

Both assertions describe one behaviour (parsing a name), so one test is fine. `assertAll` reports every failing assertion, not just the first.

## Readability tips (✅)

- Put the expected value first: `assertEquals(expected, actual)`.
- Name variables for their meaning (`expectedTotal`), not `result1`.
- Keep test data minimal. Show only what matters to this behaviour.
- A test should read without scrolling. 🏢 "A test that is hard to read is not acceptable" (§9, p.22).
- Avoid logic in tests (`if`, loops). A test with branches needs its own test.

## Exercises

1. Rename `test1`, `testDiscount` and `handlesDateBoundaries` so each names exactly one behaviour.
2. Take a test with two Act steps and split it into two tests.
3. Convert a series of separate `assertEquals` on one object into one `assertAll`.
4. Pick a naming pattern for your team and write it in the testing methodology document the PDF requires (§9, p.23).

---

Next: [Coverage and mocking](../coverage-mocking/README.md)

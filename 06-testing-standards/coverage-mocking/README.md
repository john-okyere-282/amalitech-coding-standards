# Coverage, Mutation Testing and Mocking

> Back to [Testing](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official coverage rule

🏢 **Official Amalitech (§9, p.22):** "AmaliTech requires 100% coverage of statements and branches."

| Term (✅ industry definition) | Meaning |
|-------------------------------|---------|
| Statement coverage | Every statement ran at least once |
| Branch coverage | Every outcome of every decision (`if`, `?:`, `&&`, loop condition, `switch`) ran at least once |

100% *statement* coverage can still miss branches. Example: `if (x) { a(); }` with only `x == true` covers every statement, but the `x == false` branch never ran. 🏢 The PDF therefore asks for both.

```java
class Fee {
    long feeFor(long amount, boolean member) {
        long fee = amount / 100;
        if (member) {
            fee = fee / 2;
        }
        return fee;
    }
}
```

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.Test;

class FeeTest {
    private final Fee fee = new Fee();

    @Test
    void membersPayHalfTheStandardFee() {
        assertEquals(5, fee.feeFor(1000, true));
    }

    @Test
    void nonMembersPayTheStandardFee() {
        assertEquals(10, fee.feeFor(1000, false));
    }
}

// Stub so this block compiles. Fee is the class shown above.
class Fee {
    long feeFor(long amount, boolean member) {
        long fee = amount / 100;
        return member ? fee / 2 : fee;
    }
}
```

The first test alone covers every statement. Both are needed for branch coverage.

(Note: 🏢 §4.5, p.11 says to avoid flag arguments. `member` here is a flag, kept only to show a branch. A better design would price by customer type.)

## Coverage is necessary but not sufficient (official, p.22)

🏢 **Official Amalitech (§9, p.22):** "A test with no meaningful assertion still counts towards coverage. Every test must make an assertion that would fail if the behaviour it covers were wrong; a suite that reaches 100% without such assertions does not meet this standard."

### BAD: 100% coverage, zero value

```java
import org.junit.jupiter.api.Test;

class FeeCoverageOnlyTest {
    private final Fee fee = new Fee();

    @Test
    void runsBothBranches() {
        fee.feeFor(1000, true);   // no assertion
        fee.feeFor(1000, false);  // no assertion
    }
}

// Stub so this block compiles. Fee is the class shown above.
class Fee {
    long feeFor(long amount, boolean member) {
        long fee = amount / 100;
        return member ? fee / 2 : fee;
    }
}
```

All statements and branches execute. Yet if `fee / 2` were changed to `fee * 2`, this suite would still pass. 🏢 It does not meet the standard.

### GOOD

The `FeeTest` above asserts exact values. If the halving were wrong, `membersPayHalfTheStandardFee` would fail.

## Mutation testing and PIT

🏢 **Official Amalitech (§9, p.22):** "Mutation testing (for example PIT) is a practical way to check this."

✅ How mutation testing works (not described in the PDF): a tool changes your code in small ways ("mutants"), such as `>` to `>=`, `+` to `-`, or removing a call. It then runs your tests. If the tests still pass, the mutant "survived", which shows a gap in assertions. **Mutation score** = killed mutants / total mutants.

✅ PIT (also called Pitest) is the usual tool for Java. Typical Maven configuration:

```xml
<plugin>
  <groupId>org.pitest</groupId>
  <artifactId>pitest-maven</artifactId>
  <version><!-- check the latest release --></version>
  <dependencies>
    <dependency>
      <groupId>org.pitest</groupId>
      <artifactId>pitest-junit5-plugin</artifactId>
      <version><!-- check the latest release --></version>
    </dependency>
  </dependencies>
</plugin>
```

Run: `mvn org.pitest:pitest-maven:mutationCoverage`. The report lists surviving mutants per line.

🏢 The PDF names PIT only as an example. It sets **no mutation-score threshold**. Your team may agree one in its testing methodology (§9, p.23).

## Coverage tools (✅)

- JaCoCo is the common line and branch coverage tool for Maven and Gradle. Configure a rule so the build fails below the agreed threshold (the official target is 100%).
- Exclude only generated code and trivial boilerplate, and record every exclusion in the project documentation. 🏢 The PDF does not discuss exclusions, so agree them explicitly in the testing methodology (§9, p.23).

## Test doubles (✅)

The PDF does not mention mocking. These terms are ✅ **industry** vocabulary:

| Double | Purpose |
|--------|---------|
| Dummy | Fills a parameter, never used |
| Stub | Returns canned answers |
| Fake | Simple working implementation (in-memory repository) |
| Mock | Records calls so the test can verify them |
| Spy | Real object wrapped to observe calls |

🏢 The enabling rule is DIP (§12.5, p.31): "in a test, a fake". A class that receives its collaborators can be tested with doubles.

### Hand-written fake

```java
import java.util.ArrayList;
import java.util.List;

interface Mailer {
    void send(String to, String body);
}

class RecordingMailer implements Mailer {
    final List<String> sentTo = new ArrayList<>();

    public void send(String to, String body) {
        sentTo.add(to);
    }
}

class Reminder {
    private final Mailer mailer;

    Reminder(Mailer mailer) {
        this.mailer = mailer;
    }

    void remind(List<String> users) {
        users.forEach(user -> mailer.send(user, "Reminder"));
    }
}
```

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import java.util.List;
import org.junit.jupiter.api.Test;

class ReminderFakeTest {
    @Test
    void sendsOneMessageToEachUser() {
        RecordingMailer mailer = new RecordingMailer();

        new Reminder(mailer).remind(List.of("ama", "kofi"));

        assertEquals(List.of("ama", "kofi"), mailer.sentTo);
    }
}

// Stubs so this block compiles. These types are shown above.
interface Mailer {
    void send(String to, String body);
}
class RecordingMailer implements Mailer {
    final java.util.List<String> sentTo = new java.util.ArrayList<>();
    public void send(String to, String body) { sentTo.add(to); }
}
class Reminder {
    private final Mailer mailer;
    Reminder(Mailer mailer) { this.mailer = mailer; }
    void remind(java.util.List<String> users) {
        users.forEach(user -> mailer.send(user, "Reminder"));
    }
}
```

### Mockito (✅ widely used, not named in the PDF)

```java
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;

import java.util.List;
import org.junit.jupiter.api.Test;

class ReminderMockTest {
    @Test
    void sendsReminderToEachUser() {
        Mailer mailer = mock(Mailer.class);

        new Reminder(mailer).remind(List.of("ama"));

        verify(mailer).send("ama", "Reminder");
    }

    @Test
    void sendsNothingWhenThereAreNoUsers() {
        Mailer mailer = mock(Mailer.class);

        new Reminder(mailer).remind(List.of());

        verify(mailer, never()).send(org.mockito.ArgumentMatchers.anyString(),
                org.mockito.ArgumentMatchers.anyString());
    }
}

// Stubs so this block compiles. These types are shown above.
interface Mailer {
    void send(String to, String body);
}
class Reminder {
    private final Mailer mailer;
    Reminder(Mailer mailer) { this.mailer = mailer; }
    void remind(java.util.List<String> users) {
        users.forEach(user -> mailer.send(user, "Reminder"));
    }
}
```

### Mocking guidelines (✅)

- Mock your own boundaries (repositories, gateways), not value types or the class under test.
- Prefer fakes over mocks when the behaviour is simple. Tests then check outcomes, not call sequences.
- Do not over-verify. Asserting every call ties tests to the implementation and breaks on refactoring. 🏢 Tests must stay "simple" and "readable" (§9, p.22).
- Do not mock what you do not own without a wrapper (wrap a third-party client in your own interface first).

## Exercises

1. Write tests so that `Fee` has 100% branch coverage *and* each assertion would fail if `/ 2` became `* 2`.
2. Take a test with no assertion and give it a meaningful one.
3. Run a coverage tool on a class of yours. Which branch is not covered? Write the missing test.
4. Replace the Mockito test with a fake, or the fake with a mock. Which reads better? Why?

---

Next: [Independence, edge cases, testability](../independence-edge-cases-testability/README.md)

# Functions

> Back to [Clean Code](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

🏢 **Official Amalitech (§4, p.8):** In Java, functions are methods. AmaliTech engineers follow the principles below when writing them.

## 1. Functions should be small

- 🏢 **Official Amalitech (§4.1, p.8):** Methods should be small, and rarely longer than 20 lines. The longer a method grows, the more likely it is to do several things and to have side effects.
- 🏢 **Official Amalitech (§4.1, p.8):** If a method is long, refactor it into smaller methods. A method that does one thing is naturally small.

The official example (`PasswordService`, pp.8–9) takes one 25-line method and splits it into `checkPasswordCanChange`, `changeUserPassword`, `changeAdminPassword`, `storeNewPassword` and `sendPasswordChangedEmails`. The top-level method then reads like a short outline.

Here is a compact version you can compile:

```java
class PasswordFlow {
    void changePassword(String user) {
        validate(user);
        if (isAdmin(user)) {
            changeAdmin(user);
        } else {
            changeRegular(user);
        }
    }

    private boolean isAdmin(String user) {
        return user.startsWith("admin-");
    }

    private void validate(String user) {
        if (user == null || user.isBlank()) {
            throw new IllegalArgumentException("user is required");
        }
    }

    private void changeAdmin(String user) {
        store(user);
        System.out.println("Notify all addresses for " + user);
    }

    private void changeRegular(String user) {
        store(user);
    }

    private void store(String user) {
        System.out.println("Password stored for " + user);
    }
}
```

## 2. A function should do one thing

- 🏢 **Official Amalitech (§4.2, p.9):** A method should do one thing, and its name should say what that thing is. If you follow this rule, your methods will be small.

```java
import java.util.List;

interface Mailer { void send(String subscriber); }
interface Database { boolean isActive(String subscriber); }

// BAD: name says "email subscribers" but it also looks up and filters
class NewsletterBad {
    private final Database database;
    private final Mailer mailer;

    NewsletterBad(Database database, Mailer mailer) {
        this.database = database;
        this.mailer = mailer;
    }

    void emailSubscribers(List<String> subscribers) {
        for (String subscriber : subscribers) {
            if (database.isActive(subscriber)) {
                mailer.send(subscriber);
            }
        }
    }
}

// GOOD (official shape, §4.2 p.9): name tells the truth, helper isolates the lookup
class NewsletterGood {
    private final Database database;
    private final Mailer mailer;

    NewsletterGood(Database database, Mailer mailer) {
        this.database = database;
        this.mailer = mailer;
    }

    void emailActiveSubscribers(List<String> subscribers) {
        subscribers.stream()
                .filter(this::isActive)
                .forEach(mailer::send);
    }

    private boolean isActive(String subscriber) {
        return database.isActive(subscriber);
    }
}
```

**What was wrong?** The old name hid a filter. A caller who reads `emailSubscribers` would expect every subscriber to get mail. 🏢 The official improvement renames the method to `emailActiveSubscribers` and extracts `isActive`.

## 3. Few arguments

- 🏢 **Official Amalitech (§4.3, p.10):** Keep the number of parameters small. With more than three, the combinations to test multiply quickly. One or two is ideal; avoid three or more where you can, for example by grouping related values into a record.

```java
record DialogSpec(String title, String body, String buttonText, boolean cancellable) {}

record Dialog(String title, String body, String buttonText, boolean cancellable) {}

class DialogFactory {
    Dialog createDialog(DialogSpec spec) {
        return new Dialog(spec.title(), spec.body(), spec.buttonText(), spec.cancellable());
    }
}
```

## 4. No side effects

- 🏢 **Official Amalitech (§4.4, p.10):** A method has a side effect if it does anything other than take values in and return a value: changing state elsewhere, writing to a file, starting a session. Hidden side effects make code surprising and hard to test.
- 🏢 **Official Amalitech (§4.4, p.10):** In the official example `checkPassword` also calls `Session.initialize()`. Renaming it `checkPasswordAndInitializeSession` would expose the effect but reveal that it does two things. Keep checking and session start-up separate and let the caller decide.

```java
interface Cryptographer { String decrypt(String phrase, String password); }

record Account(String encodedPhrase) {}

class PasswordChecker {
    private final Cryptographer cryptographer;

    PasswordChecker(Cryptographer cryptographer) {
        this.cryptographer = cryptographer;
    }

    // Pure check: no session side effect
    boolean isPasswordValid(Account account, String password) {
        if (account == null) {
            return false;
        }
        return "Valid Password".equals(cryptographer.decrypt(account.encodedPhrase(), password));
    }
}

class LoginUseCase {
    boolean login(PasswordChecker checker, Account account, String password) {
        if (checker.isPasswordValid(account, password)) {
            startSession(account); // the caller decides when to start a session
            return true;
        }
        return false;
    }

    private void startSession(Account account) {
        System.out.println("Session started");
    }
}
```

## 5. Avoid flag arguments

- 🏢 **Official Amalitech (§4.5, p.11):** A flag argument is a boolean parameter that makes a method do one of two different things. It contradicts the single-responsibility principle. Split it into two methods the caller can choose between.

```java
import java.io.IOException;
import java.nio.file.*;

class ReportWriter {
    Path createFile(String name) throws IOException {
        return Files.createFile(Path.of(name));
    }

    Path createTemporaryFile(String name) throws IOException {
        return createFile(Path.of("temp", name).toString());
    }
}
```

## Extra guidance (not in the PDF)

- ✅ **Industry best practice:** Keep one level of abstraction per method. If a method mixes "send mail" with "format a string with `%` signs", split it.
- ✅ **Industry best practice:** Prefer returning a value or throwing over mutating an argument ("output parameters").
- ✅ **Industry best practice:** Command-query separation: a method either changes state or returns information, not both. This is the same idea as §4.4, stated more generally.
- ✅ **Industry best practice:** The 20-line figure is the official limit (§4.1). Many teams add a cyclomatic-complexity limit (for example 10) in static analysis. The PDF does not set one.

## Practical example

Take `void process(Order order, boolean sendEmail, boolean applyDiscount, boolean log)`. It has three flags and four arguments, which breaks §4.3 and §4.5. A cleaner shape: `Receipt process(Order order)` plus `Receipt processWithDiscount(Order order)`, and let the caller call a separate `notifier.confirm(receipt)`.

## Exercises

1. Write a method of 30 lines (any task) and refactor it until no method is longer than 20 lines. Name each new method after the single thing it does.
2. Convert `void drawShape(String type, int x, int y, int w, int h, boolean filled)` using a record, as in §4.3.
3. Find a `boolean` parameter in your own code. Split the method in two.
4. Find a method called `checkSomething` that also changes state. Separate the check from the change (§4.4).

---

Next: [Comments](../comments/README.md)

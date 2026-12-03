# §4 Functions (pp.8-11)

> Back to [Official reference](../README.md) · Previous: [§3](../s03-naming-conventions/README.md) · Next: [§5 Concurrency](../s05-concurrency/README.md)

**PDF pages:** 8-11 · **Changed in this edition:** none called out. All examples are Java.

🏢 (p.8) "In Java, functions are methods. AmaliTech engineers follow these principles when writing them."

## 4.1 Functions should be small (pp.8-9)

🏢 "Methods should be small, and rarely longer than 20 lines. The longer a method grows, the more likely it is to do several things and to have side effects."

🏢 "If a method is long, refactor it into smaller methods. A method that does one thing is naturally small."

BAD (p.8):

```java
// not compiled: PDF example (p.8), collaborators omitted
class PasswordService {
    void changePassword(String email, String oldPassword, String newPassword) {
        User user = users.findByEmail(email);
        if (user == null || !hasher.matches(oldPassword, user.passwordHash())) {
            throw new InvalidCredentialsException(email);
        }
        if (hasher.matches(newPassword, user.passwordHash())) {
            throw new PasswordReusedException(email);
        }
        if (user.isAdmin()) {
            user.setPasswordHash(hasher.hash(newPassword));
            users.save(user);
            sessions.endAllFor(user);
            String token = tokens.createRevertToken(user);
            for (String address : user.emailAddresses()) {
                mailer.send(address, "Your password was changed", token);
            }
        } else {
            if (!user.isEnabled()) {
                throw new AccountDisabledException(email);
            }
            user.setPasswordHash(hasher.hash(newPassword));
            users.save(user);
            sessions.endAllFor(user);
        }
    }
}
```

GOOD (pp.8-9):

```java
// not compiled: PDF example (pp.8-9), collaborators omitted
class PasswordService {
    void changePassword(String email, String oldPassword, String newPassword) {
        User user = users.findByEmail(email);
        checkPasswordCanChange(user, email, oldPassword, newPassword);
        if (user.isAdmin()) {
            changeAdminPassword(user, newPassword);
        } else {
            changeUserPassword(user, newPassword);
        }
    }

    private void checkPasswordCanChange(User user, String email,
                                        String oldPassword, String newPassword) {
        if (user == null || !hasher.matches(oldPassword, user.passwordHash())) {
            throw new InvalidCredentialsException(email);
        }
        if (hasher.matches(newPassword, user.passwordHash())) {
            throw new PasswordReusedException(email);
        }
    }

    private void changeUserPassword(User user, String newPassword) {
        if (!user.isEnabled()) {
            throw new AccountDisabledException(user.email());
        }
        storeNewPassword(user, newPassword);
    }

    private void changeAdminPassword(User user, String newPassword) {
        storeNewPassword(user, newPassword);
        sendPasswordChangedEmails(user);
    }

    private void storeNewPassword(User user, String newPassword) {
        user.setPasswordHash(hasher.hash(newPassword));
        users.save(user);
        sessions.endAllFor(user);
    }

    private void sendPasswordChangedEmails(User user) {
        String token = tokens.createRevertToken(user);
        for (String address : user.emailAddresses()) {
            mailer.send(address, "Your password was changed", token);
        }
    }
}
```

## 4.2 A function should do one thing (p.9)

🏢 "A method should do one thing, and its name should say what that thing is. If you follow this rule, your methods will be small."

BAD:

```java
// not compiled: PDF example (p.9), collaborators omitted
class NewsletterService {
    void emailSubscribers(List<Subscriber> subscribers) {
        for (Subscriber subscriber : subscribers) {
            SubscriberRecord subscriberRecord = database.lookup(subscriber);
            if (subscriberRecord.isActive()) {
                mailer.send(subscriber);
            }
        }
    }
}
```

GOOD:

```java
// not compiled: PDF example (p.9), collaborators omitted
class NewsletterService {
    void emailActiveSubscribers(List<Subscriber> subscribers) {
        subscribers.stream()
                .filter(this::isActive)
                .forEach(mailer::send);
    }

    private boolean isActive(Subscriber subscriber) {
        return database.lookup(subscriber).isActive();
    }
}
```

## 4.3 A function should have few arguments (p.10)

🏢 "Keep the number of parameters small. Fewer parameters make a method easier to understand and to test: with more than three, the combinations to test multiply quickly. One or two parameters is ideal; avoid three or more where you can, for example by grouping related values into a record."

BAD:

```java
// not compiled: PDF example (p.10)
class DialogFactory {
    Dialog createDialog(String title, String body, String buttonText, boolean cancellable) {
        return new Dialog(title, body, buttonText, cancellable);
    }
}
```

GOOD:

```java
// not compiled: PDF example (p.10)
record DialogSpec(String title, String body, String buttonText, boolean cancellable) {}

class DialogFactory {
    Dialog createDialog(DialogSpec spec) {
        return new Dialog(spec.title(), spec.body(), spec.buttonText(), spec.cancellable());
    }
}
```

## 4.4 A function should have no side effects (p.10)

🏢 "A method has a side effect if it does anything other than take values in and return a value: changing state elsewhere, writing to a file, starting a session. Hidden side effects make code surprising and hard to test."

BAD:

```java
// not compiled: PDF example (p.10), Session omitted
class UserValidator {
    private final Cryptographer cryptographer;
    private final UserGateway userGateway;

    UserValidator(Cryptographer cryptographer, UserGateway userGateway) {
        this.cryptographer = cryptographer;
        this.userGateway = userGateway;
    }

    boolean checkPassword(String userName, String password) {
        User user = userGateway.findByName(userName);
        if (user != null) {
            String phrase = cryptographer.decrypt(user.encodedPhrase(), password);
            if ("Valid Password".equals(phrase)) {
                Session.initialize();
                return true;
            }
        }
        return false;
    }
}
```

🏢 (p.10) "The method claims to check a password, but when the password is valid it also initialises a session. Renaming it checkPasswordAndInitializeSession would make the effect visible, but then the name shows that the method does two things. Keep checking and session start-up in separate methods, and let the caller decide."

## 4.5 Avoid flag arguments (p.11)

🏢 "A flag argument is a boolean parameter that makes a method do one of two different things. It contradicts the single-responsibility principle: split the method into two that the caller can choose between."

BAD:

```java
// not compiled: PDF example (p.11), imports omitted
class ReportWriter {
    Path createFile(String name, boolean temporary) throws IOException {
        if (temporary) {
            return Files.createFile(Path.of("temp", name));
        }
        return Files.createFile(Path.of(name));
    }
}
```

GOOD:

```java
// not compiled: PDF example (p.11), imports omitted
class ReportWriter {
    Path createFile(String name) throws IOException {
        return Files.createFile(Path.of(name));
    }

    Path createTemporaryFile(String name) throws IOException {
        return createFile(Path.of("temp", name).toString());
    }
}
```

## Rules summary

| ID | Rule | Page |
|----|------|------|
| R4.1 | Methods are small, rarely longer than 20 lines. | p.8 |
| R4.1a | A long method is refactored into smaller methods. | p.8 |
| R4.2 | A method does one thing, and its name says what. | p.9 |
| R4.3 | Few arguments: one or two ideal; avoid three or more, for example by grouping values into a record. | p.10 |
| R4.4 | No side effects. Do not hide actions such as starting a session in a "check" method. Do not solve it by renaming the method to include both actions. | p.10 |
| R4.5 | No flag (boolean) arguments. Split into two methods the caller can choose between. | p.11 |

## Where this is explained in the repository

- [01 Clean code: functions](../../01-clean-code/functions/README.md)
- [04 Java standards: method design](../../04-java-coding-standards/method-design/README.md)
- [01 Code smells and refactoring](../../01-clean-code/code-smells-refactoring/README.md)
- [09 Case: flag arguments](../../09-practical-code-reviews/01-flag-arguments/README.md)
- [08 Passwords: hidden side effects in a password check](../../08-security-and-reliability/passwords-secrets-logging/README.md)

---

Back: [§3](../s03-naming-conventions/README.md) · Next: [§5 Concurrency](../s05-concurrency/README.md)
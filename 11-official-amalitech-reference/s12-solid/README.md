# §12 The SOLID Principles (pp.28-31)

> Back to [Official reference](../README.md) · Previous: [§11](../s11-source-code-structure/README.md) · Next: [§13 Team responsibility](../s13-team-responsibility/README.md)

**PDF pages:** 28-31 · **Changed in this edition:** none called out beyond the Java examples. (The LSP example uses a `sealed` interface and records.)

🏢 (p.28) "SOLID, as described by Robert C. Martin:"

- **S:** Single-responsibility principle
- **O:** Open-closed principle
- **L:** Liskov substitution principle
- **I:** Interface segregation principle
- **D:** Dependency inversion principle

"These principles lead to software that is easier to maintain and extend as a project grows, and help to avoid code smells. AmaliTech strongly encourages its engineers to follow them."

## 12.1 Single-responsibility principle, SRP (p.28)

🏢 "A class should have one, and only one, reason to change: it should have one job."

BAD:

```java
// not compiled: PDF example (p.28), User and Settings omitted
class UserSettings {
    private final User user;

    UserSettings(User user) {
        this.user = user;
    }

    void changeSettings(Settings settings) {
        if (verifyCredentials()) {
            user.apply(settings);
        }
    }

    private boolean verifyCredentials() {
        return user.hasValidSession() && !user.isLocked();
    }
}
```

GOOD:

```java
// not compiled: PDF example (p.28), User and Settings omitted
class UserAuth {
    boolean verifyCredentials(User user) {
        return user.hasValidSession() && !user.isLocked();
    }
}

class UserSettings {
    private final User user;
    private final UserAuth auth;

    UserSettings(User user, UserAuth auth) {
        this.user = user;
        this.auth = auth;
    }

    void changeSettings(Settings settings) {
        if (auth.verifyCredentials(user)) {
            user.apply(settings);
        }
    }
}
```

## 12.2 Open-closed principle, OCP (p.29)

🏢 "Software entities (classes, modules, methods) should be open for extension but closed for modification: you can add new behaviour without changing code that already works."

BAD:

```java
// not compiled: PDF example (p.29), Registration omitted
class RegistrationValidator {
    List<String> validate(Registration registration) {
        List<String> problems = new ArrayList<>();
        if (registration.email() == null || !registration.email().contains("@")) {
            problems.add("A valid email address is required");
        }
        if (registration.age() < 16) {
            problems.add("Members must be at least 16");
        }
        // every new rule means editing this method
        return problems;
    }
}
```

GOOD:

```java
// not compiled: PDF example (p.29), Registration omitted
interface RegistrationRule {
    Optional<String> check(Registration registration);
}

class RegistrationValidator {
    private final List<RegistrationRule> rules;

    RegistrationValidator(List<RegistrationRule> rules) {
        this.rules = List.copyOf(rules);
    }

    List<String> validate(Registration registration) {
        return rules.stream()
                .map(rule -> rule.check(registration))
                .flatMap(Optional::stream)
                .toList();
    }
}

class MinimumAgeRule implements RegistrationRule {
    private static final int MINIMUM_AGE = 16;

    public Optional<String> check(Registration registration) {
        return registration.age() < MINIMUM_AGE
                ? Optional.of("Members must be at least " + MINIMUM_AGE)
                : Optional.empty();
    }
}
```

🏢 (p.29) "A new rule is a new class passed to the validator; RegistrationValidator itself does not change."

## 12.3 Liskov substitution principle, LSP (pp.29-30)

🏢 "Every subclass must be usable wherever its parent class is expected, without the caller noticing a difference."

BAD (p.30):

```java
// not compiled: PDF example (p.30)
class Rectangle {
    protected int width;
    protected int height;

    void setWidth(int width) { this.width = width; }
    void setHeight(int height) { this.height = height; }
    int area() { return width * height; }
}

class Square extends Rectangle {
    @Override void setWidth(int width) { this.width = width; this.height = width; }
    @Override void setHeight(int height) { this.width = height; this.height = height; }
}

class Renderer {
    int areaOfFourByFive(Rectangle rectangle) {
        rectangle.setWidth(4);
        rectangle.setHeight(5);
        return rectangle.area(); // 25 for a Square, not 20
    }
}
```

GOOD (p.30):

```java
// not compiled: PDF example (p.30)
sealed interface Shape permits Rectangle, Square {
    int area();
}

record Rectangle(int width, int height) implements Shape {
    public int area() { return width * height; }
}

record Square(int side) implements Shape {
    public int area() { return side * side; }
}
```

🏢 (p.30) "Square no longer pretends to be a Rectangle with different rules. Both are Shapes, and any code that works with a Shape works with either."

🏢 **Note (p.30):** "This example puts several short members on one line to fit the page; in production code, follow §7 and §11.1."

## 12.4 Interface segregation principle, ISP (pp.30-31)

🏢 "A client should never be forced to implement an interface it does not use, or to depend on methods it does not need."

BAD (p.30):

```java
// not compiled: PDF example (p.30), Document omitted
interface Device {
    void print(Document document);
    void scan(Document document);
    void fax(Document document);
}

class BasicPrinter implements Device {
    public void print(Document document) { /* prints */ }
    public void scan(Document document) { throw new UnsupportedOperationException(); }
    public void fax(Document document) { throw new UnsupportedOperationException(); }
}
```

GOOD (p.31):

```java
// not compiled: PDF example (p.31), Document omitted
interface Printer {
    void print(Document document);
}

interface Scanner {
    void scan(Document document);
}

class BasicPrinter implements Printer {
    public void print(Document document) { /* prints */ }
}

class OfficeMachine implements Printer, Scanner {
    public void print(Document document) { /* prints */ }
    public void scan(Document document) { /* scans */ }
}
```

## 12.5 Dependency inversion principle, DIP (p.31)

🏢 "Depend on abstractions, not on concrete classes. High-level modules should not depend on low-level modules; both should depend on abstractions."

BAD:

```java
// not compiled: PDF example (p.31), HttpInventoryRequester omitted
class InventoryTracker {
    // hard-wired to one implementation
    private final HttpInventoryRequester requester = new HttpInventoryRequester();

    void requestItems(List<String> items) {
        items.forEach(requester::requestItem);
    }
}
```

GOOD:

```java
// not compiled: PDF example (p.31)
interface InventoryRequester {
    void requestItem(String item);
}

class InventoryTracker {
    private final InventoryRequester requester;

    InventoryTracker(InventoryRequester requester) {
        this.requester = requester;
    }

    void requestItems(List<String> items) {
        items.forEach(requester::requestItem);
    }
}

// The caller chooses the implementation:
// new InventoryTracker(new WebSocketInventoryRequester())
```

🏢 (p.31) "Because the dependency is passed in, the tracker can use an HTTP requester, a WebSocket requester or, in a test, a fake, without any change to its code."

## Rules summary

| ID | Rule | Page |
|----|------|------|
| R12.0 | Follow the SOLID principles; they make software easier to maintain and extend and help avoid code smells. | p.28 |
| R12.1 | SRP: a class has one, and only one, reason to change. | p.28 |
| R12.2 | OCP: open for extension, closed for modification. | p.29 |
| R12.3 | LSP: every subclass is usable wherever its parent is expected, without the caller noticing a difference. | pp.29-30 |
| R12.4 | ISP: no client is forced to implement an interface, or depend on methods, it does not use. | pp.30-31 |
| R12.5 | DIP: depend on abstractions, not concrete classes. Pass dependencies in. | p.31 |

## Where this is explained in the repository

| Rule | File |
|------|------|
| All five | [02 SOLID principles](../../02-solid-principles/README.md) |
| R12.1 | [02 SRP](../../02-solid-principles/srp/README.md), [09 Case: God class](../../09-practical-code-reviews/04-god-class-srp/README.md) |
| R12.2 | [02 OCP](../../02-solid-principles/ocp/README.md), [09 Case: if-else chain](../../09-practical-code-reviews/05-if-else-chain-ocp/README.md) |
| R12.3 | [02 LSP](../../02-solid-principles/lsp/README.md) |
| R12.4 | [02 ISP](../../02-solid-principles/isp/README.md) |
| R12.5 | [02 DIP](../../02-solid-principles/dip/README.md), [09 Case: new-ing dependencies](../../09-practical-code-reviews/06-new-ing-dependencies-dip/README.md), [05 Dependency injection](../../05-software-architecture/dependency-injection/README.md) |

---

Back: [§11](../s11-source-code-structure/README.md) · Next: [§13 Team responsibility](../s13-team-responsibility/README.md)
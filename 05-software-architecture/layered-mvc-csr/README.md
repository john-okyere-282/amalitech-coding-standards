# Layered Architecture, MVC and Controller-Service-Repository

> Back to [Architecture](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Status

⚠️ The PDF does not mention layered architecture, MVC or CSR. 🏢 The only related official rule is: "Organise packages by feature or by layer as the project team agrees, and keep to the choice" (§11.1, p.26). Everything below is ✅ **Industry best practice**.

## Layered architecture (✅)

Split the application into horizontal layers. Each layer talks only to the one below.

```text
 HTTP request
      |
 +------------+
 | Controller |  parse input, call a service, shape the response
 +------------+
      |
 +------------+
 |  Service   |  business rules and workflows
 +------------+
      |
 +------------+
 | Repository |  load and save data
 +------------+
      |
   Database
```

| Layer | Does | Must not |
|-------|------|----------|
| Controller | Translate HTTP to method calls; validate request shape; map errors to status codes | Contain business rules or SQL |
| Service | Business rules, transactions, orchestration | Know about HTTP or SQL details |
| Repository | Persistence queries | Contain business decisions |

This is the CSR (Controller-Service-Repository) pattern common in Spring applications.

## MVC (✅)

- **Model:** the data and rules.
- **View:** how it is shown (HTML template, JSON).
- **Controller:** receives input, updates the model, picks the view.

In server-side Java (Spring MVC), the "controller" part is the same class as in CSR. In REST APIs the "view" is the JSON serialisation.

## Example

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

record Account(String id, long balanceInCents) {}

interface AccountRepository {
    Optional<Account> findById(String id);
    void save(Account account);
}

class InMemoryAccountRepository implements AccountRepository {
    private final Map<String, Account> store = new HashMap<>();

    public Optional<Account> findById(String id) {
        return Optional.ofNullable(store.get(id));
    }

    public void save(Account account) {
        store.put(account.id(), account);
    }
}

class AccountNotFoundException extends RuntimeException {
    AccountNotFoundException(String id) {
        super("No account " + id);
    }
}

class InsufficientFundsException extends RuntimeException {
    InsufficientFundsException(String id) {
        super("Insufficient funds in " + id);
    }
}

class AccountService {
    private final AccountRepository repository;

    AccountService(AccountRepository repository) {
        this.repository = repository;
    }

    void withdraw(String id, long amountInCents) {
        Account account = repository.findById(id)
                .orElseThrow(() -> new AccountNotFoundException(id));
        if (amountInCents > account.balanceInCents()) {
            throw new InsufficientFundsException(id);
        }
        repository.save(new Account(id, account.balanceInCents() - amountInCents));
    }
}

class AccountController {
    private final AccountService service;

    AccountController(AccountService service) {
        this.service = service;
    }

    int withdraw(String id, long amountInCents) {
        try {
            service.withdraw(id, amountInCents);
            return 200;
        } catch (AccountNotFoundException e) {
            return 404;
        } catch (InsufficientFundsException e) {
            return 409;
        }
    }
}
```

What this shows:

- 🏢 The service depends on the `AccountRepository` interface, not a concrete class (DIP, §12.5, p.31).
- 🏢 Each class has one job (SRP, §12.1, p.28).
- ✅ The controller turns exceptions into status codes, which is a layer-specific job. 🏢 The PDF says to catch an exception only where you can do something useful with it (§6.1, p.14), and the controller is such a place.
- ✅ The record `Account` is immutable (🏢 records for plain data, §8, p.21).

## Package layout: layer vs feature

🏢 Both are allowed (§11.1, p.26). Choose one and keep to it.

```text
By layer                          By feature
com.amalitech.shop                com.amalitech.shop
  controller/                       account/
  service/                            AccountController
  repository/                         AccountService
                                      AccountRepository
                                    order/
                                      ...
```

✅ Industry note: by-feature layouts scale better as the codebase grows because related code is together and packages can hide internals. By-layer layouts are quicker to learn.

## Common problems (✅)

| Problem | Fix |
|---------|-----|
| "Fat controller" with business rules | Move rules to the service (🏢 SRP) |
| Service that returns database entities to the web layer | Map to a response type (DTO) |
| Repository with business decisions | Keep it to queries and persistence |
| Layers calling upwards (service calls controller) | Never. Dependencies point down only |
| Anemic everything: all logic in services, domain classes are bags of getters | Move behaviour into domain classes (🏢 §8, p.21: avoid hybrids; hide internal structure) |

## Exercises

1. Draw the layers of an application you work on. Mark any arrow that points upwards.
2. Find a business rule in a controller and move it to a service.
3. Extend the example with a `deposit` method and tests for all branches. (🏢 100% statement and branch coverage, §9, p.22.)
4. Decide by-layer or by-feature for a new project. Write the decision in the technical specification (🏢 §1, p.4).

---

Next: [Clean and hexagonal architecture](../clean-hexagonal/README.md)

# I — Interface Segregation Principle (ISP)

> Back to [SOLID](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official statement

🏢 **Official Amalitech (§12.4, p.30):** A client should never be forced to implement an interface it does not use, or to depend on methods it does not need.

## In simple English

A restaurant menu with 200 items is hard to use. A waiter who is told to serve "only the breakfast menu" has less to remember. Interfaces are menus. Give each client a small interface with only what it needs, not one giant interface with everything.

## Why it matters

- ✅ **Industry best practice:** Implementers do not write empty or exception-throwing methods.
- ✅ **Industry best practice:** Changing one method in a fat interface forces every implementer and caller to recompile and be retested. Small interfaces limit that blast radius.
- ✅ **Industry best practice:** Small interfaces are easy to fake in tests.

## BAD

The official bad example (§12.4, p.30), made self-contained:

```java
class Document {}

interface Device {
    void print(Document document);
    void scan(Document document);
    void fax(Document document);
}

class BasicPrinter implements Device {
    public void print(Document document) {
        System.out.println("prints");
    }

    public void scan(Document document) {
        throw new UnsupportedOperationException();
    }

    public void fax(Document document) {
        throw new UnsupportedOperationException();
    }
}
```

### What is wrong?

`BasicPrinter` can only print, yet it must declare `scan` and `fax`. A caller holding a `Device` believes it can scan, calls `scan`, and gets an exception at run time. The compiler cannot warn about it. This also breaks [LSP](../lsp/README.md), because `BasicPrinter` is not a full substitute for `Device`.

## GOOD

The official good example (§12.4, p.31): split into `Printer` and `Scanner`; a machine that does both implements both.

```java
class Document {}

interface Printer {
    void print(Document document);
}

interface Scanner {
    void scan(Document document);
}

class BasicPrinter implements Printer {
    public void print(Document document) {
        System.out.println("prints");
    }
}

class OfficeMachine implements Printer, Scanner {
    public void print(Document document) {
        System.out.println("prints");
    }

    public void scan(Document document) {
        System.out.println("scans");
    }
}
```

### What improved?

- 🏢 `BasicPrinter` implements only what it can do. No exception stubs (§12.4, p.31).
- 🏢 `OfficeMachine` combines two small interfaces.
- ✅ A method that needs only printing can take a `Printer` and accept either class.

## Practical example: repository interfaces

✅ **Industry best practice** (not from the PDF). A reporting screen only reads users. Do not hand it an interface that also deletes them.

```java
import java.util.List;
import java.util.Optional;

record UserRecord(String id, String name) {}

interface UserReader {
    Optional<UserRecord> findById(String id);
    List<UserRecord> findAll();
}

interface UserWriter {
    void save(UserRecord user);
    void delete(String id);
}

class UserRepository implements UserReader, UserWriter {
    private final java.util.Map<String, UserRecord> store = new java.util.HashMap<>();

    public Optional<UserRecord> findById(String id) {
        return Optional.ofNullable(store.get(id));
    }

    public List<UserRecord> findAll() {
        return List.copyOf(store.values());
    }

    public void save(UserRecord user) {
        store.put(user.id(), user);
    }

    public void delete(String id) {
        store.remove(id);
    }
}

class UserReport {
    private final UserReader reader; // cannot delete users, by type

    UserReport(UserReader reader) {
        this.reader = reader;
    }

    int userCount() {
        return reader.findAll().size();
    }
}
```

`UserReport` depends only on `UserReader`. It cannot call `delete`, and a test only needs to fake two methods.

## Do not over-split

- 🏢 **Official Amalitech (§2.2, p.5):** KISS and YAGNI apply. An interface with one implementation and one client does not need to be split into five.
- ✅ **Industry best practice:** Split along the lines of *clients* (who calls it), not along the lines of methods (how many there are).

## Exercises

1. Find an interface with an implementation that throws `UnsupportedOperationException`. Split it.
2. Add a `Fax` interface to the GOOD example and a `FaxMachine` that implements `Fax` and `Printer`.
3. Take `UserReport` and write a test with a lambda or small fake of `UserReader`. Why is this easier than faking the old combined interface?
4. Which official principle (§12.x) does a fat interface also threaten besides ISP?

---

Next: [DIP](../dip/README.md)

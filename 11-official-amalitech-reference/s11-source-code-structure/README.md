# §11 Source Code Structure (pp.26-27)

> Back to [Official reference](../README.md) · Previous: [§10](../s10-commenting/README.md) · Next: [§12 SOLID](../s12-solid/README.md)

**PDF pages:** 26-27

🏢 (p.26) "Our source files must be structured according to these guidelines:"

## General structure rules (p.26)

| ID | Rule |
|----|------|
| R11.1 | Separate concepts vertically. |
| R11.2 | Related code should appear vertically dense. |
| R11.3 | Declare variables close to their use. |
| R11.4 | Keep dependent methods close. |
| R11.5 | Keep similar methods close. |
| R11.6 | Order methods downwards: callers above callees. |
| R11.7 | Keep lines short. |
| R11.8 | Do not use horizontal alignment. |
| R11.9 | Use white space to associate related things and separate weakly related ones. |
| R11.10 | Do not break indentation. |

## 11.1 Java source files (p.26)

🏢 **Changed in this edition (p.26):** "The 2022 standard did not cover Java-specific source file rules. AmaliTech adopts the Google Java Style Guide for them; the main points are:" This change needs sign-off (p.3).

| ID | Rule (official wording) |
|----|-------------------------|
| R11.1.1 | **One top-level class per file,** named after the class. |
| R11.1.2 | **File order:** licence (if any), package statement, imports, then the class. |
| R11.1.3 | **Package names as in §3.5:** lower case, reversed domain, no underscores. Organise packages by feature or by layer as the project team agrees, and keep to the choice. |
| R11.1.4 | **No wildcard imports.** Static imports and other imports in two separate blocks, each in ASCII order. |
| R11.1.5 | **Braces are always used** with `if`, `else`, `for`, `do` and `while`, even when the body is a single statement. Opening braces go at the end of the line. |
| R11.1.6 | **A column limit of 100 characters.** |
| R11.1.7 | **One variable per declaration.** |

BAD (p.26): wildcard import, two variables in one declaration, no braces, an unused variable.

```java
// not compiled: PDF example (p.26), Seat omitted
import java.util.*;

class SeatFinder {
    int free(List<Seat> seats) {
        int count = 0, row = 0;
        for (Seat seat : seats) if (!seat.isTaken()) count++;
        return count;
    }
}
```

GOOD (p.27):

```java
// not compiled: PDF example (p.27), Seat omitted
import java.util.List;

class SeatFinder {
    int countFree(List<Seat> seats) {
        int freeSeats = 0;
        for (Seat seat : seats) {
            if (!seat.isTaken()) {
                freeSeats++;
            }
        }
        return freeSeats;
    }
}
```

The PDF does not repeat the Google Java Style Guide. It is public: <https://google.github.io/styleguide/javaguide.html>. See [04 Java standards: the Google Java Style Guide link](../../04-java-coding-standards/README.md#the-google-java-style-guide-link).

## Where this is explained in the repository

| Rule | File |
|------|------|
| R11.1-R11.10 | [01 Clean code: formatting](../../01-clean-code/formatting/README.md), [§7](../s07-formatting/README.md) |
| R11.1.1-R11.1.4 (files, packages, imports) | [04 Imports and packages](../../04-java-coding-standards/imports-packages/README.md) |
| R11.1.5-R11.1.7 (braces, column limit, declarations) | [04 Formatting, braces, indentation](../../04-java-coding-standards/formatting-braces-indentation/README.md) |
| Checklists | [Before committing](../../10-engineering-checklists/before-committing/README.md), [Code review](../../10-engineering-checklists/code-review/README.md) |

---

Back: [§10](../s10-commenting/README.md) · Next: [§12 SOLID](../s12-solid/README.md)
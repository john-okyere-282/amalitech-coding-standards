# Formatting and Source Code Structure

> Back to [Clean Code](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

🏢 **Official Amalitech (§7, p.17):** Formatting matters. Communication is the first job of a professional developer, and formatting is communication. AmaliTech developers are required to follow these principles.

For the Java-specific file rules (braces, imports, line length) see also [04 Java coding standards: formatting](../../04-java-coding-standards/formatting-braces-indentation/README.md).

## 1. Vertical formatting: read like a newspaper

- 🏢 **Official Amalitech (§7.1, p.17):** A source file should read like a newspaper article. Its name should be simple but tell you whether you are in the right place. The top gives the high-level concepts; detail increases as you read down, to the lowest-level methods at the bottom.

## 2. Vertical openness between concepts

- 🏢 **Official Amalitech (§7.2, p.17):** Each group of lines is a complete thought. Separate those thoughts with blank lines.

```java
import java.math.BigDecimal;
import java.time.DayOfWeek;

class TicketPricer {

    private static final BigDecimal WEEKEND_SURCHARGE = new BigDecimal("10.00");

    private final BigDecimal basePrice;

    TicketPricer(BigDecimal basePrice) {
        this.basePrice = basePrice;
    }

    BigDecimal priceFor(DayOfWeek day) {
        return isWeekend(day) ? basePrice.add(WEEKEND_SURCHARGE) : basePrice;
    }

    private boolean isWeekend(DayOfWeek day) {
        return day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY;
    }
}
```

## 3. Vertical density and distance

- 🏢 **Official Amalitech (§7.3, pp.17–18):** Closely related lines should be vertically dense. Do not break the association with comments that add nothing.
- 🏢 **Official Amalitech (§7.4, p.18):** Keep closely related concepts vertically close. Do not split them across files without a very good reason. Declare loop control variables in the loop statement, and local variables as close as possible to their first use.
- 🏢 **Official Amalitech (§7.5, p.18):** Following Robert C. Martin, declare instance variables at the top of the class so everyone knows where to find them.
- 🏢 **Official Amalitech (§7.6, p.18):** If one method calls another, keep them close, caller above callee where possible.

```java
class PageResponder {
    private final java.util.Map<String, String> pages;

    PageResponder(java.util.Map<String, String> pages) {
        this.pages = pages;
    }

    String respond(String requested) {
        String pageName = pageNameOrDefault(requested, "FrontPage");
        String page = pages.get(pageName);
        return page == null ? notFound(pageName) : render(page);
    }

    private String pageNameOrDefault(String name, String defaultName) {
        return name == null || name.isBlank() ? defaultName : name;
    }

    private String notFound(String pageName) {
        return "404: No page called " + pageName;
    }

    private String render(String page) {
        return "<html>" + page + "</html>";
    }
}
```

`respond` is on top; each helper appears in the order it is first used. This shape follows the official `PageResponder` example (§7.6, p.19), simplified to compile standalone.

## 4. Horizontal openness and density

- 🏢 **Official Amalitech (§7.7, p.19):** Use horizontal white space to associate strongly related things and separate weaker ones. Assignment operators have spaces around them. No space between a method name and its opening parenthesis. Arguments are separated by a comma and a space.
- 🏢 **Official Amalitech (§11, p.26):** Do not use horizontal alignment.

## 5. Indentation

- 🏢 **Official Amalitech (§7.8, pp.19–20):** Indent each level of the hierarchy: top-level declarations are not indented; class members one level in; method bodies one level in; each nested block one level in.
- 🏢 **Official Amalitech (§7.8, p.20):** The team agrees the indentation width before the project starts and enforces it with the IDE formatter. Where no agreement exists, follow the Google Java Style Guide (two spaces per level; the handbook's own examples use four for print readability).
- 🏢 **Official Amalitech (§11, p.26):** Do not break indentation.

```java
import java.io.IOException;
import java.io.UncheckedIOException;

// BAD (shape of the official example, §7.8 p.20): one long line of code
class ServerBad { private final int timeout = 10_000; void serve() { try { run(); } catch (IOException e) { throw new UncheckedIOException(e); } } void run() throws IOException { } }

// GOOD
class ServerGood {
    private final int timeout = 10_000;

    void serve() {
        try {
            run();
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    void run() throws IOException {
    }
}
```

## 6. Source code structure checklist (official)

🏢 **Official Amalitech (§11, p.26)** lists these guidelines. Our source files must:

- Separate concepts vertically.
- Keep related code vertically dense.
- Declare variables close to their use.
- Keep dependent methods close.
- Keep similar methods close.
- Order methods downwards: callers above callees.
- Keep lines short.
- Not use horizontal alignment.
- Use white space to associate related things and separate weakly related ones.
- Not break indentation.

### 11.1 Java source files (official, "Changed in this edition")

🏢 **Official Amalitech (§11.1, p.26):** AmaliTech adopts the Google Java Style Guide for Java-specific rules. The PDF flags this edition's change as needing sign-off by the standard's owner. Main points:

| Rule | Source |
|------|--------|
| One top-level class per file, named after the class | 🏢 §11.1, p.26 |
| File order: licence (if any), package, imports, class | 🏢 §11.1, p.26 |
| Package names lower case, reversed domain, no underscores; organise by feature or by layer as the team agrees | 🏢 §11.1, p.26 |
| No wildcard imports; static and other imports in two separate blocks, each in ASCII order | 🏢 §11.1, p.26 |
| Braces always used with `if`, `else`, `for`, `do`, `while`; opening brace at end of line | 🏢 §11.1, p.26 |
| Column limit 100 characters | 🏢 §11.1, p.26 |
| One variable per declaration | 🏢 §11.1, p.26 |

```java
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

interface Seat {
    boolean isTaken();
}
```

The official bad example (§11.1, p.26) uses `import java.util.*`, `int count = 0, row = 0;` and an `if` without braces on one line. Each breaks a rule in the table above.

## Extra advice (not in the PDF)

- ✅ **Industry best practice:** Let a formatter such as the IDE formatter or `google-java-format` apply the rules so reviews never debate whitespace.
- ✅ **Industry best practice:** Add a `.editorconfig` file to the repository so every editor uses the same width and line endings.
- ✅ **Industry best practice:** Run Checkstyle or Spotless in CI to fail the build on violations. The PDF does not mandate a tool.

## Exercises

1. Reformat a messy class using your IDE formatter, then check each result against the §11 list.
2. Rewrite `import java.util.*;` into explicit imports. Which classes did you actually use?
3. Reorder a class so callers sit above callees and fields are at the top.
4. Find lines over 100 characters in a project. Break them sensibly.

---

Next: [Readability and duplication](../readability-duplication/README.md)

# Formatting, Braces and Indentation

> Back to [Java standards](../README.md) · See also [Clean code: formatting](../../01-clean-code/formatting/README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official rules

| Rule | Label |
|------|-------|
| Braces always used with `if`, `else`, `for`, `do`, `while`, even for a single statement | 🏢 §11.1, p.26 |
| Opening brace at the end of the line | 🏢 §11.1, p.26 |
| Column limit of 100 characters | 🏢 §11.1, p.26 |
| One variable per declaration | 🏢 §11.1, p.26 |
| Top-level declarations are not indented; members one level in; method bodies one level in; each block one level in | 🏢 §7.8, pp.19–20 |
| Team agrees indentation width before project start and enforces it with the IDE formatter | 🏢 §7.8, p.20 |
| With no agreement: Google Java Style Guide, two spaces per level (handbook examples use four for print) | 🏢 §7.8, p.20 |
| Spaces around assignment operators; no space between method name and `(`; comma then space between arguments | 🏢 §7.7, p.19 |
| Do not use horizontal alignment | 🏢 §11, p.26 |
| Do not break indentation | 🏢 §11, p.26 |

## BAD

```java
class SeatFinderBad {
    int free(java.util.List<Seat> seats) {
        int count = 0, row = 0;
        for (Seat seat : seats) if (!seat.isTaken()) count++;
        return count;
    }
}

interface Seat {
    boolean isTaken();
}
```

### What is wrong?

- `int count = 0, row = 0;` declares two variables in one statement (🏢 §11.1). `row` is also never used.
- The `for` and `if` have no braces (🏢 §11.1). Adding a second statement later is a classic source of bugs.
- The loop is on one line, which hides the structure (🏢 §7.8).

## GOOD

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

Official source: §11.1, p.27. The name `countFree` is also a better verb phrase than `free` (§3.5 table).

## Horizontal alignment

🏢 **Official Amalitech (§11, p.26):** Do not use horizontal alignment.

```java
class Alignment {
    // BAD: aligned columns need re-aligning whenever a name changes
    private int    lineCount;
    private long   totalChars;
    private String label;

    // GOOD
    private int itemCount;
    private long totalBytes;
    private String title;
}
```

## Line length

- 🏢 **Official Amalitech (§11.1, p.26):** 100 characters.
- ✅ **Industry best practice:** Break long expressions at operators, one argument per line if needed, and prefer extracting a well-named local variable to a very long expression.

```java
class LongLine {
    boolean qualifies(int age, int years, boolean member, boolean verified) {
        boolean seniorMember = age >= 60 && member;
        boolean loyalCustomer = years >= 10 && verified;
        return seniorMember
                || loyalCustomer;
    }
}
```

## Tooling (✅ industry; not mandated in the PDF)

- Use the IDE formatter configured with the team's settings. 🏢 The PDF requires the team to enforce indentation "with the IDE formatter" (§7.8, p.20).
- `google-java-format` or Spotless can apply Google style automatically.
- Checkstyle can fail the build on violations of the rules above (braces, column limit, wildcard imports).
- An `.editorconfig` keeps all editors in sync.

## Exercises

1. Rewrite `int a = 1, b = 2;` into two declarations, with meaningful names.
2. Add braces to every `if` and `for` in a file that lacks them.
3. Run a formatter on a class and note every change. Which rule above caused each change?
4. Decide indentation width for your team (2 or 4) and write it in your project documentation, as §1 (p.4) requires.

---

Next: [Imports and packages](../imports-packages/README.md)

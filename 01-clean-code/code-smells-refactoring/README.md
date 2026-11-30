# Code Smells and Refactoring

> Back to [Clean Code](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## What the PDF says

The PDF has no chapter named "code smells" or "refactoring". It does say:

- 🏢 **Official Amalitech (§1, p.4):** The handbook aims at code that is clean, readable, reusable, **easy to refactor** and efficient.
- 🏢 **Official Amalitech (§4.1, p.8):** If a method is long, refactor it into smaller methods.
- 🏢 **Official Amalitech (§12, p.28):** The SOLID principles help to **avoid code smells**.
- 🏢 **Official Amalitech (§9, p.22):** Without enough tests every deployment is a guess. (This is why tests come before refactoring.)

Everything else on this page is ✅ **Industry best practice**. The term "code smell" and the catalogue below come from Martin Fowler's *Refactoring* and similar sources, not from the PDF.

## Smells mapped to official rules

| Smell (✅ industry term) | What it looks like | Official rule that addresses it |
|--------------------------|--------------------|---------------------------------|
| Long method | Over 20 lines, several jobs | 🏢 §4.1 p.8, §4.2 p.9 |
| Long parameter list | Three or more arguments | 🏢 §4.3 p.10 |
| Flag argument | `boolean` selects behaviour | 🏢 §4.5 p.11 |
| Hidden side effect | "check" method that changes state | 🏢 §4.4 p.10 |
| Magic number | `1_800_000` in a condition | 🏢 §3.4 pp.6–7 |
| Misleading / noisy name | `userList2`, `UserInfo`, `m_name` | 🏢 §3.2, §3.5 p.7 |
| Comments as deodorant | A comment explains a bad name | 🏢 §3.1 p.6, §10.1 p.24 |
| Dead code, journal comments | Commented-out code | 🏢 §10.2 p.24 |
| Swallowed exception | Empty `catch` | 🏢 §6.1 p.14 |
| Public fields / hybrid class | Data and behaviour mixed | 🏢 §8 p.21 |
| God class | One class, many reasons to change | 🏢 §12.1 p.28 (SRP) |
| Switch/if chain that grows | Every new case edits the method | 🏢 §12.2 p.29 (OCP) |
| Broken subclass | Subclass cannot replace parent | 🏢 §12.3 pp.29–30 (LSP) |
| Fat interface | `UnsupportedOperationException` stubs | 🏢 §12.4 pp.30–31 (ISP) |
| Hard-wired `new` of a collaborator | Cannot be replaced in tests | 🏢 §12.5 p.31 (DIP) |
| Duplicate code | Same rule in two places | 🏢 §2.2 p.5 (DRY) |
| Shotgun surgery | One change touches many classes | ✅ Industry only (see [cohesion and coupling](../../03-core-engineering-principles/cohesion-coupling/README.md)) |
| Feature envy | Method uses another class's data more than its own | ✅ Industry only |
| Primitive obsession | `String` for money, email, id | ✅ Industry only |
| Speculative generality | Code for cases that never happen | ✅ Industry; related to 🏢 YAGNI §2.2 p.5 |

## Safe refactoring workflow (✅ industry practice)

1. **Get tests green first.** 🏢 The PDF requires 100% statement and branch coverage with meaningful assertions (§9, p.22), so a conforming codebase already has a safety net. If a class has no tests, write characterisation tests before changing it.
2. **Make one small change.** Rename, extract method, move method. Do not mix with feature work.
3. **Run the tests.** If they fail, undo the step and try a smaller one.
4. **Commit.** Small commits make history readable (the PDF points to `git log` for history, §10.2, p.24).
5. **Repeat.**

## Worked example: long method, flag, magic number

Before:

```java
class ReportServiceBefore {
    String build(java.util.List<Integer> amounts, boolean html) {
        int t = 0;
        for (int a : amounts) {
            if (a > 0) {
                t += a;
            }
        }
        if (t > 100000) {
            System.out.println("big");
        }
        if (html) {
            return "<b>" + t + "</b>";
        } else {
            return "Total: " + t;
        }
    }
}
```

Problems: single-letter names (§3.1), magic number (§3.4), a flag argument (§4.5), a method doing three things (§4.2), and a console side effect (§4.4).

After:

```java
import java.util.List;

class ReportService {
    private static final int LARGE_TOTAL_THRESHOLD = 100_000;

    String buildPlainReport(List<Integer> amounts) {
        return "Total: " + totalOfPositive(amounts);
    }

    String buildHtmlReport(List<Integer> amounts) {
        return "<b>" + totalOfPositive(amounts) + "</b>";
    }

    boolean isLargeTotal(int total) {
        return total > LARGE_TOTAL_THRESHOLD;
    }

    private int totalOfPositive(List<Integer> amounts) {
        return amounts.stream()
                .filter(amount -> amount > 0)
                .mapToInt(Integer::intValue)
                .sum();
    }
}
```

What changed: `html` flag became two methods (§4.5). The `println` was removed from the calculation, and the caller decides what to do with `isLargeTotal` (§4.4). The loop moved into one small helper (§4.2). The constant is named (§3.4).

## Common refactorings

| Refactoring | When | Related rule |
|-------------|------|--------------|
| Rename | Name needs a comment or misleads | 🏢 §3 |
| Extract method | Method over 20 lines or doing two things | 🏢 §4.1–4.2 |
| Introduce parameter object (record) | Three or more parameters | 🏢 §4.3 |
| Split method on flag | Boolean parameter selects behaviour | 🏢 §4.5 |
| Replace magic number with constant | Unexplained literal | 🏢 §3.4 |
| Replace conditional with polymorphism / strategy | Growing `if`/`switch` | 🏢 §12.2 |
| Extract interface, inject it | Hard-wired collaborator | 🏢 §12.5 |
| Encapsulate field | Public fields | 🏢 §8 |
| Delete dead code | Commented-out or unused code | 🏢 §10.2 |

The *names* of these refactorings are ✅ industry vocabulary. The fact that each rule in the right column is official does not make the refactoring name official.

## Team process

- 🏢 **Official Amalitech (§13, p.32):** Each iteration, the team holds peer code reviews against this standard. Team leads act as the quality reviewer before a final pull request is merged. Refactoring requests belong in those reviews.

## Exercises

1. Take the "before" class above. Do each refactoring one at a time and list which official section each step satisfies.
2. Find a class in your project with `UnsupportedOperationException` in it. Which SOLID principle does it break and which section is that (§12.x)?
3. Pick one smell marked "Industry only". Write a short example and its fix.
4. Write the characterisation test you would add before refactoring `ReportServiceBefore`.

---

Back to [Clean Code](../README.md)

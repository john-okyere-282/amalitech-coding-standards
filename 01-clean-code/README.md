# 01 — Clean Code

> Part of the AmaliTech coding standards study guide. Companion notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook).

## How to read the labels

Every rule in this guide carries one of two labels. Do not mix them up.

| Label | Meaning |
|-------|---------|
| 🏢 **Official Amalitech** | Stated in *AmaliTech Coding Standards, Java Edition* (PDF, 33 pages). The section number and PDF page are cited, for example `§4.1, p.8`. |
| ✅ **Industry best practice** | Widely accepted in the Java community, but **not** written in the AmaliTech PDF. It is advice, not AmaliTech policy. |

## What is clean code?

- 🏢 **Official Amalitech (§2.1, p.5):** Code is clean if it can be understood easily by everyone on the team. Clean code can be read and enhanced by a developer other than its original author. It relies on language-agnostic principles agreed by the developer community, not on language-specific rules.
- 🏢 **Official Amalitech (§1, p.4):** Writing clean, understandable and maintainable code is a skill every AmaliTech software engineer must master. The handbook aims at code that is clean, readable, reusable, easy to refactor and efficient, with few or no errors.
- 🏢 **Official Amalitech (§1, p.4):** Each project team agrees its own naming and structure rules inside this standard. They must be consistent, documented in the project's technical specification, and available to every team member.

## The six general principles

🏢 **Official Amalitech (§2.2, p.5)** lists these principles. They guide every chapter below.

| Principle | Official wording (paraphrased) | Deep dive |
|-----------|-------------------------------|-----------|
| KISS | Keep it simple. Ask "can this be written in a simpler way?" | [kiss](../03-core-engineering-principles/kiss/README.md) |
| DRY | Every piece of knowledge has a single, unambiguous, authoritative representation. | [dry](../03-core-engineering-principles/dry/README.md) |
| YAGNI | Do not add functionality until it is needed. | [yagni](../03-core-engineering-principles/yagni/README.md) |
| Composition over inheritance | Design types around what they do, not what they are. Prefer holding a collaborator to extending a class. | [composition](../03-core-engineering-principles/composition-over-inheritance/README.md) |
| Favour readability | Prefer readability over conciseness when working with others. | [readability](./readability-duplication/README.md) |
| Practise consistency | Do it one way throughout the project. If you depart from it, explain why in a comment. | [formatting](./formatting/README.md) |

## Chapters in this section

| Chapter | Official source | What you learn |
|---------|-----------------|----------------|
| [Naming](./naming/README.md) | §3, pp.6–7 | Descriptive, pronounceable, searchable names; the identifier table |
| [Functions](./functions/README.md) | §4, pp.8–11 | Small functions, one thing, few arguments, no side effects, no flag arguments |
| [Comments](./comments/README.md) | §10, pp.24–25 | When to comment, journal comments, positional markers |
| [Formatting](./formatting/README.md) | §7, pp.17–20 and §11, pp.26–27 | Vertical and horizontal formatting, indentation, source file layout |
| [Readability and duplication](./readability-duplication/README.md) | §2.2, p.5 | Readability over conciseness, DRY at the code level |
| [Code smells and refactoring](./code-smells-refactoring/README.md) | §4, §8, §12 | How to recognise and fix smells safely |

## A quick example of the difference

The snippet below does the same job twice. The first version is correct but hard to read. The second is the same logic after applying the rules in this section.

```java
import java.time.Duration;

class SessionTimerBefore {
    boolean f(long x) {
        return x > 1_800_000; // what is this?
    }
}

class SessionTimerAfter {
    private static final Duration SESSION_TIMEOUT = Duration.ofMinutes(30);

    boolean hasExpired(Duration idleTime) {
        return idleTime.compareTo(SESSION_TIMEOUT) > 0;
    }
}
```

- 🏢 **Official Amalitech (§3.4, p.6–7):** the second form is the official "good" example for named constants.
- ✅ **Industry best practice:** using `Duration` instead of a raw `long` also removes the unit ambiguity (milliseconds, seconds?). The PDF's own example uses `Duration`; the unit argument is our explanation.

## Exercises

1. Pick one class in a project you work on. List three names that need a comment to be understood. Rename them so the comment can be deleted.
2. Find the longest method in that project. How many lines is it? The official guideline (§4.1, p.8) says rarely longer than 20.
3. Take any rule from this section and say whether it is 🏢 official or ✅ industry practice, and cite the section.

---

*Next: [02 — SOLID principles](../02-solid-principles/README.md)*

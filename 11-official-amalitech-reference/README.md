# 11 — Official Amalitech Reference

> Back to [10 Engineering checklists](../10-engineering-checklists/README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

This section reproduces the content of the official PDF, chapter by chapter, with page numbers. Everything here is 🏢 **Official Amalitech** unless a line says otherwise. Nothing in this section is invented: where a rule is explained further, the explanation lives in the other sections and is linked.

## Document metadata

| Field | Value |
|-------|-------|
| **Title** | AmaliTech Coding Standards |
| **Subtitle** | Java Edition |
| **Edition** | 2026 (p.1) |
| **Based on** | The AmaliTech Coding Standards (2022) (p.1, p.3) |
| **Status** | **Draft for sign-off.** "Prepared October 2026" (p.1) |
| **Length** | 33 pages |
| **File** | [AmaliTech Coding Standards Java Edition.pdf](../AmaliTech%20Coding%20Standards%20Java%20Edition.pdf) (repository root) |
| **Examples** | All Java (Java 21) (p.3, p.4) |
| **Sign-off** | Points marked "Changed in this edition" "go beyond translating the examples and need sign-off by the standard's owner" (p.3) |

### About this edition (p.3)

The PDF states that this edition "restates the AmaliTech Coding Standards (2022) for Java. The rules, the section numbering and the order are unchanged, so a reference such as '§4.5' means the same rule in both editions." What changed:

- **Every example is now Java (Java 21).** The 2022 edition used JavaScript for most examples.
- **Inconsistencies in the 2022 examples are fixed:** Java keywords and types are capitalised correctly, and field names no longer carry the `m_` prefix that §3.5 rules out.
- **§5 Concurrency is rewritten for Java.** The 2022 section described JavaScript promises and `async/await`.
- **§6 Error handling:** the "good" examples now handle, rethrow or propagate a failure. Logging an error and carrying on is shown as a bad example.
- **§9 Test-driven development** keeps the 100% coverage target and adds that coverage must come with assertions that would fail if the code were wrong.
- **§11 Source code structure** adds Java-specific rules (packages, imports, braces, line length) by adopting the Google Java Style Guide.
- To keep the examples short, they omit imports, and some omit fields and collaborators that are not relevant to the rule shown.

## Chapters

| § | Chapter | Pages | Repository file |
|---|---------|-------|-----------------|
| 1 | Introduction | 4 | [s01-introduction.md](./s01-introduction/README.md) |
| 2 | General Overview | 5 | [s02-general-overview.md](./s02-general-overview/README.md) |
| 3 | Naming Conventions | 6-7 | [s03-naming-conventions.md](./s03-naming-conventions/README.md) |
| 4 | Functions | 8-11 | [s04-functions.md](./s04-functions/README.md) |
| 5 | Concurrency | 12-13 | [s05-concurrency.md](./s05-concurrency/README.md) |
| 6 | Error Handling | 14-16 | [s06-error-handling.md](./s06-error-handling/README.md) |
| 7 | Formatting | 17-20 | [s07-formatting.md](./s07-formatting/README.md) |
| 8 | Objects and Data Structures | 21 | [s08-objects-and-data-structures.md](./s08-objects-and-data-structures/README.md) |
| 9 | Test-Driven Development | 22-23 | [s09-test-driven-development.md](./s09-test-driven-development/README.md) |
| 10 | Commenting | 24-25 | [s10-commenting.md](./s10-commenting/README.md) |
| 11 | Source Code Structure | 26-27 | [s11-source-code-structure.md](./s11-source-code-structure/README.md) |
| 12 | The SOLID Principles | 28-31 | [s12-solid.md](./s12-solid/README.md) |
| 13 | Team Responsibility | 32 | [s13-team-responsibility.md](./s13-team-responsibility/README.md) |
| 14 | Conclusion | 33 | [s14-conclusion.md](./s14-conclusion/README.md) |
| | **Rule index** (every rule, page, and explanation) | | [rule-index.md](./rule-index/README.md) |

## Sections marked "Changed in this edition"

These need sign-off by the standard's owner (p.3):

| Section | Change | Page |
|---------|--------|------|
| §5 | Concurrency rewritten for Java | p.12 |
| §6.1 | Logging and carrying on is a bad example | p.14 |
| §9 | Coverage must come with meaningful assertions | p.22 |
| §11.1 | Java source file rules via the Google Java Style Guide | p.26 |

## How to read the code examples

The PDF's examples are reproduced as printed. Because the PDF omits imports and some collaborators (p.3), the verbatim snippets here carry the comment `// not compiled: ...` and are not expected to compile on their own. The same examples are completed with stubs and compiled with `javac --release 21` in the explanation chapters ([04 Java coding standards](../04-java-coding-standards/README.md), [02 SOLID](../02-solid-principles/README.md), [09 Practical code reviews](../09-practical-code-reviews/README.md)).

## Legend

| Marker | Meaning |
|--------|---------|
| 🏢 **Official Amalitech** | Stated in the PDF, with section and page |
| ✅ **Industry best practice** | Not in the PDF. Appears in this section only as a pointer to other chapters |

---

Back: [10 Engineering checklists](../10-engineering-checklists/README.md) · Start: [§1 Introduction](./s01-introduction/README.md)
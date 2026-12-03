# §2 General Overview (p.5)

> Back to [Official reference](../README.md) · Previous: [§1](../s01-introduction/README.md) · Next: [§3 Naming conventions](../s03-naming-conventions/README.md)

**PDF pages:** 5 · **Changed in this edition:** none noted for this chapter.

## 2.1 Definition of clean code (p.5)

🏢 "Code is clean if it can be understood easily by everyone on the team. Clean code can be read and enhanced by a developer other than its original author."

🏢 "Clean code does not rely on language-specific rules. It relies on language-agnostic principles agreed by the developer community."

| ID | Rule | Page |
|----|------|------|
| R2.1.1 | Clean code is code that everyone on the team can understand easily. | p.5 |
| R2.1.2 | Clean code can be read and enhanced by a developer other than its author. | p.5 |
| R2.1.3 | Clean code relies on language-agnostic principles agreed by the developer community, not on language-specific rules. | p.5 |

## 2.2 General principles (p.5)

"At AmaliTech, our teams are guided by the following principles:"

| ID | Principle | Official wording (p.5) |
|----|-----------|------------------------|
| R2.2.1 | **KISS** | "keep it simple. Avoid unnecessary complexity. Ask: 'can this be written in a simpler way?'" |
| R2.2.2 | **DRY** | "do not repeat yourself. Every piece of knowledge must have a single, unambiguous, authoritative representation in the codebase." |
| R2.2.3 | **YAGNI** | "you are not going to need it. Do not add functionality until it is needed." |
| R2.2.4 | **Composition over inheritance** | "design types around what they do, not what they are. Prefer holding a collaborator to extending a class." |
| R2.2.5 | **Favour readability** | "a machine can read your code; make sure a person can too. When working with others, prefer readability over conciseness." |
| R2.2.6 | **Practise consistency** | "if you decide to do something a certain way, do it that way throughout the project. If you must depart from the choice, explain why in a comment." |

🏢 (p.5) "Beyond these general principles, the rest of this handbook sets out the rules for: names; functions; concurrency; error handling; formatting; objects and data structures; test-driven development; comments; source code structure; and the SOLID principles."

## Where this is explained in the repository

| Topic | File |
|-------|------|
| Definition of clean code | [01 Clean code](../../01-clean-code/README.md) |
| KISS | [03 KISS](../../03-core-engineering-principles/kiss/README.md) |
| DRY | [03 DRY](../../03-core-engineering-principles/dry/README.md) |
| YAGNI | [03 YAGNI](../../03-core-engineering-principles/yagni/README.md) |
| Composition over inheritance | [03 Composition over inheritance](../../03-core-engineering-principles/composition-over-inheritance/README.md) |
| Readability, duplication | [01 Readability and duplication](../../01-clean-code/readability-duplication/README.md) |
| Consistency | [01 Clean code](../../01-clean-code/README.md), [Before writing code](../../10-engineering-checklists/before-writing-code/README.md) |

---

Back: [§1](../s01-introduction/README.md) · Next: [§3 Naming conventions](../s03-naming-conventions/README.md)
# 02 — SOLID Principles

> Companion notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## What the PDF says

- 🏢 **Official Amalitech (§12, p.28):** SOLID, as described by Robert C. Martin, stands for Single-responsibility, Open-closed, Liskov substitution, Interface segregation and Dependency inversion.
- 🏢 **Official Amalitech (§12, p.28):** These principles lead to software that is easier to maintain and extend as a project grows, and help to avoid code smells. AmaliTech **strongly encourages** its engineers to follow them.

Note the wording: the PDF says "strongly encourages" for SOLID. It does not use "must" here, unlike §3 (naming) or §9 (100% coverage). Keep that difference in mind when you discuss priorities in a review.

## The five principles

| Letter | Principle | Official one-line rule | Official section | Page |
|--------|-----------|-----------------------|------------------|------|
| S | [Single responsibility](./srp/README.md) | A class should have one, and only one, reason to change: it should have one job. | §12.1 | 28 |
| O | [Open-closed](./ocp/README.md) | Open for extension, closed for modification. | §12.2 | 29 |
| L | [Liskov substitution](./lsp/README.md) | Every subclass must be usable wherever its parent class is expected, without the caller noticing a difference. | §12.3 | 29–30 |
| I | [Interface segregation](./isp/README.md) | A client should never be forced to implement an interface it does not use, or to depend on methods it does not need. | §12.4 | 30–31 |
| D | [Dependency inversion](./dip/README.md) | Depend on abstractions, not on concrete classes. High-level modules should not depend on low-level modules; both should depend on abstractions. | §12.5 | 31 |

## How the principles relate to each other

- ✅ **Industry best practice:** SRP keeps classes small. OCP lets you grow them without editing. LSP keeps inheritance honest. ISP keeps contracts narrow. DIP keeps the direction of dependencies pointing at abstractions. The five are usually applied together, not one at a time.
- 🏢 **Official Amalitech (§2.2, p.5):** The general principles (KISS, YAGNI, composition over inheritance) sit alongside SOLID. Do not apply a SOLID principle so heavily that it breaks KISS or YAGNI.

## How each chapter is organised

Each chapter has the same sections: official statement, simple explanation, why it matters, BAD Java, what is wrong, GOOD Java, what improved, a practical example and exercises. Official content is labelled 🏢 with section and page. Additions are labelled ✅.

All Java snippets in these chapters were checked with `javac`. As in the PDF (p.3), imports are sometimes omitted for brevity in prose, but the code blocks here are self-contained.

## Quick diagnostic

| Symptom in code | Likely principle |
|-----------------|------------------|
| Class name contains "And", "Manager" or "Utils" and has unrelated methods | SRP |
| Adding a feature means editing an existing `if`/`switch` | OCP |
| Subclass overrides a method to throw an exception or do nothing | LSP / ISP |
| `instanceof` checks before calling a method | LSP |
| Implementing methods that just throw `UnsupportedOperationException` | ISP |
| `new ConcreteClass()` inside business logic | DIP |
| Unit test needs a real database or network | DIP |

The table is ✅ industry best practice (a study aid). The principles it points to are official.

---

Chapters: [SRP](./srp/README.md) · [OCP](./ocp/README.md) · [LSP](./lsp/README.md) · [ISP](./isp/README.md) · [DIP](./dip/README.md)

Next: [03 — Core engineering principles](../03-core-engineering-principles/README.md)

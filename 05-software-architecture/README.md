# 05 — Software Architecture

> Companion notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Important: what is and is not official here

⚠️ **The AmaliTech PDF does not prescribe an architecture.** It does not mention MVC, layered architecture, hexagonal architecture, clean architecture, DDD or dependency-injection frameworks.

What the PDF does say that bears on architecture:

| Official statement | Source |
|--------------------|--------|
| Organise packages **by feature or by layer** as the project team agrees, and keep to the choice. | 🏢 §11.1, p.26 |
| Each project team agrees naming and structure rules, documents them in the project's technical specification, and makes them available to every member. | 🏢 §1, p.4 |
| Depend on abstractions, not on concrete classes. High-level modules should not depend on low-level modules. | 🏢 §12.5, p.31 |
| A class should have one reason to change. | 🏢 §12.1, p.28 |
| Prefer composition to inheritance. | 🏢 §2.2, p.5 |
| Prefer instance methods to static methods so behaviour can be replaced and tested. | 🏢 §8, p.21 |
| Before a project begins, testers and the project team document the testing methodology. | 🏢 §9, p.23 |

**Everything else in this section is ✅ Industry best practice.** Do not cite it as AmaliTech policy. When your project picks an architecture, record it in the technical specification as §1 (p.4) requires.

## Chapters

| Chapter | Topic | Official anchor |
|---------|-------|-----------------|
| [Layered, MVC, CSR](./layered-mvc-csr/README.md) | Controller-Service-Repository and MVC | §11.1 p.26 (packages by layer) |
| [Clean and hexagonal](./clean-hexagonal/README.md) | Ports and adapters, dependency rule | §12.5 p.31 |
| [Dependency injection](./dependency-injection/README.md) | Constructor injection, manual wiring, frameworks | §12.5 p.31 |
| [DDD fundamentals](./ddd-fundamentals/README.md) | Entities, value objects, aggregates, bounded contexts | §8 p.21 (records, hide internals) |
| [Composition and boundaries](./composition-boundaries/README.md) | Module boundaries, composing behaviour, public APIs | §2.2 p.5, §11.1 p.26 |

## How to choose (✅ industry)

| Situation | Reasonable start |
|-----------|------------------|
| Small CRUD service, short life | Layered (controller, service, repository) |
| Rules with real depth, several external systems | Hexagonal / clean, with domain at the centre |
| Many teams and a large business area | DDD bounded contexts, one module or service per context |
| Unsure | Layered, with interfaces at the edges (🏢 DIP, §12.5). Evolve as the need appears (🏢 YAGNI, §2.2, p.5). |

## Common thread

All the styles try to do the same thing, in different words: keep **business rules** free of **technical details** such as web frameworks and databases, so each can change and be tested separately. The official rules that serve that goal are SRP (§12.1), DIP (§12.5) and "prefer composition" (§2.2).

Back: [04 Java coding standards](../04-java-coding-standards/README.md) · Next: [06 Testing standards](../06-testing-standards/README.md)

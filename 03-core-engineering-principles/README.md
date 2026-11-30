# 03 — Core Engineering Principles

> Companion notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Which principles are official?

🏢 **Official Amalitech (§2.2, p.5)** names exactly six general principles: KISS, DRY, YAGNI, composition over inheritance, favour readability, and practise consistency. 🏢 **§8, p.21** adds encapsulation rules (hide internal structure).

The other topics here (separation of concerns, cohesion and coupling, reusability/maintainability/scalability/testability) are **not named as principles** in the PDF. Each chapter says exactly which official rules are related, and labels the rest ✅ industry best practice.

| Chapter | Status in the PDF | Official anchor |
|---------|-------------------|-----------------|
| [DRY](./dry/README.md) | 🏢 Official principle | §2.2, p.5 |
| [KISS](./kiss/README.md) | 🏢 Official principle | §2.2, p.5 |
| [YAGNI](./yagni/README.md) | 🏢 Official principle | §2.2, p.5 |
| [Composition over inheritance](./composition-over-inheritance/README.md) | 🏢 Official principle | §2.2, p.5 |
| [Encapsulation](./encapsulation/README.md) | 🏢 Official rules (not named as a principle) | §8, p.21 |
| [Separation of concerns](./separation-of-concerns/README.md) | ✅ Industry; related official rules | §7.1 p.17, §12.1 p.28 |
| [Cohesion and coupling](./cohesion-coupling/README.md) | ✅ Industry; related official rules | §8 p.21, §12 p.28 |
| [Reusability, maintainability, scalability, testability](./reusability-maintainability-scalability-testability/README.md) | Goals partly named | §1 p.4, §9 pp.22–23 |

## How the six official principles fit together

```text
KISS         -> keep the solution simple
YAGNI        -> do not build what is not needed yet
DRY          -> one source of truth for each piece of knowledge
Composition  -> build behaviour by holding collaborators
Readability  -> choose the version a human reads fastest
Consistency  -> do it the same way everywhere
```

- ✅ **Industry best practice:** The principles sometimes pull in different directions. DRY pushes you to merge similar code, but KISS and YAGNI warn you against abstractions you do not need yet. A reviewer's job is to ask which cost is larger today.
- 🏢 **Official Amalitech (§2.2, p.5):** The PDF gives no priority order. It expects judgement, and §13 (p.32) makes the team collectively responsible for applying the standard.

## Suggested reading order

1. [KISS](./kiss/README.md), [YAGNI](./yagni/README.md), [DRY](./dry/README.md): the "do less, say it once" group.
2. [Encapsulation](./encapsulation/README.md), [composition](./composition-over-inheritance/README.md): the object design group.
3. [Separation of concerns](./separation-of-concerns/README.md), [cohesion and coupling](./cohesion-coupling/README.md): the structure group.
4. [Quality goals](./reusability-maintainability-scalability-testability/README.md): why all of the above matter.

Back: [02 SOLID](../02-solid-principles/README.md) · Next: [04 Java coding standards](../04-java-coding-standards/README.md)

# 09 — Practical Code Reviews

> Back to [08 Security and reliability](../08-security-and-reliability/README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

Each case below takes a piece of bad Java code and reviews it the way a teammate would under 🏢 §13 (p.32): "peer code reviews to check the work, identify problems and suggest improvements against this standard."

Where the bad code comes from the PDF, the case says so and uses the official section and page. Where it is an extra illustration, it is labelled ✅ industry practice, and the principle it breaks still has its official reference.

## How each case is built

1. **The code under review**: bad Java, compiled with `javac --release 21`.
2. **What is wrong?** Concrete defects, in order of importance.
3. **Principle violated**: official § and page, quoted.
4. **Why it is a problem**: the effect on the team and the product.
5. **How to fix it**: numbered steps.
6. **Improved implementation**: compilable Java.
7. **Sample review comment**: tone and content to copy.
8. **Try it yourself**.

## The cases

| # | Case | Bad code | Official rules | Main chapter |
|---|------|----------|----------------|--------------|
| 1 | [Flag arguments](./01-flag-arguments/README.md) | `createFile(name, boolean temporary)` | 🏢 §4.5 p.11, §4.2 p.9, §12.1 p.28 | [Functions](../01-clean-code/functions/README.md) |
| 2 | [Swallowed exceptions](./02-swallowed-exceptions/README.md) | `catch (BookingException e) { /* ignore */ }` | 🏢 §6.1 p.14, §6.3 p.15 | [Exception handling](../04-java-coding-standards/exception-handling-logging/README.md) |
| 3 | [Magic numbers](./03-magic-numbers/README.md) | `idleMillis > 1_800_000` | 🏢 §3.4 p.6 | [Naming](../01-clean-code/naming/README.md) |
| 4 | [God class and SRP](./04-god-class-srp/README.md) | `OrderManager` that validates, prices, stores, notifies | 🏢 §12.1 p.28, §8 p.21 | [SRP](../02-solid-principles/srp/README.md) |
| 5 | [If-else chain and OCP](./05-if-else-chain-ocp/README.md) | `if (type.equals("EXPRESS")) ... else if ...` | 🏢 §12.2 p.29 | [OCP](../02-solid-principles/ocp/README.md) |
| 6 | [`new`-ing dependencies and DIP](./06-new-ing-dependencies-dip/README.md) | `private final X x = new X();` | 🏢 §12.5 p.31 | [DIP](../02-solid-principles/dip/README.md) |

## A review routine

When you review a PR, work through the categories in this order. The same order is in the [code review checklist](../10-engineering-checklists/code-review/README.md).

1. **Purpose.** What does the ticket ask? Does the diff do it, and only that?
2. **Design.** Single responsibility? Dependencies injected? Extension without edits?
3. **Correctness and errors.** Edge cases, nulls, error handling (§6), concurrency (§5).
4. **Tests.** One concept per test, independent, meaningful assertions (§9).
5. **Readability.** Names (§3), small methods (§4), comments (§10), formatting (§7, §11).
6. **Security and reliability.** See [section 08](../08-security-and-reliability/README.md).

## Quick smell lookup

| You see | Likely case | Rule |
|---------|-------------|------|
| A `boolean` parameter that switches branches | [1](./01-flag-arguments/README.md) | 🏢 §4.5, p.11 |
| `catch` with empty body, or only a log call | [2](./02-swallowed-exceptions/README.md) | 🏢 §6.1, p.14 |
| `throw new RuntimeException("Error")` | [2](./02-swallowed-exceptions/README.md) | 🏢 §6.3, p.15 |
| A literal such as `86400`, `0.15`, `1800000` | [3](./03-magic-numbers/README.md) | 🏢 §3.4, p.6 |
| A class named `...Manager` with 400 lines | [4](./04-god-class-srp/README.md) | 🏢 §12.1, §3.5 |
| `if (...) else if (...) else if (...)` on a type | [5](./05-if-else-chain-ocp/README.md) | 🏢 §12.2, p.29 |
| `new SomeService()` inside business code | [6](./06-new-ing-dependencies-dip/README.md) | 🏢 §12.5, p.31 |

Other smells from the PDF that are worth practising on your own code (no separate case file):

| Smell | Rule | Where to read |
|-------|------|---------------|
| Method over 20 lines, several things | 🏢 §4.1-4.2, pp.8-9 | [s04](../11-official-amalitech-reference/s04-functions/README.md) |
| Hidden side effect in a "check" method | 🏢 §4.4, p.10 | [s04](../11-official-amalitech-reference/s04-functions/README.md) |
| `new Thread(...)` | 🏢 §5.1, p.12 | [s05](../11-official-amalitech-reference/s05-concurrency/README.md) |
| Unsynchronised `count++` on shared state | 🏢 §5.3, p.13 | [s05](../11-official-amalitech-reference/s05-concurrency/README.md) |
| Commented-out code, journal comments | 🏢 §10.2, p.24 | [s10](../11-official-amalitech-reference/s10-commenting/README.md) |
| `import java.util.*;` | 🏢 §11.1, p.26 | [s11](../11-official-amalitech-reference/s11-source-code-structure/README.md) |
| Subclass that breaks the parent's contract | 🏢 §12.3, p.29 | [LSP](../02-solid-principles/lsp/README.md) |
| Interface with methods some classes cannot implement | 🏢 §12.4, p.30 | [ISP](../02-solid-principles/isp/README.md) |

---

Back: [08 Security and reliability](../08-security-and-reliability/README.md) · Next: [10 Engineering checklists](../10-engineering-checklists/README.md)

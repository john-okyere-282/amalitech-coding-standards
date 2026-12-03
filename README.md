# AmaliTech Coding Standards: Java Edition, Learning Reference

> A study guide and quick reference built around the official *AmaliTech Coding Standards, Java Edition* (2026, draft for sign-off, based on the 2022 standard).

## About this repository

This repository explains and extends the official PDF, [AmaliTech Coding Standards Java Edition.pdf](./AmaliTech%20Coding%20Standards%20Java%20Edition.pdf) (33 pages, in this folder). It has two purposes:

1. **Daily reference.** Look up a naming rule, a checklist, or a code review pattern while you work.
2. **Learning path.** Move from the principles to Java rules, design, testing, collaboration and release checklists.

### Status of the official document

The official PDF **has been found and analysed**. Its status is **draft for sign-off** (2026 edition, prepared October 2026; p.1). It restates the 2022 standard for Java. Rules, section numbers and order are unchanged from 2022, so "§4.5" means the same rule in both editions (p.3). Points marked "Changed in this edition" (§5, §6.1, §9, §11.1) need sign-off by the standard's owner (p.3).

Every rule from the PDF is reproduced, with page numbers, in [11 Official Amalitech reference](./11-official-amalitech-reference/README.md). The [rule index](./11-official-amalitech-reference/rule-index/README.md) maps each rule to the page that explains it.

### Legend

| Marker | Meaning |
|--------|---------|
| 🏢 **Official Amalitech** | Stated in the official PDF. Always given with a section and page, such as §4.5, p.11 |
| ✅ **Industry best practice** | Widely accepted professional practice. **Not** in the PDF. Used where the PDF is silent (for example Git, security, performance) |

Where the two differ, the official rule takes precedence for Amalitech engineers. Nothing in this repository should be read as an Amalitech rule unless it carries the 🏢 marker.

## Table of contents

| # | Section | What it covers | Main official source |
|---|---------|----------------|----------------------|
| [00](./00-introduction/README.md) | Introduction | What standards are and why they matter | §1, §2, §14 |
| [01](./01-clean-code/README.md) | Clean code | [Naming](./01-clean-code/naming/README.md), [functions](./01-clean-code/functions/README.md), [comments](./01-clean-code/comments/README.md), [formatting](./01-clean-code/formatting/README.md), [readability and duplication](./01-clean-code/readability-duplication/README.md), [code smells and refactoring](./01-clean-code/code-smells-refactoring/README.md) | §2-§4, §7, §10 |
| [02](./02-solid-principles/README.md) | SOLID principles | [SRP](./02-solid-principles/srp/README.md), [OCP](./02-solid-principles/ocp/README.md), [LSP](./02-solid-principles/lsp/README.md), [ISP](./02-solid-principles/isp/README.md), [DIP](./02-solid-principles/dip/README.md) | §12 |
| [03](./03-core-engineering-principles/README.md) | Core engineering principles | [KISS](./03-core-engineering-principles/kiss/README.md), [DRY](./03-core-engineering-principles/dry/README.md), [YAGNI](./03-core-engineering-principles/yagni/README.md), [composition over inheritance](./03-core-engineering-principles/composition-over-inheritance/README.md), [encapsulation](./03-core-engineering-principles/encapsulation/README.md), [cohesion and coupling](./03-core-engineering-principles/cohesion-coupling/README.md), [separation of concerns](./03-core-engineering-principles/separation-of-concerns/README.md), [reusability, maintainability, scalability, testability](./03-core-engineering-principles/reusability-maintainability-scalability-testability/README.md) | §2.2, §8 |
| [04](./04-java-coding-standards/README.md) | Java coding standards | [Naming](./04-java-coding-standards/naming/README.md), [formatting](./04-java-coding-standards/formatting-braces-indentation/README.md), [imports and packages](./04-java-coding-standards/imports-packages/README.md), [access modifiers](./04-java-coding-standards/access-modifiers/README.md), [exceptions and logging](./04-java-coding-standards/exception-handling-logging/README.md), [collections, streams, generics](./04-java-coding-standards/collections-streams-generics/README.md), [null handling and immutability](./04-java-coding-standards/null-handling-immutability/README.md), [method design](./04-java-coding-standards/method-design/README.md), concurrency summary | §3-§7, §11 |
| [05](./05-software-architecture/README.md) | Software architecture | [Layered, MVC, CSR](./05-software-architecture/layered-mvc-csr/README.md), [clean and hexagonal](./05-software-architecture/clean-hexagonal/README.md), [DDD fundamentals](./05-software-architecture/ddd-fundamentals/README.md), [dependency injection](./05-software-architecture/dependency-injection/README.md), [composition and boundaries](./05-software-architecture/composition-boundaries/README.md) | §12.5 (DIP), §2.2 |
| [06](./06-testing-standards/README.md) | Testing standards | [Naming and AAA](./06-testing-standards/naming-aaa/README.md), [unit and integration](./06-testing-standards/unit-integration/README.md), [coverage and mocking](./06-testing-standards/coverage-mocking/README.md), [independence, edge cases, testability](./06-testing-standards/independence-edge-cases-testability/README.md) | §9 |
| [07](./07-git-and-collaboration/README.md) | Git and collaboration | [Branch naming and commits](./07-git-and-collaboration/branch-naming-commits/README.md), [pull requests and code reviews](./07-git-and-collaboration/pull-requests-code-reviews/README.md), [merge conflicts and branching strategies](./07-git-and-collaboration/merge-conflicts-branching-strategies/README.md). Only the review roles are official | §13 (✅ for the rest) |
| [08](./08-security-and-reliability/README.md) | Security and reliability | [Input validation and SQL injection](./08-security-and-reliability/input-validation-sql-injection/README.md), [passwords, secrets, logging](./08-security-and-reliability/passwords-secrets-logging/README.md), [errors, dependencies, reliability, performance](./08-security-and-reliability/errors-dependencies-reliability-performance/README.md). Industry practice, linked to official §5 and §6 | §5, §6 (✅ for the rest) |
| [09](./09-practical-code-reviews/README.md) | Practical code reviews | Six worked cases: [flag arguments](./09-practical-code-reviews/01-flag-arguments/README.md), [swallowed exceptions](./09-practical-code-reviews/02-swallowed-exceptions/README.md), [magic numbers](./09-practical-code-reviews/03-magic-numbers/README.md), [God class](./09-practical-code-reviews/04-god-class-srp/README.md), [if-else chain](./09-practical-code-reviews/05-if-else-chain-ocp/README.md), [`new`-ing dependencies](./09-practical-code-reviews/06-new-ing-dependencies-dip/README.md) | §3.4, §4.5, §6, §12 |
| [10](./10-engineering-checklists/README.md) | Engineering checklists | [Before writing code](./10-engineering-checklists/before-writing-code/README.md), [during development](./10-engineering-checklists/during-development/README.md), [before committing](./10-engineering-checklists/before-committing/README.md), [before pull request](./10-engineering-checklists/before-pull-request/README.md), [before merging](./10-engineering-checklists/before-merging/README.md), [before deployment](./10-engineering-checklists/before-deployment/README.md), [code review](./10-engineering-checklists/code-review/README.md), [production readiness](./10-engineering-checklists/production-readiness/README.md) | All sections |
| [11](./11-official-amalitech-reference/README.md) | Official Amalitech reference | The PDF chapter by chapter ([§1](./11-official-amalitech-reference/s01-introduction/README.md) to [§14](./11-official-amalitech-reference/s14-conclusion/README.md)), plus the [rule index](./11-official-amalitech-reference/rule-index/README.md) | The whole PDF |

## Learning roadmap

Follow the order. Each stage builds on the one before it. Allow about one to two weeks if you study part time.

| Stage | Read | Goal | Time |
|-------|------|------|------|
| 1. Orientation | [00 Introduction](./00-introduction/README.md), then the PDF itself (33 pages) | Know what the standard is and how it is organised | 1-2 hours |
| 2. Write readable code | [01 Clean code](./01-clean-code/README.md), [04 Naming](./04-java-coding-standards/naming/README.md), [04 Formatting](./04-java-coding-standards/formatting-braces-indentation/README.md) | Names, small methods, comments, layout | 3-4 hours |
| 3. Principles and design | [02 SOLID](./02-solid-principles/README.md), [03 Core principles](./03-core-engineering-principles/README.md) | Design classes with one job, extend without editing | 4-5 hours |
| 4. Java practice | [04 Java coding standards](./04-java-coding-standards/README.md) | Exceptions, concurrency, collections, null handling | 3-4 hours |
| 5. Architecture | [05 Software architecture](./05-software-architecture/README.md) | Layers, dependency injection, boundaries | 2-3 hours |
| 6. Prove it works | [06 Testing standards](./06-testing-standards/README.md) | 100% coverage with meaningful assertions, one concept per test | 3-4 hours |
| 7. Work with a team | [07 Git and collaboration](./07-git-and-collaboration/README.md) | Branches, commits, pull requests, review | 2 hours |
| 8. Keep it safe | [08 Security and reliability](./08-security-and-reliability/README.md) | Validation, secrets, timeouts, dependencies | 2-3 hours |
| 9. Apply it | [09 Practical code reviews](./09-practical-code-reviews/README.md) | Review bad code and fix it | 3 hours |
| 10. Make it habit | [10 Engineering checklists](./10-engineering-checklists/README.md) | Use the checklists on real work | Ongoing |
| 11. Look things up | [11 Official reference](./11-official-amalitech-reference/README.md) | Find any rule and its page | Ongoing |

## Progress checklist

Copy this into your notes or tick it in your own fork.

- [ ] Read the official PDF from start to end (33 pages)
- [ ] Read [00 Introduction](./00-introduction/README.md)
- [ ] Completed [01 Clean code](./01-clean-code/README.md) and its exercises
- [ ] Completed [02 SOLID principles](./02-solid-principles/README.md): SRP, OCP, LSP, ISP, DIP
- [ ] Completed [03 Core engineering principles](./03-core-engineering-principles/README.md)
- [ ] Completed [04 Java coding standards](./04-java-coding-standards/README.md)
- [ ] Completed [05 Software architecture](./05-software-architecture/README.md)
- [ ] Completed [06 Testing standards](./06-testing-standards/README.md)
- [ ] Completed [07 Git and collaboration](./07-git-and-collaboration/README.md)
- [ ] Completed [08 Security and reliability](./08-security-and-reliability/README.md)
- [ ] Reviewed all six cases in [09 Practical code reviews](./09-practical-code-reviews/README.md) and wrote my own review comments
- [ ] Used the [before-committing](./10-engineering-checklists/before-committing/README.md) and [before-pull-request](./10-engineering-checklists/before-pull-request/README.md) checklists on a real change
- [ ] Reviewed a teammate's pull request with the [code review checklist](./10-engineering-checklists/code-review/README.md)
- [ ] Can find any rule in the [rule index](./11-official-amalitech-reference/rule-index/README.md)
- [ ] Can name the four "Changed in this edition" areas (§5, §6.1, §9, §11.1) and what changed

## How to use this repository

| If you want to... | Go to |
|-------------------|-------|
| Check what the standard actually says | [11 Official reference](./11-official-amalitech-reference/README.md) |
| Find which page covers a rule | [Rule index](./11-official-amalitech-reference/rule-index/README.md) |
| Review a pull request | [Code review checklist](./10-engineering-checklists/code-review/README.md) |
| Prepare a commit or PR | [Before committing](./10-engineering-checklists/before-committing/README.md), [Before pull request](./10-engineering-checklists/before-pull-request/README.md) |
| Learn from bad code | [09 Practical code reviews](./09-practical-code-reviews/README.md) |
| Onboard a new teammate | Follow the roadmap above, in order |

## Companion resource

This repository accompanies the **Java Notebook**, a collection of hands-on Java examples and exercises.

🔗 **Java Notebook:** [https://github.com/john-okyere-282/java-notebook](https://github.com/john-okyere-282/java-notebook)

## About the code in this repository

- Java snippets are written for **Java 21** (the PDF's target, p.3, p.4).
- Complete snippets compile with `javac --release 21` and need only the JDK.
- Snippets marked `// not compiled` are fragments, either copied verbatim from the PDF (which omits imports and collaborators, p.3) or needing a library such as JUnit or Spring.

## Contributing

1. Create a branch such as `docs/describe-your-change`.
2. Keep the 🏢 / ✅ labels accurate. Never label something 🏢 unless it is in the PDF, and give the section and page.
3. Compile complete Java snippets with `javac --release 21`.
4. Use relative links and check that they work.
5. Open a pull request. Follow [07 Git and collaboration](./07-git-and-collaboration/README.md).

---

*Based on: AmaliTech Coding Standards, Java Edition, 2026, draft for sign-off.*

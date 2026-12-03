# Rule Index

> Back to [Official reference](../README.md)

Every rule in the PDF, with its section, page, the chapter file here that quotes it, and the file in this repository that **explains** it. Rule ids (`R4.5`) are used in the chapter files. Page numbers are PDF pages.

Short link names: **Clean** = [01 Clean code](../../01-clean-code/README.md), **SOLID** = [02 SOLID](../../02-solid-principles/README.md), **Core** = [03 Core principles](../../03-core-engineering-principles/README.md), **Java** = [04 Java standards](../../04-java-coding-standards/README.md), **Test** = [06 Testing](../../06-testing-standards/README.md).

## §1 Introduction (p.4) · [s01](../s01-introduction/README.md)

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R1.1 | Each project team agrees its own procedures and naming definitions within this standard | 1 | p.4 | [00 Introduction](../../00-introduction/README.md) |
| R1.2 | Project rules are consistent throughout the project | 1 | p.4 | [00 Introduction](../../00-introduction/README.md) |
| R1.3 | Project rules are documented in the technical specification | 1 | p.4 | [Before writing code](../../10-engineering-checklists/before-writing-code/README.md) |
| R1.4 | Project rules are available to every team member | 1 | p.4 | [Before writing code](../../10-engineering-checklists/before-writing-code/README.md) |

## §2 General overview (p.5) · [s02](../s02-general-overview/README.md)

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R2.1.1 | Clean code is understood easily by everyone on the team | 2.1 | p.5 | [Clean](../../01-clean-code/README.md) |
| R2.1.2 | Clean code can be read and enhanced by someone other than its author | 2.1 | p.5 | [Clean](../../01-clean-code/README.md) |
| R2.1.3 | Clean code relies on language-agnostic principles | 2.1 | p.5 | [Clean](../../01-clean-code/README.md) |
| R2.2.1 | KISS | 2.2 | p.5 | [KISS](../../03-core-engineering-principles/kiss/README.md) |
| R2.2.2 | DRY | 2.2 | p.5 | [DRY](../../03-core-engineering-principles/dry/README.md) |
| R2.2.3 | YAGNI | 2.2 | p.5 | [YAGNI](../../03-core-engineering-principles/yagni/README.md) |
| R2.2.4 | Composition over inheritance | 2.2 | p.5 | [Composition](../../03-core-engineering-principles/composition-over-inheritance/README.md) |
| R2.2.5 | Favour readability over conciseness | 2.2 | p.5 | [Readability](../../01-clean-code/readability-duplication/README.md) |
| R2.2.6 | Practise consistency, and explain departures in a comment | 2.2 | p.5 | [Clean](../../01-clean-code/README.md) |

## §3 Naming conventions (pp.6-7) · [s03](../s03-naming-conventions/README.md)

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R3.1 | Descriptive, unambiguous names; do not use a comment to explain a name | 3.1 | p.6 | [Clean: naming](../../01-clean-code/naming/README.md) |
| R3.1a | No single-letter variable names without a solid reason | 3.1 | p.6 | [Java: naming](../../04-java-coding-standards/naming/README.md) |
| R3.2 | Meaningful distinctions; no misleading type words; prefer plurals | 3.2 | p.6 | [Clean: naming](../../01-clean-code/naming/README.md) |
| R3.3 | Pronounceable names | 3.3 | p.6 | [Clean: naming](../../01-clean-code/naming/README.md) |
| R3.4 | Named constants instead of magic numbers; no single-letter constants | 3.4 | pp.6-7 | [Case: magic numbers](../../09-practical-code-reviews/03-magic-numbers/README.md) |
| R3.5 | No noise words | 3.5 | p.7 | [Java: naming](../../04-java-coding-standards/naming/README.md) |
| R3.5a | No Hungarian notation or member prefixes | 3.5 | p.7 | [Java: naming](../../04-java-coding-standards/naming/README.md) |
| R3.5b | One word per concept | 3.5 | p.7 | [Clean: naming](../../01-clean-code/naming/README.md) |
| R3.T1 | Packages: lower case, no underscores, reversed domain | 3.5 table | p.7 | [Java: imports and packages](../../04-java-coding-standards/imports-packages/README.md) |
| R3.T2 | Classes and interfaces: UpperCamelCase nouns; acronyms as words | 3.5 table | p.7 | [Java: naming](../../04-java-coding-standards/naming/README.md) |
| R3.T3 | Methods: lowerCamelCase verbs | 3.5 table | p.7 | [Java: naming](../../04-java-coding-standards/naming/README.md) |
| R3.T4 | Variables and parameters: lowerCamelCase; no leading `_` or `$` | 3.5 table | p.7 | [Java: naming](../../04-java-coding-standards/naming/README.md) |
| R3.T5 | Constants: UPPER_SNAKE_CASE | 3.5 table | p.7 | [Java: naming](../../04-java-coding-standards/naming/README.md) |
| R3.T6 | Type parameters: one capital letter, optional digit | 3.5 table | p.7 | [Java: collections, streams, generics](../../04-java-coding-standards/collections-streams-generics/README.md) |
| R3.T7 | Teams may add naming rules consistent with the standard | 3.5 | p.7 | [Java: naming](../../04-java-coding-standards/naming/README.md) |

## §4 Functions (pp.8-11) · [s04](../s04-functions/README.md)

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R4.1 | Methods are small, rarely over 20 lines | 4.1 | p.8 | [Clean: functions](../../01-clean-code/functions/README.md) |
| R4.2 | A method does one thing | 4.2 | p.9 | [Java: method design](../../04-java-coding-standards/method-design/README.md) |
| R4.3 | Few arguments; group three or more into a record | 4.3 | p.10 | [Java: method design](../../04-java-coding-standards/method-design/README.md) |
| R4.4 | No side effects | 4.4 | p.10 | [Clean: functions](../../01-clean-code/functions/README.md) |
| R4.5 | No flag arguments | 4.5 | p.11 | [Case: flag arguments](../../09-practical-code-reviews/01-flag-arguments/README.md) |

## §5 Concurrency (pp.12-13) · [s05](../s05-concurrency/README.md) · Changed in this edition

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R5.1 | Use an executor, not raw threads; close it | 5.1 | p.12 | [Java: concurrency summary](../../04-java-coding-standards/README.md#concurrency-summary-official-5-pp1213) |
| R5.2 | Compose async work with `CompletableFuture`; do not lose failures | 5.2 | p.12 | [Java: exception handling](../../04-java-coding-standards/exception-handling-logging/README.md) |
| R5.3 | Share as little mutable state as possible; use `java.util.concurrent` | 5.3 | p.13 | [Java: null handling and immutability](../../04-java-coding-standards/null-handling-immutability/README.md) |

## §6 Error handling (pp.14-16) · [s06](../s06-error-handling/README.md) · Changed in this edition (§6.1)

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R6.1 | Do not ignore caught exceptions | 6.1 | p.14 | [Case: swallowed exceptions](../../09-practical-code-reviews/02-swallowed-exceptions/README.md) |
| R6.1a | Logging and carrying on is not handling | 6.1 | p.14 | [Java: exception handling](../../04-java-coding-standards/exception-handling-logging/README.md) |
| R6.1b | Catch only where you can do something useful | 6.1 | p.14 | [Java: exception handling](../../04-java-coding-standards/exception-handling-logging/README.md) |
| R6.1c | Rethrow with context, or return a result for one expected failure | 6.1 | pp.14-15 | [Java: exception handling](../../04-java-coding-standards/exception-handling-logging/README.md) |
| R6.2 | Do not ignore failed asynchronous work | 6.2 | p.15 | [Java: exception handling](../../04-java-coding-standards/exception-handling-logging/README.md) |
| R6.3 | Keep the cause and add context when rethrowing | 6.3 | p.15 | [Java: exception handling](../../04-java-coding-standards/exception-handling-logging/README.md) |
| R6.3a | Never replace a specific exception with `RuntimeException("Error")` | 6.3 | p.15 | [Case: swallowed exceptions](../../09-practical-code-reviews/02-swallowed-exceptions/README.md) |

## §7 Formatting (pp.17-20) · [s07](../s07-formatting/README.md)

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R7.1 | A file reads like a newspaper article | 7.1 | p.17 | [Clean: formatting](../../01-clean-code/formatting/README.md) |
| R7.2 | Blank lines separate concepts | 7.2 | p.17 | [Clean: formatting](../../01-clean-code/formatting/README.md) |
| R7.3 | Related lines are vertically dense | 7.3 | pp.17-18 | [Clean: formatting](../../01-clean-code/formatting/README.md) |
| R7.4 | Related concepts stay close; locals near first use | 7.4 | p.18 | [Clean: formatting](../../01-clean-code/formatting/README.md) |
| R7.5 | Instance variables at the top of the class | 7.5 | p.18 | [Java: formatting](../../04-java-coding-standards/formatting-braces-indentation/README.md) |
| R7.6 | Callers above callees | 7.6 | pp.18-19 | [Clean: formatting](../../01-clean-code/formatting/README.md) |
| R7.7 | Horizontal white space associates and separates | 7.7 | p.19 | [Java: formatting](../../04-java-coding-standards/formatting-braces-indentation/README.md) |
| R7.8 | Indent the hierarchy; team agrees width; Google style default | 7.8 | pp.19-20 | [Java: formatting](../../04-java-coding-standards/formatting-braces-indentation/README.md) |

## §8 Objects and data structures (p.21) · [s08](../s08-objects-and-data-structures/README.md)

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R8.1 | Hide internal structure | 8 | p.21 | [Core: encapsulation](../../03-core-engineering-principles/encapsulation/README.md) |
| R8.2 | Records for plain data | 8 | p.21 | [Java: null handling and immutability](../../04-java-coding-standards/null-handling-immutability/README.md) |
| R8.3 | Avoid hybrids | 8 | p.21 | [Core: encapsulation](../../03-core-engineering-principles/encapsulation/README.md) |
| R8.4 | Classes are small and do one thing | 8 | p.21 | [SOLID: SRP](../../02-solid-principles/srp/README.md) |
| R8.5 | Few instance variables | 8 | p.21 | [Core: cohesion and coupling](../../03-core-engineering-principles/cohesion-coupling/README.md) |
| R8.6 | A base class knows nothing about its subclasses | 8 | p.21 | [SOLID: LSP](../../02-solid-principles/lsp/README.md) |
| R8.7 | Several methods, not one told which behaviour to pick | 8 | p.21 | [Case: flag arguments](../../09-practical-code-reviews/01-flag-arguments/README.md) |
| R8.8 | Instance methods over static methods | 8 | p.21 | [Architecture: dependency injection](../../05-software-architecture/dependency-injection/README.md) |

## §9 Test-driven development (pp.22-23) · [s09](../s09-test-driven-development/README.md) · Changed in this edition

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R9.1 | 100% statement and branch coverage | 9 | p.22 | [Test: coverage and mocking](../../06-testing-standards/coverage-mocking/README.md) |
| R9.1a | Tests make assertions that would fail if the behaviour were wrong | 9 | p.22 | [Test: coverage and mocking](../../06-testing-standards/coverage-mocking/README.md) |
| R9.1b | Mutation testing (for example PIT) checks R9.1a | 9 | p.22 | [Test: coverage and mocking](../../06-testing-standards/coverage-mocking/README.md) |
| R9.2 | Tests are clean, readable, clear, simple, independent, fast, repeatable | 9 | p.22 | [Test: independence, edge cases, testability](../../06-testing-standards/independence-edge-cases-testability/README.md) |
| R9.3 | A single concept per test | 9 | pp.22-23 | [Test: naming and AAA](../../06-testing-standards/naming-aaa/README.md) |
| R9.4 | Document and follow the testing methodology | 9 | p.23 | [Test: unit and integration](../../06-testing-standards/unit-integration/README.md) |

## §10 Commenting (pp.24-25) · [s10](../s10-commenting/README.md)

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R10.1 | Comment only business-logic "why" | 10.1 | p.24 | [Clean: comments](../../01-clean-code/comments/README.md) |
| R10.1a | Javadoc on public API is not covered by R10.1 | 10.1 | p.24 | [Clean: comments](../../01-clean-code/comments/README.md) |
| R10.2 | No journal comments | 10.2 | p.24 | [Clean: comments](../../01-clean-code/comments/README.md) |
| R10.2a | No commented-out or dead code | 10.2 | p.24 | [Git: branch naming and commits](../../07-git-and-collaboration/branch-naming-commits/README.md) |
| R10.3 | No banners or positional markers | 10.3 | p.25 | [Clean: comments](../../01-clean-code/comments/README.md) |

## §11 Source code structure (pp.26-27) · [s11](../s11-source-code-structure/README.md) · Changed in this edition (§11.1)

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R11.1-R11.10 | General structure: vertical separation and density, variables near use, dependent and similar methods close, callers above callees, short lines, no horizontal alignment, white space, do not break indentation | 11 | p.26 | [Clean: formatting](../../01-clean-code/formatting/README.md) |
| R11.1.1 | One top-level class per file | 11.1 | p.26 | [Java: imports and packages](../../04-java-coding-standards/imports-packages/README.md) |
| R11.1.2 | File order: licence, package, imports, class | 11.1 | p.26 | [Java: imports and packages](../../04-java-coding-standards/imports-packages/README.md) |
| R11.1.3 | Package names as §3.5; organise by feature or layer | 11.1 | p.26 | [Java: imports and packages](../../04-java-coding-standards/imports-packages/README.md) |
| R11.1.4 | No wildcard imports; static and other imports in separate ASCII-ordered blocks | 11.1 | p.26 | [Java: imports and packages](../../04-java-coding-standards/imports-packages/README.md) |
| R11.1.5 | Braces always used; opening brace at end of line | 11.1 | p.26 | [Java: formatting](../../04-java-coding-standards/formatting-braces-indentation/README.md) |
| R11.1.6 | Column limit 100 | 11.1 | p.26 | [Java: formatting](../../04-java-coding-standards/formatting-braces-indentation/README.md) |
| R11.1.7 | One variable per declaration | 11.1 | p.26 | [Java: formatting](../../04-java-coding-standards/formatting-braces-indentation/README.md) |

## §12 SOLID (pp.28-31) · [s12](../s12-solid/README.md)

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R12.0 | Follow SOLID | 12 | p.28 | [SOLID](../../02-solid-principles/README.md) |
| R12.1 | SRP | 12.1 | p.28 | [SOLID: SRP](../../02-solid-principles/srp/README.md) |
| R12.2 | OCP | 12.2 | p.29 | [SOLID: OCP](../../02-solid-principles/ocp/README.md) |
| R12.3 | LSP | 12.3 | pp.29-30 | [SOLID: LSP](../../02-solid-principles/lsp/README.md) |
| R12.4 | ISP | 12.4 | pp.30-31 | [SOLID: ISP](../../02-solid-principles/isp/README.md) |
| R12.5 | DIP | 12.5 | p.31 | [SOLID: DIP](../../02-solid-principles/dip/README.md) |

## §13 Team responsibility (p.32) · [s13](../s13-team-responsibility/README.md)

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R13.1 | Collective responsibility; everyone holds everyone else accountable | 13 | p.32 | [Git: pull requests and code reviews](../../07-git-and-collaboration/pull-requests-code-reviews/README.md) |
| R13.2 | Peer code reviews for every iteration of tasks, tickets or issues | 13 | p.32 | [Git: pull requests and code reviews](../../07-git-and-collaboration/pull-requests-code-reviews/README.md) |
| R13.3 | Team lead is the quality reviewer before the final pull request is merged | 13 | p.32 | [Before merging](../../10-engineering-checklists/before-merging/README.md) |

## §14 Conclusion (p.33) · [s14](../s14-conclusion/README.md)

| ID | Rule | § | Page | Explained in |
|----|------|---|------|--------------|
| R14.1 | Always try to write code as cleanly as you can | 14 | p.33 | [00 Introduction](../../00-introduction/README.md) |
| R14.2 | Standards vary with application, industry, project and team | 14 | p.33 | [00 Introduction](../../00-introduction/README.md) |

---

Back: [Official reference](../README.md)
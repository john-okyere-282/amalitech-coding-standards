# Checklist: Code Review

> Back to [Before deployment](../before-deployment/README.md) · Next: [Production readiness](../production-readiness/README.md)

🏢 **Official (§13, p.32):** the team holds peer code reviews "to check the work, identify problems and suggest improvements against this standard", and project team leads act as the quality reviewer before a final pull request is merged. This checklist is the "against this standard" part. Each item is the official rule, with section and page.

Review in this order. Stop and discuss design problems before commenting on style.

## 1. Purpose and scope

- [ ] ✅ The change does what the ticket asks, and only that.
- [ ] 🏢 Nothing was added "just in case" (YAGNI, §2.2, p.5).
- [ ] 🏢 The solution is as simple as it can be (KISS, §2.2, p.5).
- [ ] 🏢 Nothing is duplicated that already exists elsewhere (DRY, §2.2, p.5).
- [ ] 🏢 Code is consistent with the rest of the project, or the departure is explained (§2.2, p.5).
- [ ] 🏢 A developer other than the author can understand it easily (§2.1, p.5).

## 2. Design

- [ ] 🏢 **SRP:** each class has one reason to change (§12.1, p.28).
- [ ] 🏢 **OCP:** adding a case does not mean editing working code, for example no growing `if / else if` chains (§12.2, p.29).
- [ ] 🏢 **LSP:** subclasses can be used wherever the parent is expected (§12.3, p.29).
- [ ] 🏢 **ISP:** no class is forced to implement unused methods (§12.4, p.30).
- [ ] 🏢 **DIP:** dependencies are abstractions passed in, not created with `new` (§12.5, p.31).
- [ ] 🏢 Composition is preferred to inheritance (§2.2, p.5).
- [ ] 🏢 Internal structure is hidden; fields are private; records are used for plain data; no hybrids (§8, p.21).
- [ ] 🏢 A base class knows nothing about its subclasses (§8, p.21).
- [ ] 🏢 Instance methods are preferred to static methods (§8, p.21).

## 3. Methods

- [ ] 🏢 Methods are small, rarely longer than 20 lines (§4.1, p.8).
- [ ] 🏢 Each does one thing (§4.2, p.9).
- [ ] 🏢 Few parameters. Related values grouped in a record (§4.3, p.10).
- [ ] 🏢 No hidden side effects (§4.4, p.10).
- [ ] 🏢 No flag arguments (§4.5, p.11).

## 4. Names

- [ ] 🏢 Descriptive and unambiguous, with no comment needed to explain them (§3.1, p.6).
- [ ] 🏢 No misleading words (`accountList` for a `Set`); no noise words; no encodings (§3.2, §3.5, pp.6-7).
- [ ] 🏢 Pronounceable and searchable; no magic numbers (§3.3-3.4, p.6).
- [ ] 🏢 Casing follows the identifier table (§3.5, p.7).
- [ ] 🏢 One word per concept (§3.5, p.7).

## 5. Errors and concurrency

- [ ] 🏢 No empty `catch`, and no "log and carry on" (§6.1, p.14).
- [ ] 🏢 Exceptions are caught only where something useful can be done (§6.1, p.14).
- [ ] 🏢 Rethrown exceptions keep the cause and add context (§6.3, p.15).
- [ ] 🏢 Failed asynchronous work is returned or handled (§6.2, p.15; §5.2, p.12).
- [ ] 🏢 `ExecutorService`, not raw threads (§5.1, p.12).
- [ ] 🏢 Minimal shared mutable state; `java.util.concurrent` types used (§5.3, p.13).

## 6. Tests

- [ ] 🏢 New code is covered to the 100% statement and branch target (§9, p.22).
- [ ] 🏢 Every test has an assertion that would fail if the behaviour were wrong (§9, p.22). Try breaking the code to see.
- [ ] 🏢 Each test: clean, readable, clear name, simple, independent, fast, repeatable (§9, p.22).
- [ ] 🏢 A single concept per test (§9, p.22-23).
- [ ] ✅ Edge cases and failure paths are tested, not only the happy path.

## 7. Readability and structure

- [ ] 🏢 Code reads like a newspaper article: high level at the top (§7.1, p.17).
- [ ] 🏢 Blank lines separate concepts; related lines are close (§7.2-7.4, pp.17-18).
- [ ] 🏢 Instance variables at the top; callers above callees (§7.5-7.6, p.18).
- [ ] 🏢 Indentation shows hierarchy; formatter used (§7.8, pp.19-20).
- [ ] 🏢 One top-level class per file (§11.1, p.26).
- [ ] 🏢 **No wildcard imports** (§11.1, p.26).
- [ ] 🏢 **Braces always used** (§11.1, p.26).
- [ ] 🏢 **No line over 100 columns** (§11.1, p.26).
- [ ] 🏢 One variable per declaration; no horizontal alignment (§11, §11.1, p.26).

## 8. Comments

- [ ] 🏢 Comments explain the business "why" only (§10.1, p.24).
- [ ] 🏢 **No commented-out code**, no journal comments (§10.2, p.24).
- [ ] 🏢 No banners or positional markers (§10.3, p.25).
- [ ] 🏢 Public API has Javadoc describing the contract (§10.1, p.24).

## 9. Security and reliability (✅ industry practice)

- [ ] ✅ Input is validated at the boundary. SQL uses `PreparedStatement` or bound parameters.
- [ ] ✅ No secrets or personal data in code, logs or `toString`.
- [ ] ✅ Outbound calls have timeouts. Retries are limited and only for idempotent work.
- [ ] ✅ Resources are closed with try-with-resources.
- [ ] ✅ Error responses to clients do not reveal internals.
- [ ] ✅ Dependencies are needed, pinned and scanned.

See [section 08](../../08-security-and-reliability/README.md) and [practical review cases](../../09-practical-code-reviews/README.md).

## Giving the review

- [ ] ✅ Comments are specific, polite and explain the reason, with the section reference when it is an official rule.
- [ ] ✅ I marked blocking comments and `nit:` comments differently.
- [ ] ✅ I noted what is done well.
- [ ] ✅ I reviewed within one working day.
- [ ] 🏢 If I am the team lead: I confirmed that the peer review happened and that the change meets the standard before the final merge (§13, p.32).

---

Back: [Before deployment](../before-deployment/README.md) · Next: [Production readiness](../production-readiness/README.md)
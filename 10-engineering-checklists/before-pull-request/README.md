# Checklist: Before Opening a Pull Request

> Back to [Before committing](../before-committing/README.md) · Next: [Before merging](../before-merging/README.md)

Official context: 🏢 §13 (p.32) says the team holds peer code reviews "for every iteration of tasks, tickets or issues", and that team leads act as the quality reviewer before a final pull request is merged. This checklist makes the review quick and useful.

## The branch

- [ ] ✅ The branch is up to date with `main` (merged or rebased), and conflicts are resolved. See [Merge conflicts](../../07-git-and-collaboration/merge-conflicts-branching-strategies/README.md).
- [ ] ✅ The branch name follows `type/ticket-short-description`.
- [ ] ✅ The history is tidy: atomic commits with clear messages, no "fix typo" or "WIP" commits left.
- [ ] ✅ The PR has one purpose and is small enough to review in one sitting (about 400 changed lines or fewer).

## Review your own diff on the PR page

- [ ] 🏢 No commented-out code, journal comments or dead code (§10.2, p.24).
- [ ] 🏢 No wildcard imports; no lines over 100 columns; braces everywhere (§11.1, p.26).
- [ ] 🏢 Names are descriptive; no magic numbers (§3, pp.6-7).
- [ ] 🏢 Methods are small and do one thing; no flag arguments (§4, pp.8-11).
- [ ] 🏢 No swallowed exceptions; exceptions rethrown with context and cause (§6, pp.14-16).
- [ ] 🏢 No raw threads; async failures handled (§5, pp.12-13).
- [ ] 🏢 Class design follows SRP, OCP, LSP, ISP and DIP (§12, pp.28-31).
- [ ] ✅ No secrets, personal data or sensitive values in code, config or logs.
- [ ] ✅ Input is validated and SQL is parameterised. See [section 08](../../08-security-and-reliability/README.md).

## Tests and build

- [ ] 🏢 All tests pass locally and in CI.
- [ ] 🏢 New code reaches **100% statement and branch coverage**, and the tests have meaningful assertions (§9, p.22). Mutation testing (for example PIT) is a practical check.
- [ ] 🏢 Tests are readable, independent, fast and repeatable, one concept each (§9, pp.22-23).
- [ ] ✅ Static analysis and the formatter pass in CI.
- [ ] ✅ No new compiler warnings or vulnerable dependencies.

## The description

- [ ] ✅ Title is clear and includes the ticket id.
- [ ] ✅ **What** changed, **why**, and **how** it was tested.
- [ ] ✅ Screenshots or sample output for visible changes.
- [ ] ✅ Risky or unusual areas are called out for reviewers.
- [ ] ✅ Migrations, configuration changes, feature flags and rollback notes are listed.
- [ ] ✅ Documentation (README, Javadoc on public API, ADR if a design decision was made) is updated. Javadoc describes the contract (§10.1, p.24).

## Reviewers

- [ ] 🏢 I requested **peer review** from teammates (§13, p.32).
- [ ] 🏢 I requested the **team lead** as quality reviewer before the final merge (§13, p.32).
- [ ] ✅ I told the reviewers where to look first.

---

Back: [Before committing](../before-committing/README.md) · Next: [Before merging](../before-merging/README.md)
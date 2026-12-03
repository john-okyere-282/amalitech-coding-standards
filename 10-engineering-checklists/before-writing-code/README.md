# Checklist: Before Writing Code

> Back to [Engineering checklists](../README.md) · Next: [During development](../during-development/README.md)

Use this before you open the editor. Spending ten minutes here saves hours of rework.

Legend: 🏢 official Amalitech rule (with section and page) · ✅ industry best practice.

## Understand the task

- [ ] ✅ I can state in one sentence what the ticket asks for and what "done" means.
- [ ] ✅ I know the acceptance criteria and have asked about anything unclear.
- [ ] ✅ I know what is **out of scope**, and I will not add it. 🏢 YAGNI: do not add functionality until it is needed (§2.2, p.5).
- [ ] ✅ I have identified who and what is affected: callers, data, other teams.

## Know the project rules

- [ ] 🏢 I have read the project's technical specification for its agreed naming definitions and procedures (§1, p.4).
- [ ] 🏢 I know the agreed indentation width and the IDE formatter is configured. Where nothing is agreed, the Google Java Style Guide applies (§7.8, p.20; §11.1, p.26).
- [ ] 🏢 I know the testing methodology agreed for the project: manual, unit, integration, regression, and tools (§9, p.23).
- [ ] 🏢 I will be consistent with existing choices in the project. If I must depart from one, I will explain why (§2.2, p.5).

## Design first

- [ ] 🏢 I have looked for the simplest solution ("can this be written in a simpler way?") (KISS, §2.2, p.5).
- [ ] 🏢 I have checked the codebase for existing code that already does this, so I do not repeat it (DRY, §2.2, p.5).
- [ ] 🏢 I know which classes will own which responsibility. Each has one job (SRP, §12.1, p.28).
- [ ] 🏢 I have identified collaborators (database, HTTP, clock, mail) and will pass them in as abstractions (DIP, §12.5, p.31).
- [ ] 🏢 I prefer composition to inheritance (§2.2, p.5).
- [ ] ✅ I have considered failure: what can go wrong, and what should the caller see? (§6)
- [ ] ✅ I have considered security: where does input come from, what is sensitive? See [section 08](../../08-security-and-reliability/README.md).
- [ ] ✅ For anything non-trivial, I have sketched the design or discussed it with a teammate before coding.

## Plan the tests

- [ ] 🏢 I know how I will reach 100% statement and branch coverage, with assertions that would fail if the behaviour were wrong (§9, p.22).
- [ ] 🏢 I will write tests that are clean, readable, clear, simple, independent, fast and repeatable, with a single concept per test (§9, pp.22-23).
- [ ] ✅ I will write the first failing test before the code (test-driven development).

## Prepare the workspace

- [ ] ✅ My local `main` is up to date: `git pull --ff-only`.
- [ ] ✅ I created a branch named `type/ticket-short-description`. See [Branch naming and commits](../../07-git-and-collaboration/branch-naming-commits/README.md).
- [ ] ✅ The project builds and the tests pass **before** I change anything.

---

Next: [During development](../during-development/README.md)
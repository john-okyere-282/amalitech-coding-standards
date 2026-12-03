# 07 — Git and Collaboration

> Back to [06 Testing standards](../06-testing-standards/README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## What the official PDF says

The PDF has **one** collaboration rule, in §13 (p.32). Everything else in this section is ✅ **industry best practice** and is labelled as such.

🏢 **Official Amalitech (§13, p.32):**

- Implementing the principles is "the collective responsibility of each project team. Everyone holds everyone else accountable."
- "For every iteration of tasks, tickets or issues, the team holds peer code reviews to check the work, identify problems and suggest improvements against this standard."
- "Project team leads act as the quality reviewer before a final pull request is merged."

Two more official rules touch Git indirectly:

- 🏢 §10.2, p.24: "AmaliTech engineers use version control to track history. Dead code, commented-out code and journal comments are not accepted. Use `git log` to see the history."
- 🏢 §2.2, p.5: practise consistency. If you decide to do something a certain way, do it that way throughout the project.

The PDF does **not** define branch names, commit message formats, a branching strategy, or pull request templates. The pages below are suggestions drawn from common practice. A project team may adopt them, or agree different rules and write them in the project's technical specification (🏢 §1, p.4).

## Chapters

| Chapter | Label | What it covers |
|---------|-------|----------------|
| [Branch naming and commits](./branch-naming-commits/README.md) | ✅ industry | Branch names, Conventional Commits, atomic commits, what never to commit |
| [Pull requests and code reviews](./pull-requests-code-reviews/README.md) | 🏢 §13 + ✅ industry | The official review roles, PR size and description, how to review and respond |
| [Merge conflicts and branching strategies](./merge-conflicts-branching-strategies/README.md) | ✅ industry | Trunk-based, GitHub flow, GitFlow, merge vs rebase vs squash, resolving conflicts |

## The official workflow in one picture

```text
 ticket / issue
      |
      v
 feature branch  --->  commits  --->  pull request
                                          |
                          peer code review (every iteration)   🏢 §13
                                          |
                          team lead quality review             🏢 §13
                                          |
                                     merge to main
```

Only the two review steps are official. The box shapes around them (feature branch, pull request) are the common way to implement them.

## Quick reference

| Topic | Rule | Label |
|-------|------|-------|
| Review | Peer review for every iteration of tasks, tickets or issues | 🏢 §13, p.32 |
| Review | Team lead is the quality reviewer before the final PR merge | 🏢 §13, p.32 |
| History | Use `git log`, not journal comments | 🏢 §10.2, p.24 |
| History | No commented-out code committed | 🏢 §10.2, p.24 |
| Branch | `type/ticket-short-description` | ✅ industry |
| Commit | Imperative subject of 50 to 72 characters, body explains why | ✅ industry |
| PR | Small, one purpose, description says what and why | ✅ industry |
| Conflict | Merge or rebase the target branch into yours regularly | ✅ industry |

Related checklists: [Before committing](../10-engineering-checklists/before-committing/README.md), [Before pull request](../10-engineering-checklists/before-pull-request/README.md), [Before merging](../10-engineering-checklists/before-merging/README.md), [Code review](../10-engineering-checklists/code-review/README.md).

---

Back: [06 Testing standards](../06-testing-standards/README.md) · Next: [08 Security and reliability](../08-security-and-reliability/README.md)

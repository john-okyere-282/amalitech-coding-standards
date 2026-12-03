# 10 — Engineering Checklists

> Back to [09 Practical code reviews](../09-practical-code-reviews/README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

Checklists turn the standard into habits. Each item is a tick box. Where an item comes from the official PDF it carries 🏢 and the section and page. Items without an official source carry ✅ and are industry practice.

The PDF has no checklists of its own. These were written for this repository by mapping the PDF's rules to the moments in a change's life.

## The checklists

| When | Checklist | Focus |
|------|-----------|-------|
| Before you start | [Before writing code](./before-writing-code/README.md) | Understand, design, plan tests, prepare branch |
| While you code | [During development](./during-development/README.md) | Names, methods, errors, formatting, comments, SOLID |
| Each commit | [Before committing](./before-committing/README.md) | Read the diff, no commented-out code, tools, message |
| Opening a PR | [Before pull request](./before-pull-request/README.md) | Branch, tests, description, request reviewers |
| Final merge | [Before merging](./before-merging/README.md) | Peer review done, team lead review done, CI green |
| Releasing | [Before deployment](./before-deployment/README.md) | Config, secrets, migrations, rollback, verification |
| Reviewing | [Code review](./code-review/README.md) | The standard, section by section |
| New service or major release | [Production readiness](./production-readiness/README.md) | Security, reliability, observability, operations |

## The official rules most often ticked

| Rule | Where it is checked | Source |
|------|---------------------|--------|
| 100% statement and branch coverage, with meaningful assertions | Committing, PR, merging, deployment, review | 🏢 §9, p.22 |
| No wildcard imports | Committing, PR, review | 🏢 §11.1, p.26 |
| Column limit of 100 | Committing, PR, review | 🏢 §11.1, p.26 |
| Braces always used | Committing, review | 🏢 §11.1, p.26 |
| No commented-out code or journal comments | Committing, PR, merging, review | 🏢 §10.2, p.24 |
| No swallowed exceptions | Development, PR, review | 🏢 §6.1, p.14 |
| Peer review each iteration; team lead reviews before the final merge | PR, merging, review | 🏢 §13, p.32 |
| Methods rarely over 20 lines | Development, review | 🏢 §4.1, p.8 |
| No flag arguments | Development, review | 🏢 §4.5, p.11 |
| No magic numbers | Development, review | 🏢 §3.4, p.6 |
| SOLID | Design, review | 🏢 §12, pp.28-31 |

Every official rule and its page is listed in the [rule index](../11-official-amalitech-reference/rule-index/README.md).

## How to use them

- ✅ Copy a checklist into your PR description or ticket, and tick it there so reviewers see it.
- ✅ Do not tick what you did not do. A checklist is a conversation with yourself, not a form.
- ✅ If a project agrees different rules, update the checklist for that project (🏢 §1, p.4: teams document their own procedures in the technical specification).
- ✅ Automate what you can (formatter, Checkstyle, coverage gate, secret scanner). A tool never forgets an item.

---

Back: [09 Practical code reviews](../09-practical-code-reviews/README.md) · Next: [11 Official Amalitech reference](../11-official-amalitech-reference/README.md)
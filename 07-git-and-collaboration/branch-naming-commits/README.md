# Branch Naming and Commits

> Back to [Git and collaboration](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

✅ **Industry best practice.** The PDF has no branch or commit rules. The only official links are §10.2 (p.24, history lives in version control) and §2.2 (p.5, consistency), which are quoted where they apply.

## Why it matters

- 🏢 **Official (§10.2, p.24):** "Use `git log` to see the history." That only works if the log is readable.
- ✅ A clear branch name tells a reviewer what the work is before they open it.
- ✅ Small, well-described commits make `git bisect`, `git revert` and code review practical.

## Branch names

✅ Use the pattern `type/ticket-short-description`, lower case, words separated by hyphens.

| Type | Use for | Example |
|------|---------|---------|
| `feature` | New behaviour | `feature/PAY-142-refund-endpoint` |
| `fix` | Bug fix | `fix/PAY-157-duplicate-receipt-email` |
| `refactor` | Behaviour-preserving restructure | `refactor/PAY-160-extract-price-calculator` |
| `test` | Tests only | `test/PAY-163-cancel-booking-edge-cases` |
| `docs` | Documentation only | `docs/PAY-170-update-readme` |
| `chore` | Build, dependencies, tooling | `chore/PAY-171-bump-junit` |
| `hotfix` | Urgent production fix | `hotfix/PAY-180-null-currency` |

Rules:

- ✅ Include the ticket id so tools can link the branch to the work.
- ✅ Keep the name under about 50 characters.
- ✅ One branch per ticket. Do not mix unrelated work.
- ✅ No spaces, underscores, personal names, or `final`, `new`, `test2`.
- 🏢 If your project team agrees a different scheme, follow that one throughout (§2.2, p.5: practise consistency) and write it in the technical specification (§1, p.4).

```bash
git switch main
git pull --ff-only
git switch -c feature/PAY-142-refund-endpoint
```

## Commit messages

✅ Use the [Conventional Commits](https://www.conventionalcommits.org/) layout. It is a public convention, not an Amalitech rule.

```text
<type>(<optional scope>): <subject>

<body: what changed and why, wrapped at 72 columns>

<footer: ticket reference, breaking change note>
```

| Part | Rule |
|------|------|
| Type | `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `perf`, `build`, `ci` |
| Subject | Imperative mood ("add", not "added"), no full stop, 50 characters ideal, 72 maximum |
| Body | Explain **why**, not how. The diff already shows how |
| Footer | `Refs: PAY-142`, or `BREAKING CHANGE: ...` |

### Good and bad

| Bad | Why | Good |
|-----|-----|------|
| `fix` | Says nothing | `fix(receipt): send one email per order` |
| `changes` | No information | `refactor(pricing): extract PriceCalculator from OrderService` |
| `WIP` | Not a finished thought | `feat(refund): add refund endpoint` |
| `Fixed bug where users could not log in sometimes and also updated readme and renamed classes` | Three changes, too long | Three separate commits |
| `Added commented-out old code just in case` | Breaks 🏢 §10.2 | Delete it. Git keeps it |

A complete message:

```text
fix(receipt): send one email per order

The mailer was called once per line item, so an order with three items
produced three receipts. Call it once after all items are saved.

Refs: PAY-157
```

## Atomic commits

✅ A commit is **atomic** when it does one logical thing and leaves the build green.

- One reason to change per commit. This mirrors 🏢 SRP at class level (§12.1, p.28) and "a function should do one thing" (§4.2, p.9).
- Keep refactoring and behaviour changes in separate commits. A reviewer can then check the refactoring is behaviour-neutral.
- Commit tests with the code they test.
- Use `git add -p` to stage part of a file.
- Before pushing, tidy local history with `git rebase -i` (only for commits nobody else has pulled).

```bash
git add -p                       # choose hunks interactively
git commit -m "refactor(pricing): extract PriceCalculator"
git commit -m "feat(pricing): add weekend surcharge"
```

## What never to commit

| Item | Why | Label |
|------|-----|-------|
| Passwords, tokens, keys, `.env` files | Git history is permanent. See [Passwords, secrets, logging](../../08-security-and-reliability/passwords-secrets-logging/README.md) | ✅ |
| Commented-out code | "not accepted" | 🏢 §10.2, p.24 |
| Journal comments (`// 2024-01-03 jp: changed this`) | Use `git log` | 🏢 §10.2, p.24 |
| Build output (`target/`, `build/`, `*.class`), IDE files | Noise and conflicts | ✅ |
| Large binaries | Slow clones | ✅ |
| Debug prints, `TODO` without a ticket | Noise | ✅ |

✅ Keep a `.gitignore` in the repository root. If a secret was committed, treat it as leaked: rotate it first, then remove it from history.

## Commit hygiene before pushing

1. `git status` and `git diff --staged`: read what you are about to commit.
2. Run the build and tests (see [Before committing](../../10-engineering-checklists/before-committing/README.md)).
3. Check the message against the table above.

## Common mistakes

- ✅ Committing "work in progress" to the shared branch. Use a personal branch or `git stash`.
- ✅ Huge commits titled "updates". They cannot be reviewed or reverted cleanly.
- ✅ Rewriting history that others have pulled (`git push --force` on a shared branch).
- ✅ Mixing formatting changes with logic changes. Run the formatter in its own commit.

## Exercises

1. Write the branch name and the first commit message for the ticket "PAY-190: customers see the wrong currency symbol for GHS".
2. Take a commit from your own history titled "fix stuff" and rewrite its message.
3. Split one imaginary commit that renames a class, fixes a bug and adds a test into three atomic commits.
4. Find one piece of commented-out code in a project. Which official rule does it break, and how do you recover it later?

---

Next: [Pull requests and code reviews](../pull-requests-code-reviews/README.md)

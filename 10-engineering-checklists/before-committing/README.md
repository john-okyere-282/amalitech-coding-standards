# Checklist: Before Committing

> Back to [During development](../during-development/README.md) · Next: [Before pull request](../before-pull-request/README.md)

Run this each time you commit. It takes two minutes.

## Read your own diff

- [ ] ✅ I ran `git status` and `git diff --staged`, and I read every line.
- [ ] ✅ The diff contains only changes for this one purpose. Unrelated edits are left out (`git add -p`).
- [ ] 🏢 **No commented-out code** and no journal comments. Version control keeps history; use `git log` (§10.2, p.24).
- [ ] 🏢 No dead code, unused variables, unused private methods, or unused imports (§10.2, p.24).
- [ ] 🏢 No banners or positional markers (§10.3, p.25).
- [ ] ✅ No debug prints, `System.out.println`, `printStackTrace()` or leftover `TODO` without a ticket.
- [ ] ✅ No secrets: passwords, tokens, keys, `.env` files, connection strings with credentials. See [Passwords, secrets, logging](../../08-security-and-reliability/passwords-secrets-logging/README.md).
- [ ] ✅ No generated or IDE files (`target/`, `build/`, `.idea/`, `*.class`).

## Standard checks that tools can do

- [ ] 🏢 **No wildcard imports** (`import java.util.*;`) (§11.1, p.26).
- [ ] 🏢 **No line longer than 100 columns** (§11.1, p.26).
- [ ] 🏢 Braces are used on every `if`, `else`, `for`, `do` and `while` (§11.1, p.26).
- [ ] 🏢 Code is formatted with the project formatter, using the agreed indentation (§7.8, p.20).
- [ ] 🏢 One top-level class per file; the package statement and imports are in the right order (§11.1, p.26).
- [ ] ✅ Static analysis (Checkstyle, SpotBugs, PMD, or the IDE) reports no new warnings.

## Build and test

- [ ] ✅ The project compiles with no warnings I introduced.
- [ ] 🏢 All tests pass, and the new code is covered. The target is **100% of statements and branches** (§9, p.22).
- [ ] 🏢 Each test has an assertion that would fail if the behaviour were wrong. Coverage alone does not count (§9, p.22).
- [ ] 🏢 One concept per test; the name states what is tested (§9, p.22).
- [ ] 🏢 Tests are independent, fast and repeatable (§9, p.22).

## Message

- [ ] ✅ Subject is imperative, at most 72 characters, no full stop: `fix(receipt): send one email per order`.
- [ ] ✅ Body explains **why**, not how.
- [ ] ✅ References the ticket: `Refs: PAY-157`.
- [ ] ✅ The commit is **atomic**: one logical change, and the build is green. See [Branch naming and commits](../../07-git-and-collaboration/branch-naming-commits/README.md).

## Quick commands

```bash
git status
git diff --staged
git add -p
git commit
```

---

Back: [During development](../during-development/README.md) · Next: [Before pull request](../before-pull-request/README.md)
# Merge Conflicts and Branching Strategies

> Back to [Git and collaboration](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

✅ **Industry best practice.** The PDF has no branching strategy. 🏢 §13 (p.32) only requires peer review and a team lead review before the final PR merge, so every strategy below must keep those two gates. 🏢 §1 (p.4) says each team agrees its own procedures and documents them in the project's technical specification. Pick one strategy per project and write it down.

## Choosing a branching strategy

| Strategy | How it works | Good for | Watch out for |
|----------|--------------|----------|---------------|
| **Trunk-based** | Short-lived branches (under a day or two) merged into `main` often; unfinished work hidden behind feature flags | Teams with strong CI and tests | Needs discipline and good automated tests |
| **GitHub flow** | `main` is always deployable. Branch per change, PR, review, merge, deploy | Most web services and small teams | Weak if you must maintain several released versions |
| **GitFlow** | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | Scheduled releases, several supported versions | Long-lived branches mean big merges |

✅ Default suggestion for a team with no preference: **GitHub flow**. It has the fewest rules and fits 🏢 §13 well, because every change goes through a PR where the two reviews happen.

### GitHub flow

```text
main  ----o----o----------o-----------o---->
           \              ^           ^
            o--o--o (PR) -/            \
                                        o--o (PR)
```

1. Branch from `main` (see [branch names](../branch-naming-commits/README.md)).
2. Commit small steps.
3. Open a PR. Peer review, then team lead review (🏢 §13).
4. CI passes, merge, delete the branch.

### GitFlow in short

- `develop` collects finished features.
- `release/1.4` stabilises a version; only bug fixes go in.
- `hotfix/*` branches from `main`, then is merged into both `main` and `develop`.

✅ Use it only when you really ship numbered releases. Otherwise it adds merge work for no benefit.

## Merge, rebase, squash

| Method | Result | Use when |
|--------|--------|----------|
| **Merge commit** | Keeps every commit and adds a merge commit | You want the full branch history |
| **Squash and merge** | One commit on `main` for the whole PR | Commits on the branch are messy; one PR is one change |
| **Rebase and merge** | Replays commits on top of `main`, linear history | Commits are already clean and atomic |

Rules of thumb:

- ✅ **Never rebase or force-push a branch other people have pulled.** Rebase rewrites commits.
- ✅ Rebase your *own* feature branch onto `main` to stay current: `git fetch && git rebase origin/main`.
- ✅ If you are unsure, merge `main` into your branch. It is safe and never rewrites history.
- ✅ If you force-push your own branch, use `git push --force-with-lease`, never plain `--force`.

## Why conflicts happen

Two branches changed the same lines, or one changed a file the other deleted or moved. Conflicts are normal. They get painful when branches live long.

### Reduce conflicts before they happen

| Habit | Why it helps | Link to the standard |
|-------|--------------|----------------------|
| Short-lived branches | Less drift from `main` | ✅ |
| Pull `main` into your branch daily | Small conflicts, early | ✅ |
| Small classes with one job | Two people rarely edit the same class | 🏢 SRP §12.1, p.28; §8, p.21 |
| Small methods | Edits stay local | 🏢 §4.1, p.8 |
| Run the formatter on its own commit | Whitespace noise does not collide with logic | 🏢 §7.8, p.20 |
| Agree on formatting in the IDE | No fights over layout | 🏢 §7.8, p.20; §11.1, p.26 |
| No horizontal alignment | Adding one line does not re-indent its neighbours | 🏢 §11, p.26 |
| Do not reorder members for taste | Moves look like deletes plus adds | ✅ |

## Resolving a conflict, step by step

```bash
git fetch origin
git merge origin/main        # or: git rebase origin/main
# CONFLICT (content): Merge conflict in src/main/java/com/amalitech/booking/SeatFinder.java
git status                   # lists "both modified" files
```

Git writes markers into the file:

```text
<<<<<<< HEAD
        int freeSeats = countFree(seats);
=======
        int freeSeats = seatMap.countFree();
>>>>>>> origin/main
```

1. **Understand both sides.** Read `git log origin/main -- <file>` and talk to the author if the intent is unclear.
2. **Edit the file** to the correct final code. Remove all three marker lines. Do not just keep one side blindly.
3. **Compile and run the tests.** A conflict that merges textually can still break behaviour.
4. `git add <file>`, then `git merge --continue` (or `git rebase --continue`).
5. Push. If you rebased your own branch, use `git push --force-with-lease`.

Abort at any time with `git merge --abort` or `git rebase --abort`.

### Conflict that is really a design clash

If both sides added different logic for the same feature, do not stitch the code together. Stop and agree the design with the other author, then redo one side. A merged result nobody understands will fail 🏢 §2.1 (p.5): clean code can be understood easily by everyone on the team.

### Tooling

- ✅ IDE merge tools (IntelliJ, VS Code) show three panes: yours, theirs, result.
- ✅ `git config --global merge.conflictstyle zdiff3` adds the common ancestor in the markers, which makes the intent clearer.
- ✅ `git rerere` remembers how you resolved a conflict and replays it.

## After resolving

- ✅ Re-read the combined diff. Resolution mistakes are invisible in the conflict view.
- ✅ Re-run the build and tests. 🏢 §9 (p.22) requires 100% statement and branch coverage with meaningful assertions, and the merged code must still meet it.
- ✅ Do not commit commented-out leftovers from either side (🏢 §10.2, p.24).
- ✅ Re-request review if the resolution changed behaviour. 🏢 §13 (p.32) review applies to the final code.

## Common mistakes

- ✅ Accepting "ours" or "theirs" for a whole file to make the conflict go away.
- ✅ Leaving conflict markers in the file. A CI grep for `<<<<<<<` catches this.
- ✅ Rebasing a shared branch.
- ✅ Letting a feature branch live for weeks.
- ✅ Merging without re-running tests.

## Exercises

1. In a scratch repository, create two branches that edit the same line, then resolve the conflict with a merge and again with a rebase. Compare `git log --graph`.
2. Which branching strategy would you choose for a team of four shipping a web API weekly? Write two sentences of justification.
3. List three official coding rules from this repository that make conflicts less likely, and explain each.

---

Back: [Pull requests and code reviews](../pull-requests-code-reviews/README.md) · Next: [08 Security and reliability](../../08-security-and-reliability/README.md)

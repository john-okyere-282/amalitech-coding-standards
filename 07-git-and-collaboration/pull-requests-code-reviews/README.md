# Pull Requests and Code Reviews

> Back to [Git and collaboration](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official rules (§13, p.32)

🏢 **Official Amalitech (§13, p.32):**

1. Meeting the standard is "the collective responsibility of each project team. Everyone holds everyone else accountable."
2. "For every iteration of tasks, tickets or issues, the team holds **peer code reviews** to check the work, identify problems and suggest improvements against this standard."
3. "Project **team leads act as the quality reviewer** before a final pull request is merged."

That is the full official text on the subject. The PDF does not say how large a PR may be, how many approvals are needed, what a PR description contains, or how long a review may take. The rest of this page is ✅ **industry best practice** that helps you meet the three rules above.

## How the official roles fit together

| Step | Who | Official? |
|------|-----|-----------|
| Write the change, review your own diff | Author | ✅ |
| Peer review against the standard | Teammates | 🏢 §13 |
| Quality review before the final merge | Team lead | 🏢 §13 |
| Merge | Author or team lead, as the team agrees | ✅ |

"Against this standard" means reviewers check the code against the rules in [section 11](../../11-official-amalitech-reference/README.md) and the [code review checklist](../../10-engineering-checklists/code-review/README.md), not against personal taste.

## For the author

### Keep the PR small

- ✅ Aim for under about 400 changed lines. Reviewers find fewer defects as the diff grows.
- ✅ One purpose per PR. A bug fix and an unrelated refactor are two PRs.
- ✅ Ship refactoring first, in its own PR, if it makes the real change easier to read.

### Review your own diff first

Open the PR in draft and read every line as if someone else wrote it. Check:

- no commented-out code or journal comments (🏢 §10.2, p.24)
- no wildcard imports, no line over 100 columns (🏢 §11.1, p.26)
- tests with assertions that would fail if the behaviour were wrong (🏢 §9, p.22)

See [Before pull request](../../10-engineering-checklists/before-pull-request/README.md).

### Write a useful description

```markdown
## What
Send one receipt email per order instead of one per line item.

## Why
PAY-157: customers with three-item orders received three emails.

## How
`OrderService.place` now calls `ReceiptMailer.send` once, after all items are saved.

## Testing
- Added `placeSendsOneReceiptForMultiItemOrder`
- Ran the full suite locally

## Notes for reviewers
No behaviour change for single-item orders. Please look at the retry in `ReceiptMailer`.
```

- ✅ Link the ticket.
- ✅ Say how you tested it. Add screenshots for UI changes.
- ✅ Call out risky areas and design choices so reviewers look there first.

### Respond to feedback

- ✅ Assume good intent. Comments are about the code, not you.
- ✅ Reply to every comment: change it, or explain why not.
- ✅ Do not resolve a thread you did not address. Let the reviewer resolve it.
- ✅ If a discussion runs past two rounds, talk in person or on a call, then write down the outcome.

## For the reviewer

### What to look for, in order

1. **Does it do what the ticket says?** Read the description, then the tests.
2. **Is the design sound?** Responsibilities (🏢 SRP §12.1), dependencies (🏢 DIP §12.5), extension points (🏢 OCP §12.2).
3. **Is it correct and safe?** Edge cases, null handling, error handling (🏢 §6), concurrency (🏢 §5), security ([section 08](../../08-security-and-reliability/README.md)).
4. **Are the tests good?** One concept per test, independent, fast, repeatable, meaningful assertions (🏢 §9, pp.22-23).
5. **Is it readable?** Names (🏢 §3), small methods (🏢 §4), formatting (🏢 §7, §11).
6. **Is it consistent with the project?** (🏢 §2.2, p.5.)

Do not spend review time on what a tool can check. Let the formatter and static analysis handle indentation and imports.

### How to write comments

| Instead of | Write |
|------------|-------|
| "This is wrong." | "If `bookingId` is null this throws `NullPointerException` at line 42. Should we validate at the controller?" |
| "Bad name." | "`data` is a noise word (§3.5). Could this be `pendingRefunds`?" |
| "Why did you do this?" | "I do not follow the reason for the second query. Is there a constraint I am missing?" |

- ✅ Ask questions. Offer an alternative and the reason.
- ✅ Mark the weight: **blocking**, or `nit:` for optional style points.
- ✅ Say what is good. Reviews also spread knowledge.
- ✅ Review within one working day if you can. A waiting PR blocks someone.

### Approving

✅ Approve only when you would be comfortable maintaining the code. "Looks good to me" without having read the diff is not a review, and 🏢 §13 says everyone holds everyone else accountable.

## Team lead quality review (🏢 §13)

The PDF names the team lead as "the quality reviewer before a final pull request is merged". It does not list what the lead checks. Suggested focus (✅ industry practice, not official):

- The peer review actually happened and comments were addressed.
- The change meets the checklists: [Before merging](../../10-engineering-checklists/before-merging/README.md).
- Architecture and long-term maintainability, not only line-level detail.
- Test quality, including whether coverage came with assertions (🏢 §9, p.22).

## Example review thread

Code under review:

```java
// not compiled: excerpt of a PR diff, collaborators omitted
class TicketService {
    void cancel(String bookingId) {
        try {
            bookings.cancel(bookingId);
        } catch (BookingException e) {
            log.error("Cancel failed", e);
        }
    }
}
```

Review comment:

> **blocking.** The caller thinks the cancellation worked after a failure. This is the "log and carry on" pattern the standard calls out in §6.1 (p.14). Either rethrow with context and the cause (§6.3, p.15), or return a result for the one expected failure. Compare the good examples on p.14-15.

A worked version of this case is in [Swallowed exceptions](../../09-practical-code-reviews/02-swallowed-exceptions/README.md).

## Common mistakes

- ✅ Huge PRs that nobody reads closely.
- ✅ Opening the PR with no description.
- ✅ Reviewers who comment on style the formatter should fix.
- ✅ Merging while threads are unresolved.
- ✅ Skipping the team lead review "because it is small". 🏢 §13 does not make exceptions.

## Exercises

1. Write a PR description for a change you made recently, using the template.
2. Review the code in [Flag arguments](../../09-practical-code-reviews/01-flag-arguments/README.md) before reading the answer. Write three review comments with the right section references.
3. Rewrite the comment "this is messy" so it is specific and actionable.

---

Back: [Branch naming and commits](../branch-naming-commits/README.md) · Next: [Merge conflicts and branching strategies](../merge-conflicts-branching-strategies/README.md)

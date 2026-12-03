# Checklist: Before Merging

> Back to [Before pull request](../before-pull-request/README.md) · Next: [Before deployment](../before-deployment/README.md)

For the author and the **team lead**. 🏢 §13 (p.32): "Project team leads act as the quality reviewer before a final pull request is merged."

## Review gates (🏢 §13, p.32)

- [ ] 🏢 Peer code review is complete for this iteration of the task, ticket or issue.
- [ ] 🏢 Reviewers checked the work "against this standard" (the rules in [section 11](../../11-official-amalitech-reference/README.md)).
- [ ] 🏢 **The team lead has done the final quality review** and approved.
- [ ] ✅ All review threads are resolved by the people who raised them. Each blocking comment is fixed or has an agreed reply.
- [ ] ✅ If the code changed after the last approval in a way that affects behaviour, it was reviewed again.

## Automated gates

- [ ] ✅ CI is green on the **latest** commit, after the final rebase or merge from `main`.
- [ ] 🏢 Test coverage meets the **100% statements and branches** target (§9, p.22), and tests include meaningful assertions.
- [ ] ✅ Static analysis, formatting and dependency scans pass.
- [ ] ✅ No merge-conflict markers (`<<<<<<<`) in the diff.

## Quality gates

- [ ] 🏢 No commented-out code, journal comments, positional markers or dead code (§10.1-10.3, pp.24-25).
- [ ] 🏢 No wildcard imports; lines at most 100 columns (§11.1, p.26).
- [ ] 🏢 No swallowed exceptions and no "log and carry on" (§6.1, p.14).
- [ ] 🏢 Class and method design follows the standard (§4, §8, §12).
- [ ] ✅ Nothing in the diff is outside the ticket's scope.
- [ ] ✅ Public API or schema changes are backward compatible, or the break is documented.
- [ ] ✅ Database migrations are reversible, or have a documented plan.
- [ ] ✅ Configuration and feature flags are documented and have safe defaults.
- [ ] ✅ Documentation is updated.

## The merge itself

- [ ] ✅ The merge method follows the team agreement (merge commit, squash, or rebase). See [Merge conflicts and branching strategies](../../07-git-and-collaboration/merge-conflicts-branching-strategies/README.md).
- [ ] ✅ The merged commit message is clear and references the ticket.
- [ ] ✅ I delete the branch after the merge.
- [ ] ✅ I watch the pipeline on `main` after merging, and I am available if it fails.
- [ ] ✅ The ticket is updated with the PR link and the status.

---

Back: [Before pull request](../before-pull-request/README.md) · Next: [Before deployment](../before-deployment/README.md)
# Checklist: Before Deployment

> Back to [Before merging](../before-merging/README.md) · Next: [Code review](../code-review/README.md)

✅ **Industry best practice.** The PDF has no deployment rules. It does say that, "without enough tests, every deployment is a guess that nothing has broken" (🏢 §9, p.22), which is the reason for the first section below.

## Confidence in the build

- [ ] 🏢 The pipeline for the exact commit being deployed is green, including tests at **100% statement and branch coverage** with meaningful assertions (§9, p.22).
- [ ] 🏢 The testing methodology agreed for the project has been followed: unit, integration and regression tests, and manual tests where agreed (§9, p.23).
- [ ] 🏢 The pull request received peer review, and team lead review before the merge (§13, p.32).
- [ ] ✅ The artifact is built once and promoted through environments. It is not rebuilt per environment.
- [ ] ✅ The version is tagged and the release notes list the changes and tickets.

## Environment and configuration

- [ ] ✅ All configuration for the target environment exists and is valid. The application fails fast at startup if something is missing.
- [ ] ✅ **No secrets in the artifact, image or repository.** They come from a secrets manager or environment. See [Passwords, secrets, logging](../../08-security-and-reliability/passwords-secrets-logging/README.md).
- [ ] ✅ Secrets for this environment are different from other environments and have been rotated if needed.
- [ ] ✅ Feature flags are set to the intended values.
- [ ] ✅ Dependency scan shows no unresolved high or critical vulnerabilities. Versions are pinned.
- [ ] ✅ The runtime (JDK) version matches what was tested.

## Data and compatibility

- [ ] ✅ Database migrations were tested on a copy of production-like data.
- [ ] ✅ Migrations are backward compatible with the **previous** release (so a rollback works), or the order of deployment is documented.
- [ ] ✅ A backup was taken, or confirmed recent and restorable.
- [ ] ✅ API and message-format changes are compatible with existing clients.

## Plan

- [ ] ✅ There is a **rollback plan** and it has been tried at least once outside production.
- [ ] ✅ The deployment window is agreed. It avoids high-traffic times and weekends unless required.
- [ ] ✅ People who need to know (support, product, other teams) have been told.
- [ ] ✅ The on-call engineer is aware, and someone who knows the change is available.
- [ ] ✅ I know what to watch after the deploy (error rate, latency, key business metrics) and for how long.

## Verification after deployment

- [ ] ✅ Health checks (liveness and readiness) are passing.
- [ ] ✅ A smoke test of the main user journey passes.
- [ ] ✅ Logs show no new errors, and no sensitive values.
- [ ] ✅ Metrics are normal for the agreed observation period.
- [ ] ✅ The ticket and release record are updated.

---

Back: [Before merging](../before-merging/README.md) · Next: [Code review](../code-review/README.md)
# Checklist: Production Readiness

> Back to [Code review](../code-review/README.md) · Back to [Engineering checklists](../README.md)

✅ **Industry best practice**, with official hooks where they exist. Use this for a new service, or before a major release. For a routine release, use [Before deployment](../before-deployment/README.md).

## 1. Code quality (official)

- [ ] 🏢 The code was reviewed by peers, and the team lead acted as quality reviewer before the final merge (§13, p.32).
- [ ] 🏢 Test coverage is 100% of statements and branches with meaningful assertions (§9, p.22).
- [ ] 🏢 The testing methodology (manual, unit, integration, regression, tools) is documented and has been followed (§9, p.23).
- [ ] 🏢 No commented-out code, dead code or journal comments (§10.2, p.24).
- [ ] 🏢 No swallowed exceptions; failures reach callers with context (§6, pp.14-16).
- [ ] 🏢 Concurrency uses executors and shared state is minimal (§5, pp.12-13).
- [ ] 🏢 Project naming and structure rules are documented in the technical specification and available to every team member (§1, p.4).

## 2. Security

- [ ] ✅ All inputs are validated at the boundary. SQL is parameterised. See [Input validation and SQL injection](../../08-security-and-reliability/input-validation-sql-injection/README.md).
- [ ] ✅ Authentication and authorisation are enforced on every endpoint. Authorisation fails closed.
- [ ] ✅ Passwords are hashed with Argon2id, bcrypt, scrypt or PBKDF2. See [Passwords, secrets, logging](../../08-security-and-reliability/passwords-secrets-logging/README.md).
- [ ] ✅ Secrets come from a secrets manager. None are in code, images or logs. Each environment has its own.
- [ ] ✅ TLS is used for all traffic. Certificates have expiry monitoring.
- [ ] ✅ Dependencies are pinned and scanned; no known critical vulnerabilities.
- [ ] ✅ Error responses and logs reveal no stack traces, SQL, or personal data.
- [ ] ✅ The application runs with least privilege: database user, cloud role, file system access.

## 3. Reliability

- [ ] ✅ Every outbound call has a connect and a request timeout.
- [ ] ✅ Retries use limits and backoff, and apply only to idempotent operations.
- [ ] ✅ Failure of a dependency is handled: the service degrades or fails clearly, never silently.
- [ ] ✅ Graceful shutdown: in-flight work completes, executors and connections are closed.
- [ ] ✅ Configuration is validated at startup, and the application fails fast if invalid.
- [ ] ✅ Health endpoints exist for liveness and readiness.
- [ ] ✅ Queue consumers are idempotent. Messages may arrive twice.
- [ ] ✅ Resource limits are set: memory, threads, connection pool sizes, request size, page size.

## 4. Observability

- [ ] ✅ Structured logs with a correlation or request id across services.
- [ ] ✅ Log levels are used deliberately. No `System.out`. No sensitive data.
- [ ] ✅ Metrics: request rate, error rate, latency (p50, p95, p99), saturation (CPU, memory, pool use), key business counters.
- [ ] ✅ Dashboards exist for the above.
- [ ] ✅ Alerts are defined, point to a runbook, and fire on symptoms users feel.
- [ ] ✅ Distributed tracing is enabled if there is more than one service.

## 5. Performance

- [ ] ✅ A load test shows the service meets the agreed targets (for example 95% of requests under 300 ms at expected peak).
- [ ] ✅ No unbounded queries, N+1 patterns, or unbounded caches.
- [ ] ✅ Database indexes support the main queries.
- [ ] ✅ JVM settings (heap, GC) were tested with realistic load.

## 6. Data

- [ ] ✅ Migrations are versioned (Flyway, Liquibase), tested and backward compatible.
- [ ] ✅ Backups run, and a **restore** has been tested.
- [ ] ✅ Data retention and deletion rules are defined. Personal data is protected as required by law.

## 7. Operations

- [ ] ✅ Deployment is automated and repeatable. The same artifact moves through all environments.
- [ ] ✅ A **rollback** procedure exists and has been tried.
- [ ] ✅ A runbook covers start, stop, common failures and who to call.
- [ ] ✅ On-call ownership is agreed, with an escalation path.
- [ ] ✅ Capacity and scaling behaviour are understood.
- [ ] ✅ Rate limiting or protection against abuse is in place for public endpoints.

## 8. Documentation

- [ ] ✅ README explains how to build, test, configure and run.
- [ ] ✅ Public API is documented (Javadoc for the contract, 🏢 §10.1, p.24; OpenAPI for HTTP).
- [ ] ✅ Architecture decisions are recorded (ADRs).
- [ ] ✅ Release notes and known limitations are written.

## Sign-off

- [ ] 🏢 Team lead sign-off on quality (§13, p.32).
- [ ] ✅ Security review done (or accepted risk recorded).
- [ ] ✅ Product owner agrees the release.

---

Back: [Code review](../code-review/README.md) · Next: [11 Official Amalitech reference](../../11-official-amalitech-reference/README.md)
# 08 — Security and Reliability

> Back to [07 Git and collaboration](../07-git-and-collaboration/README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## What the official PDF says

The PDF has **no security chapter and no reliability chapter**. All guidance in this section is ✅ **industry best practice** unless a line is explicitly marked 🏢. The official rules that overlap with this topic are:

| Official rule | Page | Why it is relevant |
|---------------|------|--------------------|
| §6.1 Do not ignore caught exceptions | p.14 | Swallowed errors hide failures and let bad state continue |
| §6.2 Do not ignore failed asynchronous work | p.15 | Same problem in `CompletableFuture` |
| §6.3 Add context when you rethrow | p.15 | Diagnosable failures |
| §5.1-5.3 Executors, composed async work, minimal shared mutable state | pp.12-13 | Race conditions are reliability and security bugs |
| §3.4 Named constants instead of magic numbers | p.6 | Limits, timeouts and iteration counts are visible and changeable |
| §4.4 No side effects (the password check example) | p.10 | Hidden actions in security checks |
| §8 Hide internal structure; records for data | p.21 | Validated, immutable data types |
| §9 100% coverage with meaningful assertions | p.22 | Security checks must be tested to count |
| §12.5 Dependency inversion | p.31 | Swappable and fakeable clients, and libraries |

## Chapters

| Chapter | Label | Contents |
|---------|-------|----------|
| [Input validation and SQL injection](./input-validation-sql-injection/README.md) | ✅ industry | Validate at the boundary, `PreparedStatement`, allowlists, path traversal, XSS |
| [Passwords, secrets, logging](./passwords-secrets-logging/README.md) | ✅ industry (links to 🏢 §4.4, §6.1) | Password hashing, secrets handling, what never to log |
| [Errors, dependencies, reliability, performance](./errors-dependencies-reliability-performance/README.md) | 🏢 §5, §6 + ✅ industry | Safe error responses, dependency hygiene, timeouts, retries, profiling |

## The short version

1. ✅ Validate every input at the edge. Never build SQL from strings.
2. ✅ Hash passwords with a slow algorithm. Keep secrets out of code and logs.
3. 🏢 Never ignore or merely log a caught exception (§6.1, p.14). Rethrow with context and the cause (§6.3, p.15).
4. ✅ Set timeouts, limit retries, close resources.
5. 🏢 Use executors and share little mutable state (§5, pp.12-13).
6. ✅ Measure before you optimise.
7. ✅ Pin and scan dependencies.

## Java snippets

Complete Java snippets in this section are written to compile with `javac --release 21` without any library other than the JDK. Snippets that need Spring, SLF4J or JUnit are shown as comments or marked "not compiled".

## Security review prompts

Use these in a [code review](../10-engineering-checklists/code-review/README.md) and before [production](../10-engineering-checklists/production-readiness/README.md):

- Where does this input come from, and who can control it?
- Is every SQL statement parameterised?
- Does any log line, error message or `toString` expose a secret or personal data?
- What happens if this call times out, fails, or is repeated?
- Are the dependencies pinned, scanned, and still needed?

---

Back: [07 Git and collaboration](../07-git-and-collaboration/README.md) · Next: [09 Practical code reviews](../09-practical-code-reviews/README.md)

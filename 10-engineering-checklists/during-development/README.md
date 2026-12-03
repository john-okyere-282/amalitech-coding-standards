# Checklist: During Development

> Back to [Before writing code](../before-writing-code/README.md) · Next: [Before committing](../before-committing/README.md)

Keep this open while you code. Each item maps to the official rule where one exists.

## Names (§3, pp.6-7)

- [ ] 🏢 Names are descriptive and unambiguous. I did not explain a name with a comment (§3.1, p.6).
- [ ] 🏢 No single-letter names, except throwaway loop counters (`i`, `j`, `k`) and obvious lambda parameters (§3.1, p.6; §3.5 table, p.7).
- [ ] 🏢 I did not call a `Set` or `Map` a `...List`. A group is a plural: `users` (§3.2, p.6).
- [ ] 🏢 Names are pronounceable (§3.3, p.6).
- [ ] 🏢 Magic numbers are named constants in `UPPER_SNAKE_CASE` (§3.4, p.6; §3.5 table, p.7).
- [ ] 🏢 No noise words (`Info`, `Data`, `Manager`, `Object`, `Variable`, `The`) and no Hungarian notation or `m_`/`_` prefixes (§3.5, p.7).
- [ ] 🏢 One word per concept: I did not mix `fetch`, `retrieve` and `get` (§3.5, p.7).
- [ ] 🏢 Packages are lower case with no underscores, starting with the reversed domain (`com.amalitech...`). Classes are nouns in `UpperCamelCase`. Methods are verbs in `lowerCamelCase`. Acronyms are treated as words (`HttpClient`) (§3.5 table, p.7).

## Methods (§4, pp.8-11)

- [ ] 🏢 Each method is small, rarely longer than 20 lines (§4.1, p.8).
- [ ] 🏢 Each method does one thing, and its name says what (§4.2, p.9).
- [ ] 🏢 Each method has few parameters. Three or more are grouped into a record (§4.3, p.10).
- [ ] 🏢 No hidden side effects. A method named `check...` only checks (§4.4, p.10).
- [ ] 🏢 No boolean flag arguments. I wrote two methods instead (§4.5, p.11).

## Concurrency (§5, pp.12-13)

- [ ] 🏢 I used an `ExecutorService` (and closed it), not `new Thread(...)` (§5.1, p.12).
- [ ] 🏢 Asynchronous steps are composed with `CompletableFuture`, the future is returned, and failure is handled (§5.2, p.12).
- [ ] 🏢 Shared mutable state is minimal. I used records, `final` fields, `AtomicInteger`, `ConcurrentHashMap` (§5.3, p.13).

## Error handling (§6, pp.14-16)

- [ ] 🏢 No empty `catch`. No "log and carry on" (§6.1, p.14).
- [ ] 🏢 I catch an exception only where I can do something useful with it (§6.1, p.14).
- [ ] 🏢 Failed asynchronous work is returned or handled explicitly (§6.2, p.15).
- [ ] 🏢 When I rethrow, I keep the cause and add context. No `new RuntimeException("Error")` (§6.3, p.15).

## Objects and data (§8, p.21)

- [ ] 🏢 Fields are private. I expose behaviour, not data.
- [ ] 🏢 Plain data is a `record`. No hybrids of half behaviour and half getters/setters.
- [ ] 🏢 Classes are small, with few instance variables.
- [ ] 🏢 A base class knows nothing about its subclasses.
- [ ] 🏢 I prefer instance methods to static methods, so behaviour can be replaced and tested.

## Formatting and structure (§7, §11, pp.17-20, 26-27)

- [ ] 🏢 The file reads like a newspaper article: high-level first, detail below (§7.1, p.17).
- [ ] 🏢 Blank lines separate concepts. Related lines stay together (§7.2-7.3, p.17).
- [ ] 🏢 Instance variables are at the top of the class (§7.5, p.18).
- [ ] 🏢 Callers are above callees (§7.6, p.18).
- [ ] 🏢 Local variables are declared close to first use. Loop variables are in the loop (§7.4, p.18).
- [ ] 🏢 Code is indented to show hierarchy, with the formatter's settings (§7.8, p.19).
- [ ] 🏢 One top-level class per file, named after the class (§11.1, p.26).
- [ ] 🏢 **No wildcard imports** (§11.1, p.26).
- [ ] 🏢 Braces on every `if`, `else`, `for`, `do`, `while`, even for one statement (§11.1, p.26).
- [ ] 🏢 **Lines are at most 100 columns** (§11.1, p.26).
- [ ] 🏢 One variable per declaration (§11.1, p.26).
- [ ] 🏢 No horizontal alignment (§11, p.26).

## Comments (§10, pp.24-25)

- [ ] 🏢 I comment only business-logic "why" that code cannot express (§10.1, p.24).
- [ ] 🏢 **No commented-out code**, no journal comments, no dead code (§10.2, p.24).
- [ ] 🏢 No banners or positional markers (§10.3, p.25).
- [ ] 🏢 Public classes and methods have Javadoc describing the contract (§10.1, p.24).

## Design (§12, pp.28-31)

- [ ] 🏢 SRP: each class has one job (§12.1).
- [ ] 🏢 OCP: new behaviour does not mean editing code that already works (§12.2).
- [ ] 🏢 LSP: subclasses can stand in for the parent (§12.3).
- [ ] 🏢 ISP: no class implements methods it does not use (§12.4).
- [ ] 🏢 DIP: dependencies are abstractions passed in through the constructor (§12.5).

## Habits

- [ ] ✅ I commit small, atomic steps and keep the build green.
- [ ] ✅ I run the tests often, not only at the end.
- [ ] ✅ I validate input at the boundary and use `PreparedStatement` for SQL. See [section 08](../../08-security-and-reliability/input-validation-sql-injection/README.md).
- [ ] ✅ I keep secrets out of code and logs.
- [ ] ✅ I leave the code a little better than I found it, without unrelated refactoring in this change.

---

Back: [Before writing code](../before-writing-code/README.md) · Next: [Before committing](../before-committing/README.md)
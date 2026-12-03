# §10 Commenting (pp.24-25)

> Back to [Official reference](../README.md) · Previous: [§9](../s09-test-driven-development/README.md) · Next: [§11 Source code structure](../s11-source-code-structure/README.md)

**PDF pages:** 24-25 · **Changed in this edition:** none called out.

## 10.1 Only comment things that have business logic complexity (p.24)

🏢 "Comments are an apology, not a requirement. Good code mostly documents itself. Comment the why that the code cannot express: a business rule, a non-obvious decision, a workaround and its reason. Javadoc on public classes and methods describes the contract and is not covered by this rule."

BAD (p.24): comments that restate the code.

```java
// not compiled: PDF example (p.24)
class Checksum {
    static int of(String data) {
        // the hash
        int hash = 0;
        // loop through every character
        for (int i = 0; i < data.length(); i++) {
            // get the character
            char c = data.charAt(i);
            // make the hash
            hash = (hash << 5) - hash + c;
        }
        // return it
        return hash;
    }
}
```

GOOD (p.24): one comment that explains why.

```java
// not compiled: PDF example (p.24)
class Checksum {
    static int of(String data) {
        int hash = 0;
        for (int i = 0; i < data.length(); i++) {
            // same as hash * 31 + c, matching the partner system's checksum
            hash = (hash << 5) - hash + data.charAt(i);
        }
        return hash;
    }
}
```

## 10.2 Do not keep journal comments or commented-out code (pp.24-25)

🏢 "AmaliTech engineers use version control to track history. Dead code, commented-out code and journal comments are not accepted. Use git log to see the history."

BAD (p.24):

```java
// not compiled: PDF example (p.24)
/**
 * 2016-12-20: removed caching, did not understand it (rm)
 * 2016-10-01: improved with caching (jp)
 * 2016-02-03: removed type checking (li)
 */
class Combiner {
    int combine(int a, int b) {
        // return cache.computeIfAbsent(a, k -> a + b);
        return a + b;
    }
}
```

GOOD (p.25):

```java
// not compiled: PDF example (p.25)
class Combiner {
    int combine(int a, int b) {
        return a + b;
    }
}
```

## 10.3 Avoid positional markers (p.25)

🏢 "Banners and positional markers add noise. Let the method and variable names, with proper indentation and formatting, give the code its visual structure."

BAD:

```java
// not compiled: PDF example (p.25)
class Dashboard {
    ////////////////////////////////////////////////////////////
    // Model
    ////////////////////////////////////////////////////////////
    private final Map<String, String> model = Map.of("menu", "foo", "nav", "bar");

    ////////////////////////////////////////////////////////////
    // Actions
    ////////////////////////////////////////////////////////////
    void refresh() {
    }
}
```

GOOD:

```java
// not compiled: PDF example (p.25)
class Dashboard {
    private final Map<String, String> model = Map.of("menu", "foo", "nav", "bar");

    void refresh() {
    }
}
```

## Rules summary

| ID | Rule | Page |
|----|------|------|
| R10.1 | Comment only the "why" the code cannot express: a business rule, a non-obvious decision, a workaround and its reason. | p.24 |
| R10.1a | Javadoc on public classes and methods describes the contract and is not covered by R10.1. | p.24 |
| R10.2 | No journal comments (history lives in `git log`). | p.24 |
| R10.2a | No commented-out code and no dead code. | p.24 |
| R10.3 | No banners or positional markers. | p.25 |

Related: [§2.2 consistency](../s02-general-overview/README.md) says that if you depart from a project choice, "explain why in a comment" (p.5).

## Where this is explained in the repository

- [01 Clean code: comments](../../01-clean-code/comments/README.md)
- [07 Branch naming and commits](../../07-git-and-collaboration/branch-naming-commits/README.md) (history in Git, not in comments)
- [Before committing checklist](../../10-engineering-checklists/before-committing/README.md)

---

Back: [§9](../s09-test-driven-development/README.md) · Next: [§11 Source code structure](../s11-source-code-structure/README.md)
# Comments

> Back to [Clean Code](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## 1. Only comment things that have business logic complexity

- 🏢 **Official Amalitech (§10.1, p.24):** "Comments are an apology, not a requirement." Good code mostly documents itself.
- 🏢 **Official Amalitech (§10.1, p.24):** Comment the *why* that the code cannot express: a business rule, a non-obvious decision, a workaround and its reason.
- 🏢 **Official Amalitech (§10.1, p.24):** Javadoc on public classes and methods describes the contract and is **not** covered by this rule.
- 🏢 **Official Amalitech (§3.1, p.6):** If a name needs a comment, rename it instead.

```java
// BAD: every comment repeats the code
class ChecksumBad {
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

// GOOD: one comment, and it explains why
class ChecksumGood {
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

**What was wrong?** Seven comments restate what the code already says. They add noise and can fall out of date. **The improvement:** delete them all and keep the single comment that carries information the code cannot, the reason for the bit-shift form.

## 2. No journal comments or commented-out code

- 🏢 **Official Amalitech (§10.2, p.24):** Use version control to track history. Dead code, commented-out code and journal comments are not accepted. Use `git log` to see the history.

```java
// BAD
/**
 * 2016-12-20: removed caching, did not understand it (rm)
 * 2016-10-01: improved with caching (jp)
 */
class CombinerBad {
    int combine(int a, int b) {
        // return cache.computeIfAbsent(a, k -> a + b);
        return a + b;
    }
}

// GOOD (§10.2, p.25)
class CombinerGood {
    int combine(int a, int b) {
        return a + b;
    }
}
```

## 3. Avoid positional markers

- 🏢 **Official Amalitech (§10.3, p.25):** Banners and positional markers add noise. Let method and variable names, with proper indentation and formatting, give the code its visual structure.

```java
import java.util.Map;

// BAD
class DashboardBad {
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

// GOOD
class DashboardGood {
    private final Map<String, String> model = Map.of("menu", "foo", "nav", "bar");

    void refresh() {
    }
}
```

## 4. Comments that break vertical density

- 🏢 **Official Amalitech (§7.3, pp.17–18):** Lines that belong together should sit together. Comments that add nothing break the association. The official bad example puts a Javadoc block above each of two fields that only repeat the field name.

## When a comment *is* right

| Situation | Label | Why |
|-----------|-------|-----|
| A business rule that cannot be seen in code | 🏢 §10.1, p.24 | "Comment the why." |
| A workaround and the reason for it | 🏢 §10.1, p.24 | Same rule. |
| A departure from a project choice | 🏢 §2.2, p.5 | "If you must depart from the choice, explain why in a comment." |
| Javadoc on public classes and methods | 🏢 §10.1, p.24 | Contract documentation is exempt from the rule. |
| `TODO` with a ticket number | ✅ Industry best practice | Not in the PDF. Keeps follow-up work traceable. |
| Link to an RFC or ticket explaining a quirk | ✅ Industry best practice | Not in the PDF. A form of "the why". |

## Better than a comment: extract and name

✅ **Industry best practice** (the principle behind §3.1 and §4.2, applied to comments):

```java
class EligibilityBefore {
    boolean check(int age, boolean member, int years) {
        // senior discount: 60+ or member for 10+ years
        return age >= 60 || (member && years >= 10);
    }
}

class EligibilityAfter {
    private static final int SENIOR_AGE = 60;
    private static final int LOYALTY_YEARS = 10;

    boolean qualifiesForDiscount(int age, boolean member, int membershipYears) {
        return isSenior(age) || isLongTermMember(member, membershipYears);
    }

    private boolean isSenior(int age) {
        return age >= SENIOR_AGE;
    }

    private boolean isLongTermMember(boolean member, int years) {
        return member && years >= LOYALTY_YEARS;
    }
}
```

## Exercises

1. Take a file with many `//` comments. Delete each comment that restates the code. Which remain?
2. Find commented-out code in a repository you own. Delete it and confirm you can recover it with `git log -p`.
3. Write a Javadoc for a public method that states the contract (inputs, result, thrown exceptions) without repeating the code.
4. Explain, in one sentence each, why §10.1 exempts Javadoc.

---

Next: [Formatting](../formatting/README.md)

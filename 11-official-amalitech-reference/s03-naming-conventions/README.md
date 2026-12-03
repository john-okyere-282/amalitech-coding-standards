# §3 Naming Conventions (pp.6-7)

> Back to [Official reference](../README.md) · Previous: [§2](../s02-general-overview/README.md) · Next: [§4 Functions](../s04-functions/README.md)

**PDF pages:** 6-7 · **Changed in this edition:** none called out in this chapter. The general edition notes apply: Java examples, with Java keywords and types capitalised correctly, and the `m_` prefix removed from field names (p.3).

🏢 (p.6) "A naming convention is the agreed scheme for naming identifiers. AmaliTech engineers must follow the guidelines below."

## 3.1 Choose names that are descriptive and unambiguous (p.6)

🏢 "Do not use a comment to explain what a variable is for. If a name needs a comment, take the time to name it properly. Well-chosen names make it much easier for colleagues to understand what the system does and how to change it."

🏢 "Using comments to disguise unclear names is a common mistake. At AmaliTech, single letters such as x, y, a or b are not used as variable names unless there is a solid reason (see the loop-counter exception in the table in §3.5)."

BAD:

```java
// not compiled: PDF fragment (p.6)
String d = "Monday"; // first day
```

GOOD:

```java
// not compiled: PDF fragment (p.6)
String firstDayOfWeek = "Monday";
```

## 3.2 Make meaningful distinctions and avoid misinformation (p.6)

🏢 "Be careful with words that have a definite meaning. Do not call a group of accounts accountList unless it really is a List; the word suggests a type and can mislead. Even when it is a List, the plural is simpler."

BAD:

```java
// not compiled: PDF fragment (p.6)
List<User> userList = new ArrayList<>();
Set<User> userList2 = new HashSet<>();
```

GOOD:

```java
// not compiled: PDF fragment (p.6)
List<User> users = new ArrayList<>();
Set<User> activeUsers = new HashSet<>();
```

## 3.3 Use pronounceable names (p.6)

🏢 "If you cannot pronounce a name, you cannot discuss it without sounding silly."

BAD:

```java
// not compiled: PDF fragment (p.6)
LocalDate genymdhms = LocalDate.now();
```

GOOD:

```java
// not compiled: PDF fragment (p.6)
LocalDate generationDate = LocalDate.now();
```

## 3.4 Use searchable names: replace magic numbers with named constants (pp.6-7)

🏢 "Avoid magic numbers. Use searchable, named constants instead. Do not use single-letter names for constants: they cannot be found in a search."

BAD (p.6):

```java
// not compiled: PDF example (p.6)
class SessionTimer {
    boolean hasExpired(long idleMillis) {
        return idleMillis > 1_800_000; // what is 1800000?
    }
}
```

GOOD (p.7):

```java
// not compiled: PDF example (p.7)
class SessionTimer {
    private static final Duration SESSION_TIMEOUT = Duration.ofMinutes(30);

    boolean hasExpired(Duration idleTime) {
        return idleTime.compareTo(SESSION_TIMEOUT) > 0;
    }
}
```

🏢 (p.7) "SESSION_TIMEOUT can be used wherever it is needed, and if the timeout changes it changes in one place. The bad example leaves the reader asking what 1800000 means."

## 3.5 Avoid encodings and noise words (p.7)

🏢 "Noise words add no information to a name and should be removed. Common noise words are: a 'The' prefix, Info, Data, Variable, Object and Manager. A class called UserInfo is just User."

🏢 "Do not encode the type or scope in a name: no Hungarian notation (strName, iCount) and no member prefixes (m_name, _name). Modern IDEs show the type and scope."

BAD:

```java
// not compiled: PDF example (p.7)
class UserInfo {
    private String m_strName;
    private int m_iAge;
}
```

GOOD:

```java
// not compiled: PDF example (p.7)
class User {
    private String name;
    private int age;
}
```

🏢 **Note (p.7): One word per concept.** "Within a project, do not use fetch, retrieve and get for the same kind of operation in different classes. Choose one and use it everywhere, so the people who maintain the code, and the clients of your API, can find the method they need."

🏢 (p.7) "In addition to these principles, AmaliTech engineers follow the identifier rules below. A project team may agree additional naming rules for a project, provided they are consistent with these principles and applied consistently throughout the project."

### Identifier table (p.7)

| Identifier type | Rules for naming | Examples |
|-----------------|------------------|----------|
| **Packages** | All lower case, no underscores, starting with the reversed company domain. Consecutive words are simply joined. | `com.amalitech.booking`, `com.amalitech.booking.seating` |
| **Classes and interfaces** | Nouns or noun phrases in UpperCamelCase. Use whole words; avoid acronyms and abbreviations unless the abbreviation is far more widely used than the long form (Url, Html). Treat acronyms as words: `HttpClient`, not `HTTPClient`. | `class Invoice`, `class SeatMap`, `interface PaymentGateway` |
| **Methods** | Verbs or verb phrases in lowerCamelCase. | `reserve()`, `calculateTotal()`, `isAvailable()` |
| **Variables and parameters** | lowerCamelCase. Never start with an underscore or a dollar sign. Short but meaningful: the name should tell a casual reader what the variable is for. Single-letter names only for throwaway loop counters (`i`, `j`, `k`) and lambda parameters with an obvious meaning. | `int seatCount;`, `double screenWidth;`, `for (int i = 0; i < rows; i++)` |
| **Constants** (`static final`, deeply immutable) | UPPER_SNAKE_CASE. Digits are allowed, but not as the first character. | `static final int MAX_PARTICIPANTS = 10;` |
| **Type parameters** | A single capital letter, optionally followed by a digit. | `T`, `E`, `K`, `V`, `T2` |

## Rules summary

| ID | Rule | Page |
|----|------|------|
| R3.1 | Names are descriptive and unambiguous. Do not explain a variable with a comment; fix the name. | p.6 |
| R3.1a | No single-letter variable names (`x`, `y`, `a`, `b`) without a solid reason. Loop counters are the exception. | p.6, p.7 |
| R3.2 | Make meaningful distinctions. Do not use a type word (`accountList`) unless it is that type. Prefer the plural (`users`). | p.6 |
| R3.3 | Use pronounceable names. | p.6 |
| R3.4 | Replace magic numbers with searchable named constants. No single-letter constant names. | pp.6-7 |
| R3.5 | Remove noise words (`The`, `Info`, `Data`, `Variable`, `Object`, `Manager`). | p.7 |
| R3.5a | No Hungarian notation or member prefixes (`strName`, `iCount`, `m_name`, `_name`). | p.7 |
| R3.5b | One word per concept (`fetch`, `retrieve` and `get` must not mix). | p.7 |
| R3.T1 | Packages: lower case, no underscores, reversed company domain, words joined. | p.7 |
| R3.T2 | Classes and interfaces: UpperCamelCase nouns; whole words; acronyms treated as words. | p.7 |
| R3.T3 | Methods: lowerCamelCase verbs or verb phrases. | p.7 |
| R3.T4 | Variables and parameters: lowerCamelCase; never start with `_` or `$`; single letters only for loop counters and obvious lambda parameters. | p.7 |
| R3.T5 | Constants: UPPER_SNAKE_CASE; digits allowed but not first. | p.7 |
| R3.T6 | Type parameters: a single capital letter, optionally followed by a digit. | p.7 |
| R3.T7 | A project team may add naming rules, if consistent with these and applied consistently. | p.7 |

## Where this is explained in the repository

- [01 Clean code: naming](../../01-clean-code/naming/README.md)
- [04 Java standards: naming](../../04-java-coding-standards/naming/README.md)
- [09 Case: magic numbers](../../09-practical-code-reviews/03-magic-numbers/README.md)
- [04 Collections, streams, generics](../../04-java-coding-standards/collections-streams-generics/README.md) (type parameters)
- [04 Imports and packages](../../04-java-coding-standards/imports-packages/README.md) (package names)

---

Back: [§2](../s02-general-overview/README.md) · Next: [§4 Functions](../s04-functions/README.md)
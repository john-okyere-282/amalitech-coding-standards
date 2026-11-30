# Naming

> Back to [Clean Code](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

🏢 **Official Amalitech (§3, p.6):** A naming convention is the agreed scheme for naming identifiers. AmaliTech engineers must follow the guidelines below.

## 1. Choose descriptive, unambiguous names

- 🏢 **Official Amalitech (§3.1, p.6):** Do not use a comment to explain what a variable is for. If a name needs a comment, take the time to name it properly.
- 🏢 **Official Amalitech (§3.1, p.6):** Single letters such as `x`, `y`, `a` or `b` are not used as variable names unless there is a solid reason (see the loop-counter exception in the table in §3.5, p.7).

```java
// BAD
class DayBad {
    String d = "Monday"; // first day
}

// GOOD
class DayGood {
    String firstDayOfWeek = "Monday";
}
```

**What is wrong with the bad version?** The reader must read the comment to learn what `d` means, and every other use of `d` elsewhere in the file is still a mystery.

## 2. Make meaningful distinctions and avoid misinformation

- 🏢 **Official Amalitech (§3.2, p.6):** Be careful with words that have a definite meaning. Do not call a group of accounts `accountList` unless it really is a `List`. Even when it is a `List`, the plural is simpler.

```java
import java.util.*;

class UsersNaming {
    // BAD: "userList2" says nothing, and it is not even a List
    Set<String> userList2 = new HashSet<>();

    // GOOD
    List<String> users = new ArrayList<>();
    Set<String> activeUsers = new HashSet<>();
}
```

## 3. Use pronounceable names

- 🏢 **Official Amalitech (§3.3, p.6):** If you cannot pronounce a name, you cannot discuss it without sounding silly.

```java
import java.time.LocalDate;

class DateNaming {
    LocalDate genymdhms = LocalDate.now();      // BAD
    LocalDate generationDate = LocalDate.now(); // GOOD
}
```

## 4. Use searchable names: replace magic numbers

- 🏢 **Official Amalitech (§3.4, pp.6–7):** Avoid magic numbers. Use searchable, named constants. Do not use single-letter names for constants, because they cannot be found in a search.
- 🏢 **Official Amalitech (§3.4, p.7):** If the timeout changes, it changes in one place.

```java
import java.time.Duration;

class SessionTimer {
    private static final Duration SESSION_TIMEOUT = Duration.ofMinutes(30);

    boolean hasExpired(Duration idleTime) {
        return idleTime.compareTo(SESSION_TIMEOUT) > 0;
    }
}
```

## 5. Avoid encodings and noise words

- 🏢 **Official Amalitech (§3.5, p.7):** Noise words add no information and should be removed. Common noise words: a `The` prefix, `Info`, `Data`, `Variable`, `Object`, `Manager`. A class called `UserInfo` is just `User`.
- 🏢 **Official Amalitech (§3.5, p.7):** Do not encode type or scope in a name. No Hungarian notation (`strName`, `iCount`) and no member prefixes (`m_name`, `_name`). Modern IDEs show type and scope.
- 🏢 **Official Amalitech (§3.5, p.7), "One word per concept":** Do not use `fetch`, `retrieve` and `get` for the same kind of operation in different classes. Pick one and use it everywhere.

```java
// BAD
class UserInfo {
    private String m_strName;
    private int m_iAge;
}

// GOOD
class User {
    private String name;
    private int age;
}
```

## 6. Identifier rules (official table)

🏢 **Official Amalitech (§3.5, p.7)** gives the table below. A project team may add rules if they are consistent with these principles and applied consistently.

| Identifier | Official rule | Examples (from the PDF) |
|------------|---------------|-------------------------|
| Packages | All lower case, no underscores, starting with the reversed company domain. Consecutive words are joined. | `com.amalitech.booking`, `com.amalitech.booking.seating` |
| Classes and interfaces | Nouns or noun phrases in UpperCamelCase. Whole words; avoid abbreviations unless far more widely used than the long form (`Url`, `Html`). Treat acronyms as words: `HttpClient`, not `HTTPClient`. | `Invoice`, `SeatMap`, `PaymentGateway` |
| Methods | Verbs or verb phrases in lowerCamelCase. | `reserve()`, `calculateTotal()`, `isAvailable()` |
| Variables and parameters | lowerCamelCase. Never start with an underscore or dollar sign. Short but meaningful. Single-letter names only for throwaway loop counters (`i`, `j`, `k`) and lambda parameters with an obvious meaning. | `seatCount`, `screenWidth` |
| Constants (`static final`, deeply immutable) | UPPER_SNAKE_CASE. Digits allowed, but not as the first character. | `MAX_PARTICIPANTS` |
| Type parameters | A single capital letter, optionally followed by a digit. | `T`, `E`, `K`, `V`, `T2` |

## 7. Extra advice (not in the PDF)

- ✅ **Industry best practice:** Name booleans as questions (`isActive`, `hasPermission`). The PDF's method examples (`isAvailable()`) are consistent with this, but the rule itself is not stated.
- ✅ **Industry best practice:** Avoid names that differ only by a digit or one letter (`account1`, `account2`).
- ✅ **Industry best practice:** The length of a name should match the size of its scope. A loop counter can be `i`; a field used across a class needs a full name.
- ✅ **Industry best practice:** Use a domain term your business users also use (`Invoice`, not `BillingDocumentThing`).

## Practical example: renaming a small class

```java
import java.util.*;

// BEFORE
class DataManager {
    List<String> strList = new ArrayList<>();

    int calc(int x) {
        return x * 15 / 100;
    }
}

// AFTER
class Cart {
    private static final int SERVICE_CHARGE_PERCENT = 15;

    private final List<String> itemNames = new ArrayList<>();

    int serviceChargeFor(int subtotal) {
        return subtotal * SERVICE_CHARGE_PERCENT / 100;
    }
}
```

Which rules did the rewrite apply? `DataManager` loses the noise words (§3.5). `strList` loses its type encoding (§3.5, §3.2). `calc` becomes a verb phrase that says what it computes (§3.5 table). `15` becomes a searchable constant (§3.4). All of that is 🏢 official. Choosing the name `Cart` is ✅ our example, not a PDF rule.

## Exercises

1. Rewrite `int d; // elapsed time in days` and `boolean flag;` so no comment is needed.
2. Which of these break the §3.5 identifier table, and why? `com.AmaliTech.Booking`, `HTTPClient`, `maxParticipants` (as a `static final` constant), `_count`, `class InvoiceInfo`.
3. Search a project for `get`, `fetch` and `retrieve`. Do they mean different things? Apply the "one word per concept" note.
4. Replace every magic number in a method you wrote last month with a named constant.

---

Next: [Functions](../functions/README.md)

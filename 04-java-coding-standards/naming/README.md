# Java Naming

> Back to [Java standards](../README.md) · See also [Clean code: naming](../../01-clean-code/naming/README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

🏢 **Official Amalitech (§3.5, p.7):** AmaliTech engineers follow the identifier rules below. A project team may agree additional naming rules, provided they are consistent with the principles and applied consistently throughout the project.

## Identifier rules

| Identifier | Rule | Label |
|------------|------|-------|
| Package | all lower case, no underscores, reversed company domain, words joined: `com.amalitech.booking.seating` | 🏢 §3.5 p.7 |
| Class, interface | noun or noun phrase, UpperCamelCase, whole words, acronyms as words (`HttpClient`) | 🏢 §3.5 p.7 |
| Method | verb or verb phrase, lowerCamelCase: `reserve()`, `calculateTotal()`, `isAvailable()` | 🏢 §3.5 p.7 |
| Variable, parameter | lowerCamelCase, never starts with `_` or `$`; single letters only for throwaway loop counters (`i`, `j`, `k`) and lambda parameters with obvious meaning | 🏢 §3.5 p.7 |
| Constant (`static final`, deeply immutable) | `UPPER_SNAKE_CASE`; digits allowed but not first | 🏢 §3.5 p.7 |
| Type parameter | single capital letter, optionally followed by a digit: `T`, `E`, `K`, `V`, `T2` | 🏢 §3.5 p.7 |

```java
package com.amalitech.booking.seating;

import java.util.List;

class SeatMap {
    private static final int MAX_PARTICIPANTS = 10;

    private final List<String> reservedSeats;

    SeatMap(List<String> reservedSeats) {
        this.reservedSeats = List.copyOf(reservedSeats);
    }

    boolean isAvailable(String seat) {
        return !reservedSeats.contains(seat);
    }

    int seatCount() {
        return reservedSeats.size();
    }

    static int maxParticipants() {
        return MAX_PARTICIPANTS;
    }
}

interface PaymentGateway {
    void reserve(String seat);
}

class Pair<K, V> {
    private final K key;
    private final V value;

    Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }

    K key() {
        return key;
    }

    V value() {
        return value;
    }
}
```

## "Deeply immutable" constants

🏢 **Official Amalitech (§3.5, p.7):** `UPPER_SNAKE_CASE` is for constants that are `static final` **and deeply immutable**.

- ✅ **Industry best practice (and a consequence of the official wording):** `static final List<String> NAMES = new ArrayList<>()` is shallowly final only, so its contents can change. Do not give it constant naming. Use `List.of(...)` or `Collections.unmodifiableList(...)` if you want a constant list.

```java
import java.util.List;

class NamingConstants {
    static final List<String> DAYS = List.of("MON", "TUE", "WED"); // deeply immutable: constant style OK
    static final int MAX_RETRIES = 3;
    static final String DEFAULT_CURRENCY = "GHS";
}
```

## Acronyms and abbreviations

- 🏢 **Official Amalitech (§3.5, p.7):** Avoid acronyms and abbreviations unless the abbreviation is far more widely used than the long form (`Url`, `Html`). Treat acronyms as words: `HttpClient`, not `HTTPClient`.
- ✅ **Industry best practice:** The same rule applies in variables: `parseUrl`, `userId`, not `parseURL`, `userID`.

## Names the PDF specifically rules out

| Avoid | Why | Source |
|-------|-----|--------|
| `m_name`, `_name`, `strName`, `iCount` | encodes scope or type | 🏢 §3.5 p.7 |
| `UserInfo`, `DataManager`, `TheService` | noise words | 🏢 §3.5 p.7 |
| `accountList` for a `Set` | misinformation | 🏢 §3.2 p.6 |
| `genymdhms` | unpronounceable | 🏢 §3.3 p.6 |
| `1800000` inline | magic number | 🏢 §3.4 p.6–7 |
| `x`, `y`, `a`, `b` as variables | single letters need a solid reason | 🏢 §3.1 p.6 |
| `fetch` + `retrieve` + `get` for one concept | one word per concept | 🏢 §3.5 p.7 |

## Not in the PDF (✅ industry practice)

| Topic | Common convention |
|-------|-------------------|
| Test classes | `OrderServiceTest` (suffix `Test`) |
| Test methods | descriptive, no `test` prefix (see [testing naming](../../06-testing-standards/naming-aaa/README.md)) |
| Booleans | `is`, `has`, `can` prefixes |
| Enums | type in UpperCamelCase, values in `UPPER_SNAKE_CASE` |
| Exceptions | end with `Exception` (the PDF's own examples do: `InvalidCredentialsException`, `CancellationFailedException`) |
| Interfaces | no `I` prefix (the PDF's `PaymentGateway`, `RegistrationRule` have none) |
| Implementations | name by behaviour (`HttpInventoryRequester`), not `Impl` suffix |

## Exercises

1. Which of these break the §3.5 table? `com.AmaliTech.Booking`, `class HTTPServer`, `int _seatCount`, `static final int maxRetries = 3;`
2. Rename: `class DataManager`, `List<String> strList`, `boolean flag`, `int d`.
3. Is `static final List<String> ROLES = new ArrayList<>();` correctly named per §3.5? Why or why not?
4. Define one project-specific naming rule that is consistent with §3.5 and write it as the PDF requires: in the technical specification (§1, p.4).

---

Next: [Formatting, braces, indentation](../formatting-braces-indentation/README.md)

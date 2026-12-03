# Input Validation and SQL Injection

> Back to [Security and reliability](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

✅ **Industry best practice.** The PDF has no security chapter. The official rules that help here are noted where they apply: §6 error handling (pp.14-16), §8 objects and data structures (p.21, hide internal structure, records for data), and §3.4 (p.6, named constants for limits).

## The rule

✅ **Treat every value that crosses a trust boundary as hostile until validated.** Trust boundaries are HTTP requests, message queues, files, environment variables, database content written by other systems, and responses from other services.

Validate in this order:

1. **Presence and type**: is it there, is it the right shape?
2. **Size**: length, range, number of items.
3. **Format**: allowlist the characters or pattern you accept.
4. **Business rules**: does this value make sense (the end date is after the start date)?

✅ Prefer an **allowlist** (accept only what you expect) over a blocklist (reject known bad values). Blocklists always miss something.

## Validate at the edge, once, into a type

🏢 **Official (§8, p.21):** use records for plain data and hide internal structure. A record with a validating constructor means every `Registration` in the program is already valid.

```java
import java.util.regex.Pattern;

record Registration(String email, int age) {

    private static final int MINIMUM_AGE = 16;
    private static final int MAXIMUM_EMAIL_LENGTH = 254;
    private static final Pattern EMAIL = Pattern.compile("^[^@\\s]+@[^@\\s]+\\.[^@\\s]+$");

    Registration {
        if (email == null || email.length() > MAXIMUM_EMAIL_LENGTH
                || !EMAIL.matcher(email).matches()) {
            throw new IllegalArgumentException("A valid email address is required");
        }
        if (age < MINIMUM_AGE) {
            throw new IllegalArgumentException("Members must be at least " + MINIMUM_AGE);
        }
    }
}
```

- 🏢 The limits are named constants, not magic numbers (§3.4, p.6).
- ✅ The error message names the rule but does not echo the raw input back into an HTML page (see output encoding below).
- ✅ In a Spring or Jakarta application, express the same rules with Bean Validation annotations (`@NotBlank`, `@Size`, `@Email`) and trigger them with `@Valid`. The principle is the same: validate at the boundary, before business code runs.
- ✅ **Client-side validation is a convenience, not security.** Always validate on the server.

## SQL injection

### BAD: string concatenation

```java
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

class UserLookupBad {
    private final Connection connection;

    UserLookupBad(Connection connection) {
        this.connection = connection;
    }

    boolean exists(String email) throws SQLException {
        String sql = "SELECT 1 FROM users WHERE email = '" + email + "'";
        try (Statement statement = connection.createStatement();
             ResultSet rows = statement.executeQuery(sql)) {
            return rows.next();
        }
    }
}
```

#### What is wrong?

The email is pasted into the SQL text. If an attacker sends `' OR '1'='1`, the query becomes `... WHERE email = '' OR '1'='1'` and matches every row. Worse inputs can read other tables, change data or drop tables, depending on database permissions. The data and the command share one string, so the database cannot tell them apart.

### GOOD: PreparedStatement with parameters

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

class UserLookup {
    private static final String FIND_BY_EMAIL = "SELECT 1 FROM users WHERE email = ?";

    private final Connection connection;

    UserLookup(Connection connection) {
        this.connection = connection;
    }

    boolean exists(String email) throws SQLException {
        try (PreparedStatement statement = connection.prepareStatement(FIND_BY_EMAIL)) {
            statement.setString(1, email);
            try (ResultSet rows = statement.executeQuery()) {
                return rows.next();
            }
        }
    }
}
```

Why it works: the SQL text is sent first with a placeholder. The value is sent separately as data, so it can never become part of the command, whatever characters it contains.

Rules:

- ✅ **Never build SQL by concatenating or formatting user input**, including with `String.format`, `+` or `StringBuilder`.
- ✅ Use `PreparedStatement` (JDBC), named parameters (`JdbcTemplate`, JPA `@Param`), or a query builder that binds parameters.
- ✅ JPA/Hibernate: use `setParameter`, or Spring Data derived queries. Do not concatenate into JPQL or native queries either.
- ✅ Stored procedures are safe only if they do not concatenate SQL inside.
- ✅ Give the application's database user the minimum rights (no `DROP`, no schema changes). This limits the damage of any mistake.

### Things placeholders cannot do: table names, column names, sort order

Placeholders bind **values**, not identifiers. For a dynamic `ORDER BY`, map the input to a fixed allowlist:

```java
import java.util.Map;

class UserSort {
    private static final Map<String, String> ALLOWED_COLUMNS = Map.of(
            "name", "last_name",
            "joined", "created_at");

    private static final String DEFAULT_COLUMN = "last_name";

    String orderByClause(String requestedSort, boolean descending) {
        String column = ALLOWED_COLUMNS.getOrDefault(requestedSort, DEFAULT_COLUMN);
        return " ORDER BY " + column + (descending ? " DESC" : " ASC");
    }
}
```

The caller never supplies SQL text. Only keys from the map are accepted, and the value that lands in the query is one of our own constants.

> Note on style: `descending` here is a boolean flag. 🏢 §4.5 (p.11) says to avoid flag arguments. For a real class, expose two methods, or pass a `SortDirection` enum. The shape above is kept short for the injection point.

## Other injection and input hazards

| Hazard | What happens | Defence |
|--------|--------------|---------|
| **Path traversal** | `../../etc/passwd` escapes the upload folder | Resolve and check the path stays under the base folder (below) |
| **Cross-site scripting (XSS)** | User text containing `<script>` is rendered in a page | Encode output for its context (HTML, attribute, JavaScript). Use a template engine that escapes by default |
| **Command injection** | `Runtime.exec("convert " + name)` runs extra commands | Avoid shelling out. If you must, use `ProcessBuilder` with an argument list and an allowlist |
| **Deserialisation** | Untrusted bytes create arbitrary objects | Do not use Java native serialisation on untrusted data. Use JSON with a fixed target type |
| **Mass assignment** | Request body sets fields such as `admin` | Bind to a dedicated request record, not to the entity |
| **Log injection** | Newlines in input forge log lines | Strip or encode line breaks before logging; see [logging](../passwords-secrets-logging/README.md#logging-safely) |
| **Denial of service by input** | Huge bodies, deep JSON, catastrophic regex | Limit request size, collection sizes, and use simple regexes |

### Path traversal example

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

class UploadReader {
    private final Path baseFolder;

    UploadReader(Path baseFolder) {
        this.baseFolder = baseFolder.toAbsolutePath().normalize();
    }

    byte[] read(String fileName) throws IOException {
        Path requested = baseFolder.resolve(fileName).normalize();
        if (!requested.startsWith(baseFolder)) {
            throw new IllegalArgumentException("File name is not allowed");
        }
        return Files.readAllBytes(requested);
    }
}
```

`normalize()` collapses `..` segments. `startsWith(baseFolder)` then proves the final path is still inside the base folder.

## Validation failure handling

- 🏢 **Official (§6.1, p.14):** do not ignore failures. Reject invalid input explicitly with an exception or a result; do not silently "fix" it and carry on.
- 🏢 **Official (§6.3, p.15):** when you wrap an exception, keep the cause and add context.
- ✅ Return a client error (HTTP 400) with a short, safe message. Do not return stack traces. See [Errors, dependencies, reliability, performance](../errors-dependencies-reliability-performance/README.md).
- ✅ Write tests for invalid input: nulls, empty strings, very long values, Unicode, quotes, and the classic `' OR '1'='1`. 🏢 §9 (p.22) requires tests with assertions that would fail if the behaviour were wrong.

```java
// not compiled: uses the Registration record from the block above
class RegistrationChecks {
    static void run() {
        boolean rejected = false;
        try {
            new Registration("not-an-email", 20);
        } catch (IllegalArgumentException expected) {
            rejected = true;
        }
        if (!rejected) {
            throw new AssertionError("Invalid email must be rejected");
        }
    }
}
```

(In a real project this is a JUnit test using `assertThrows`; see [06 Testing standards](../../06-testing-standards/README.md).)

## Common mistakes

- ✅ Validating only in the browser.
- ✅ "Escaping quotes by hand" instead of using parameters.
- ✅ Using a blocklist such as "reject `DROP`".
- ✅ Validating after the value was already used.
- ✅ Trusting data because it came from your own database (it may have been stored unsafely earlier).
- ✅ Returning the raw exception message from the database to the client.

## Exercises

1. Find one place in your code where SQL is built with `+`. Rewrite it with `PreparedStatement`.
2. Add a `phoneNumber` field to `Registration` with an allowlist pattern and a named length constant.
3. Why can you not use a `?` placeholder for a column name? How do you handle sorting safely?
4. Write the test inputs you would use to try to break `UploadReader`.

---

Next: [Passwords, secrets, logging](../passwords-secrets-logging/README.md)

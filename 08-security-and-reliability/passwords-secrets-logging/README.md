# Passwords, Secrets and Logging

> Back to [Security and reliability](../README.md) Â· Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

âœ… **Industry best practice.** The PDF has no rules on passwords, secrets or logging. It uses a password check as an example of a hidden side effect (Â§4.4, p.10) and a password change as an example of a long method (Â§4.1, pp.8-9). It also treats "log and carry on" as a bad pattern (Â§6.1, p.14). Those points are linked below. Everything else here is not from the PDF.

## Passwords

### The rules

- âœ… **Never store a password.** Store a salted hash made with a slow, purpose-built algorithm.
- âœ… Use **Argon2id**, **bcrypt** or **scrypt**. **PBKDF2** with a high iteration count is acceptable where those are unavailable, and it ships with the JDK.
- âœ… Never use MD5, SHA-1 or a plain SHA-256 for passwords. They are fast, which helps attackers.
- âœ… Use a unique random **salt** per password. Store it next to the hash.
- âœ… Compare hashes in **constant time**, so response timing leaks nothing.
- âœ… Never email a password. Send a reset link with a single-use, expiring token.
- âœ… Give the same error for "unknown user" and "wrong password".

In a Spring application, use `PasswordEncoder` (`BCryptPasswordEncoder` or `Argon2PasswordEncoder`) instead of writing your own. The example below uses only the JDK to show the idea.

```java
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.security.SecureRandom;
import java.security.spec.InvalidKeySpecException;
import java.security.spec.KeySpec;
import java.util.Base64;
import javax.crypto.SecretKeyFactory;
import javax.crypto.spec.PBEKeySpec;

class PasswordHasher {
    private static final int SALT_BYTES = 16;
    private static final int HASH_BITS = 256;
    private static final int ITERATIONS = 310_000;
    private static final String ALGORITHM = "PBKDF2WithHmacSHA256";

    private final SecureRandom random = new SecureRandom();

    String hash(char[] password) {
        byte[] salt = new byte[SALT_BYTES];
        random.nextBytes(salt);
        byte[] hash = derive(password, salt);
        return Base64.getEncoder().encodeToString(salt) + ":"
                + Base64.getEncoder().encodeToString(hash);
    }

    boolean matches(char[] password, String stored) {
        String[] parts = stored.split(":");
        byte[] salt = Base64.getDecoder().decode(parts[0]);
        byte[] expected = Base64.getDecoder().decode(parts[1]);
        return MessageDigest.isEqual(expected, derive(password, salt));
    }

    private byte[] derive(char[] password, byte[] salt) {
        try {
            KeySpec spec = new PBEKeySpec(password, salt, ITERATIONS, HASH_BITS);
            return SecretKeyFactory.getInstance(ALGORITHM).generateSecret(spec).getEncoded();
        } catch (NoSuchAlgorithmException | InvalidKeySpecException e) {
            throw new IllegalStateException("Could not hash password", e);
        }
    }
}
```

Points tied to official rules:

- ðŸ¢ **Â§3.4, p.6:** `SALT_BYTES`, `HASH_BITS` and `ITERATIONS` are named constants, not magic numbers.
- ðŸ¢ **Â§6.3, p.15:** the checked exceptions are rethrown with context and the cause. They are not swallowed and not replaced by `RuntimeException("Error")`.
- âœ… Passwords are `char[]`, not `String`, so the caller can clear the array after use. (Frameworks often hand you a `String`; do not keep it longer than needed.)
- âœ… Re-check the iteration count against current OWASP guidance every year or so.

### Do not hide side effects in a password check

ðŸ¢ **Official (Â§4.4, p.10):** the PDF's bad example is a `checkPassword` method that also calls `Session.initialize()`. Checking a password and starting a session are two actions. Keep them separate, and let the caller decide. A related official example (Â§4.1, pp.8-9) splits a long `changePassword` method into small methods, including `storeNewPassword` and `sendPasswordChangedEmails`.

## Secrets

A **secret** is anything that grants access: passwords, API keys, tokens, private keys, database connection strings with credentials, signing keys.

### The rules

- âœ… **Never put a secret in source code**, a properties file in the repository, a Docker image layer, a log, or a ticket.
- âœ… Load secrets from the environment, a secrets manager (AWS Secrets Manager, Azure Key Vault, HashiCorp Vault) or your platform's secret store (Kubernetes secrets).
- âœ… Use a different secret for each environment. A leaked development key must not open production.
- âœ… Give each secret the least privilege it needs.
- âœ… **Rotate** secrets on a schedule and immediately after any suspected leak.
- âœ… Add `.env` and local key files to `.gitignore`. Run a secret scanner (gitleaks, GitHub secret scanning) in CI and as a pre-commit hook.
- âœ… **If a secret reaches Git, it is compromised.** Rotate it first. Removing it from history is a second step.

### BAD: secret in code

```java
class PaymentClientBad {
    private static final String API_KEY = "hard-coded-api-key-value";   // in Git forever

    String authorizationHeader() {
        return "Bearer " + API_KEY;
    }
}
```

#### What is wrong?

Anyone with repository access, including every past contributor and every fork, has the production key. It cannot be changed without a new release. A magic string (ðŸ¢ Â§3.4, p.6) also hides what the value means.

### GOOD: read from the environment, fail fast

```java
class PaymentClient {
    private static final String API_KEY_VARIABLE = "PAYMENT_API_KEY";

    private final String apiKey;

    PaymentClient(String apiKey) {
        if (apiKey == null || apiKey.isBlank()) {
            throw new IllegalStateException(API_KEY_VARIABLE + " is not set");
        }
        this.apiKey = apiKey;
    }

    static PaymentClient fromEnvironment() {
        return new PaymentClient(System.getenv(API_KEY_VARIABLE));
    }

    String authorizationHeader() {
        return "Bearer " + apiKey;
    }

    @Override
    public String toString() {
        return "PaymentClient[apiKey=****]";
    }
}
```

- âœ… The secret enters through the constructor, which keeps the class testable (ðŸ¢ DIP Â§12.5, p.31: dependencies passed in; and Â§8, p.21: prefer instance methods so behaviour can be replaced and tested).
- âœ… The application refuses to start without the secret. A startup failure is cheaper than a failure in production traffic.
- âœ… `toString` masks the secret, so it cannot leak through a log line. Note that a Java `record` would print every component. Do not store secrets in plain records without overriding `toString`.

## Logging safely

### What the PDF says

- ðŸ¢ **Â§6.1, p.14:** "Logging it and carrying on is not much better [than ignoring it]: the log line is easily lost, and the program continues as if the operation had succeeded."
- ðŸ¢ Â§6.3, p.15: keep the original exception as the cause.

Logging does not replace handling. For the full official error rules see [04 Exception handling and logging](../../04-java-coding-standards/exception-handling-logging/README.md) and [section 11, Â§6](../../11-official-amalitech-reference/s06-error-handling/README.md).

### What to never log

| Never log | Why |
|-----------|-----|
| Passwords, password hashes, reset tokens | Logs are widely readable and kept for months |
| API keys, session ids, JWTs, private keys | Anyone with log access can impersonate |
| Full card numbers, CVV, national id numbers | Legal and compliance exposure |
| Full personal data (health, address) | Privacy law; log an id instead |
| Raw request bodies of login or payment calls | Contain all of the above |

### Rules

- âœ… Use a logging facade (SLF4J) with parameterised messages: `log.info("Booking {} cancelled", bookingId)`.
- âœ… Log identifiers, not whole objects, so a `toString` change cannot expose a field.
- âœ… **Mask** sensitive values (`****1234`) and override `toString` on types that hold secrets.
- âœ… **Prevent log injection:** user input containing `\n` can forge entries. Strip line breaks from untrusted values before logging them.
- âœ… Log security events: failed logins, permission denials, password changes. Include who, what, when and where from; never the secret.
- âœ… Log an exception once, where it is handled, and pass the exception object so the stack trace is kept.
- âœ… Protect log storage with access control and retention limits.

```java
class LogSanitizer {
    private static final int MAXIMUM_LENGTH = 200;

    static String forLog(String untrusted) {
        if (untrusted == null) {
            return "null";
        }
        String singleLine = untrusted.replace('\n', '_').replace('\r', '_');
        return singleLine.length() > MAXIMUM_LENGTH
                ? singleLine.substring(0, MAXIMUM_LENGTH) + "..."
                : singleLine;
    }

    static String maskCardNumber(String cardNumber) {
        if (cardNumber == null || cardNumber.length() < 4) {
            return "****";
        }
        return "****" + cardNumber.substring(cardNumber.length() - 4);
    }
}
```

### BAD and GOOD log lines

```java
// not compiled: uses LogSanitizer from the block above
class LoginAudit {
    // BAD: logs the secret and the full user object
    String badMessage(String user, String password) {
        return "Login failed for " + user + " with password " + password;
    }

    // GOOD: identifier and reason only; the caller passes the exception separately
    String goodMessage(String userId) {
        return "Login failed for user " + LogSanitizer.forLog(userId);
    }
}
```

## Common mistakes

- âœ… Hashing passwords with plain SHA-256 or MD5.
- âœ… A "temporary" key committed to the repository.
- âœ… Logging request headers (they include `Authorization`).
- âœ… Logging in a `catch` block and then continuing (ðŸ¢ Â§6.1, p.14).
- âœ… Using `Random` instead of `SecureRandom` for tokens, salts and ids that must be unguessable.
- âœ… Different error messages for "no such user" and "wrong password".

## Exercises

1. Search your project for `password`, `secret`, `apikey` and `token` in source and config. What did you find?
2. Add a `needsRehash` method to `PasswordHasher` that returns true when the stored hash used fewer iterations than the current constant. What must the stored format contain for that to work?
3. Override `toString` on a record that holds a token so that it prints `****`.
4. Rewrite a log line in your code so that it contains an id, not the object.

---

Back: [Input validation and SQL injection](../input-validation-sql-injection/README.md) Â· Next: [Errors, dependencies, reliability, performance](../errors-dependencies-reliability-performance/README.md)

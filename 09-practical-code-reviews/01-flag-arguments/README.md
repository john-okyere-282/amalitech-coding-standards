# Review Case 1: Flag Arguments

> Back to [Practical code reviews](../README.md) · Next: [Swallowed exceptions](../02-swallowed-exceptions/README.md)

| | |
|---|---|
| **Official rules** | 🏢 §4.5 Avoid flag arguments (p.11) · 🏢 §4.2 A function should do one thing (p.9) · 🏢 §12.1 SRP (p.28) · 🏢 §8 "Prefer several methods to one method that is told, through a parameter, which behaviour to select" (p.21) |
| **Smell** | Boolean parameter that switches behaviour |
| **Difficulty** | Easy |

## The code under review

The bad example is the PDF's own (§4.5, p.11), made self-contained.

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

class ReportWriter {
    Path createFile(String name, boolean temporary) throws IOException {
        if (temporary) {
            return Files.createFile(Path.of("temp", name));
        }
        return Files.createFile(Path.of(name));
    }
}

class ReportJob {
    void run(ReportWriter writer) throws IOException {
        writer.createFile("summary.txt", false);
        writer.createFile("scratch.txt", true);
    }
}
```

## What is wrong?

1. **The method does two things.** One branch makes a permanent file, the other a file in a `temp` folder. The flag chooses which.
2. **The call site is unreadable.** `createFile("scratch.txt", true)` forces the reader to open the method to learn what `true` means.
3. **Behaviour grows by adding more flags.** The next request ("also make it read-only") adds `boolean readOnly`, and now there are four combinations to test.
4. **The method name lies.** `createFile` does not say that it sometimes writes to another folder.

## Principle violated

- 🏢 **§4.5, p.11:** "A flag argument is a boolean parameter that makes a method do one of two different things. It contradicts the single-responsibility principle: split the method into two that the caller can choose between."
- 🏢 **§4.2, p.9:** "A method should do one thing, and its name should say what that thing is."
- 🏢 **§8, p.21:** prefer several methods to one told which behaviour to select.

## Why it is a problem

| Problem | Effect |
|---------|--------|
| Unclear call sites | Readers and reviewers misread `true` and `false`, and swap them by mistake |
| Hidden branching | Every caller depends on both branches, even if it uses one |
| Test combinations double with each flag | Hard to reach the 100% statement and branch coverage required by 🏢 §9 (p.22) with clear tests |
| Hard to extend | New variants mean editing a method everyone uses |

## How to fix it

1. Name each behaviour: "create a file" and "create a temporary file".
2. Make one method per behaviour.
3. Move the shared work into a private helper so nothing is duplicated (DRY, 🏢 §2.2, p.5).
4. Update every call site. The call now reads like a sentence.

## Improved implementation

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

class ReportWriter {
    private static final String TEMPORARY_FOLDER = "temp";

    Path createFile(String name) throws IOException {
        return Files.createFile(Path.of(name));
    }

    Path createTemporaryFile(String name) throws IOException {
        return Files.createFile(Path.of(TEMPORARY_FOLDER, name));
    }
}

class ReportJob {
    void run(ReportWriter writer) throws IOException {
        writer.createFile("summary.txt");
        writer.createTemporaryFile("scratch.txt");
    }
}
```

What improved:

- Each method does one thing and says so (🏢 §4.2).
- The call site needs no explanation (🏢 §4.5).
- The `"temp"` literal is now a named constant (🏢 §3.4, p.6).
- Adding "read-only file" means adding a method, not another flag.

## Sample review comment

> **blocking.** `createFile(name, temporary)` is a flag argument (§4.5, p.11). The call `createFile("scratch.txt", true)` cannot be understood without opening the method. Please split into `createFile(name)` and `createTemporaryFile(name)` and keep the shared part in a private method.

## What if the flag is not about behaviour?

Not every boolean is a flag argument. A setter such as `setEnabled(boolean enabled)` stores a value and does not choose between two code paths. The smell is a boolean that makes the method **branch into different jobs**. When there are more than two options, use an `enum` or separate methods, never several booleans.

## Try it yourself

1. Find a method in your code with a `boolean` parameter. Does it branch on it at the top of the method? If so, split it.
2. Rewrite `void send(String message, boolean urgent)` as two methods.
3. Why does a flag argument make 100% branch coverage (🏢 §9, p.22) harder to reach with readable tests?

---

Next: [Swallowed exceptions](../02-swallowed-exceptions/README.md)

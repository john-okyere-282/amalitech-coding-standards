# 04 — Java Coding Standards

> Companion notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

This section collects the Java-specific rules in one place. The PDF is a Java edition (all examples are Java 21, §1, p.4; p.3), so many chapters are mostly official. Where the PDF is silent, the page says so and labels the advice ✅ industry best practice.

## Chapters

| Chapter | Mostly official? | Main official source |
|---------|------------------|----------------------|
| [Naming](./naming/README.md) | Yes | §3, pp.6–7 |
| [Formatting, braces, indentation](./formatting-braces-indentation/README.md) | Yes | §7 pp.17–20; §11.1 p.26 |
| [Imports and packages](./imports-packages/README.md) | Partly | §3.5 p.7; §11.1 p.26 |
| [Access modifiers](./access-modifiers/README.md) | Partly | §8 p.21 |
| [Exception handling and logging](./exception-handling-logging/README.md) | Exceptions yes; logging mostly no | §6 pp.14–16 |
| [Collections, streams, generics](./collections-streams-generics/README.md) | Partly (examples) | §3.2 p.6; §3.5 p.7; §4.2 p.9; §12.2 p.29 |
| [Null handling and immutability](./null-handling-immutability/README.md) | Partly | §5.3 p.13; §8 p.21; §12.2 p.29 |
| [Method design](./method-design/README.md) | Yes | §4, pp.8–11 |

Concurrency (§5, pp.12–13) is covered in [this index below](#concurrency-summary-official-5-pp1213) because it has no separate chapter.

## The Google Java Style Guide link

🏢 **Official Amalitech (§11.1, p.26):** The 2022 standard did not cover Java-specific file rules. In this edition AmaliTech adopts the **Google Java Style Guide** for packages, imports, braces and line length. The PDF marks this as "Changed in this edition" and still awaiting sign-off by the standard's owner (p.3).

🏢 **Official Amalitech (§7.8, p.20):** Where the team has no indentation agreement, follow the Google Java Style Guide (two spaces per level).

✅ **Industry best practice:** The guide is public: <https://google.github.io/styleguide/javaguide.html>. This repository does not copy it. Read it for details the PDF does not restate (for example Javadoc layout and switch formatting).

## Concurrency summary (official §5, pp.12–13)

🏢 **Official Amalitech (§5, p.12):** "Changed in this edition: the 2022 section covered JavaScript promises; the guidance below is for Java."

| Rule | Source | Summary |
|------|--------|---------|
| Use an executor, not raw threads | 🏢 §5.1, p.12 | Submit tasks to an `ExecutorService` and close it. On Java 21, virtual threads make an executor per task cheap for I/O-bound work. |
| Compose async work, and do not lose its failures | 🏢 §5.2, p.12 | Compose with `CompletableFuture`. Say what happens when a step fails. Return the future so the caller can wait and react. |
| Share as little mutable state as possible | 🏢 §5.3, p.13 | Prefer immutable objects (records, `final` fields). Use `java.util.concurrent` types (`ConcurrentHashMap`, `AtomicInteger`) rather than your own locking. |

```java
import java.nio.file.Path;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

class ThumbnailJob {
    void process(List<Path> images) {
        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            images.forEach(image -> executor.submit(() -> create(image)));
        }
    }

    private void create(Path image) {
        System.out.println("Thumbnail for " + image);
    }
}
```

The shape above is the official good example (§5.1, p.12) with a local `create` method standing in for `Thumbnails.create`.

## Quick reference: top Java rules

| Rule | Label |
|------|-------|
| Methods rarely longer than 20 lines | 🏢 §4.1 p.8 |
| One top-level class per file | 🏢 §11.1 p.26 |
| No wildcard imports | 🏢 §11.1 p.26 |
| Always use braces | 🏢 §11.1 p.26 |
| 100-character column limit | 🏢 §11.1 p.26 |
| One variable per declaration | 🏢 §11.1 p.26 |
| Constants in `UPPER_SNAKE_CASE` | 🏢 §3.5 p.7 |
| Never ignore a caught exception | 🏢 §6.1 p.14 |
| Keep the original exception as the cause | 🏢 §6.3 p.15 |
| Records for plain data | 🏢 §8 p.21 |
| Instance methods over static methods | 🏢 §8 p.21 |
| `final` on fields that should not change | ✅ industry (PDF examples use it) |
| Use `Optional` as a return type, not a field | ✅ industry |

Back: [03 Core principles](../03-core-engineering-principles/README.md) · Next: [05 Software architecture](../05-software-architecture/README.md)

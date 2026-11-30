# Collections, Streams and Generics

> Back to [Java standards](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## What the PDF says

The PDF has no chapter on collections, streams or generics. It uses them in examples that carry rules:

| Where | What it shows | Label |
|-------|---------------|-------|
| §3.2, p.6 | `List<User> users` and `Set<User> activeUsers`. Name the variable after what it holds. Do not call a `Set` `userList2`. | 🏢 |
| §3.5, p.7 | Type parameters are a single capital letter, optionally followed by a digit: `T`, `E`, `K`, `V`, `T2`. | 🏢 |
| §4.2, p.9 | `subscribers.stream().filter(this::isActive).forEach(mailer::send)` as the clean form. | 🏢 |
| §12.2, p.29 | `List.copyOf(rules)` in a constructor, and a stream pipeline with `map`, `flatMap(Optional::stream)` and `toList()`. | 🏢 |
| §5.3, p.13 | Use `java.util.concurrent` types (`ConcurrentHashMap`, `AtomicInteger`) for shared state. | 🏢 |

Everything else on this page is ✅ **Industry best practice**.

## Collections

### Name by content (🏢 §3.2)

```java
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class CollectionNames {
    // BAD: names suggest a type, and the second is not even a List
    List<String> userList = new ArrayList<>();
    Set<String> userList2 = new HashSet<>();

    // GOOD
    List<String> users = new ArrayList<>();
    Set<String> activeUsers = new HashSet<>();
}
```

### Program to the interface (✅ industry)

```java
import java.util.ArrayList;
import java.util.List;

class Roster {
    // declare the interface type, create the implementation
    private final List<String> members = new ArrayList<>();

    // accept the narrowest interface you need
    int countLongNames(List<String> names) {
        int count = 0;
        for (String name : names) {
            if (name.length() > 10) {
                count++;
            }
        }
        return count;
    }
}
```

🏢 This also lines up with §12.5 (p.31): depend on abstractions, not on concrete classes.

### Return immutable or copied collections (✅ industry; 🏢 `List.copyOf` appears in §12.2)

```java
import java.util.ArrayList;
import java.util.List;

class Playlist {
    private final List<String> tracks = new ArrayList<>();

    void add(String track) {
        tracks.add(track);
    }

    List<String> tracks() {
        return List.copyOf(tracks);
    }
}
```

### Empty, not null (✅ industry)

Return an empty collection instead of `null`, so callers do not need a null check. See [null handling](../null-handling-immutability/README.md).

## Streams

- 🏢 **§4.2, p.9:** the official good example uses `filter` and `forEach` with method references and a private helper.
- 🏢 **§12.2, p.29:** `map`, `flatMap(Optional::stream)`, `toList()`.
- ✅ **Industry best practice:** Streams are good for transforming and filtering. Use a plain `for` loop when you need mutation, early exit with complex state, or checked exceptions.
- ✅ Keep pipelines short. Extract a lambda body longer than one line into a named method (🏢 §3 on names, §4.2 on one thing).
- ✅ Avoid side effects inside `map` and `filter`. Do side effects in the terminal `forEach` or, better, collect first.

```java
import java.util.List;

record Product(String name, double price, boolean inStock) {}

class ProductQueries {
    // BAD: logic hidden inside a long lambda
    List<String> namesBad(List<Product> products) {
        return products.stream()
                .filter(p -> p.inStock() && p.price() > 10 && p.price() < 100 && !p.name().isBlank())
                .map(p -> p.name().trim().toUpperCase())
                .toList();
    }

    // GOOD: intent is named
    List<String> namesOfAffordableProducts(List<Product> products) {
        return products.stream()
                .filter(this::isAvailableAndAffordable)
                .map(this::displayName)
                .toList();
    }

    private boolean isAvailableAndAffordable(Product product) {
        return product.inStock()
                && product.price() > 10
                && product.price() < 100
                && !product.name().isBlank();
    }

    private String displayName(Product product) {
        return product.name().trim().toUpperCase();
    }
}
```

Note: the BAD version uses single-letter lambda parameters `p`. 🏢 The PDF allows single-letter names for "lambda parameters with an obvious meaning" (§3.5, p.7). Here the lambda body is too long for that to count.

## Generics

- 🏢 **§3.5, p.7:** type parameter names are `T`, `E`, `K`, `V`, `T2`.
- ✅ Common meaning: `T` type, `E` element, `K` key, `V` value.
- ✅ Do not use raw types (`List` without `<...>`). They disable compile-time checks.
- ✅ Prefer bounded wildcards for API parameters: `? extends T` when you only read, `? super T` when you only write (PECS: producer extends, consumer super).
- ✅ Do not put generics where a concrete type is clearer (🏢 KISS, §2.2, p.5).

```java
import java.util.ArrayList;
import java.util.List;

class Generics {
    // BAD: raw type
    @SuppressWarnings({"rawtypes", "unchecked"})
    void addBad(List list) {
        list.add(1);
        list.add("two"); // compiles, fails later
    }

    // GOOD: generic method, PECS
    static <T> void copy(List<? extends T> source, List<? super T> destination) {
        destination.addAll(source);
    }

    static <T extends Comparable<T>> T maxOf(List<T> items) {
        T best = items.get(0);
        for (T item : items) {
            if (item.compareTo(best) > 0) {
                best = item;
            }
        }
        return best;
    }

    public static void main(String[] args) {
        List<Number> numbers = new ArrayList<>();
        copy(List.of(1, 2, 3), numbers);
        System.out.println(numbers + " max=" + maxOf(List.of(3, 9, 4)));
    }
}
```

## Concurrent collections

- 🏢 **§5.3, p.13:** when state must be shared, use `ConcurrentHashMap` or `AtomicInteger` rather than writing your own locking.
- ✅ A plain `HashMap` or `ArrayList` is not thread-safe. Do not share them between threads without a safe wrapper.

```java
import java.util.concurrent.ConcurrentHashMap;

class WordCounts {
    private final ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();

    void record(String word) {
        counts.merge(word, 1, Integer::sum);
    }

    int countOf(String word) {
        return counts.getOrDefault(word, 0);
    }
}
```

## Exercises

1. Rename any variable ending in `List` or `Map` whose type does not match, or that is better named for its content.
2. Replace a loop that builds a list with a stream, then decide which version is more readable. (Remember: 🏢 prefer readability over conciseness, §2.2.)
3. Write `static <T> T firstOrDefault(List<T> items, T fallback)`.
4. Make a getter that returns a mutable internal list return a copy.

---

Next: [Null handling and immutability](../null-handling-immutability/README.md)

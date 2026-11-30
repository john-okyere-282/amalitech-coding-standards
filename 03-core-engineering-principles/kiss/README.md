# KISS — Keep It Simple

> Back to [Core principles](../README.md) · Notebook: [java-notebook](https://github.com/john-okyere-282/java-notebook)

## Official statement

🏢 **Official Amalitech (§2.2, p.5):** KISS: keep it simple. Avoid unnecessary complexity. Ask: "can this be written in a simpler way?"

Related official rules: 🏢 §4.2 (p.9) one thing per method; 🏢 §9 (p.22) "As part of our principle of simplicity, AmaliTech follows 'a single concept per test'."

## In simple English

Choose the simplest solution that works and that your team can read. Complexity is a cost you pay every time somebody reads the code.

## Why it matters

- ✅ **Industry best practice:** Simple code has fewer places for bugs to hide.
- ✅ **Industry best practice:** Simple code is quicker to review and to hand over.
- 🏢 **Official Amalitech (§2.1, p.5):** Clean code can be understood easily by everyone on the team.

## BAD

```java
import java.util.function.Function;

interface Greeting {
    String greet(String name);
}

class GreetingFactory {
    Function<String, Greeting> create(String prefix) {
        return suffix -> name -> prefix + " " + name + suffix;
    }
}

class GreeterBad {
    String hello(String name) {
        return new GreetingFactory().create("Hello").apply("!").greet(name);
    }
}
```

### What is wrong?

A factory returning a function returning a lambda to build a string. The reader needs to trace three layers for a task that is one line.

## GOOD

```java
class Greeter {
    String hello(String name) {
        return "Hello " + name + "!";
    }
}
```

### What improved?

Same result, one line, nothing to trace.

## KISS in the PDF's own examples

- 🏢 §4.1 (pp.8–9): the long `changePassword` is split into small named methods. Simpler to read, even though there are more methods.
- 🏢 §3.2 (p.6): "Even when it is a List, the plural is simpler." (`users`, not `userList`).
- 🏢 §12.5 (p.31): the DIP fix adds an interface. The PDF states the benefit: the dependency can be swapped, including for a fake in a test. (Whether that extra interface is worth it in a given case is ✅ our judgement.)

## KISS is not "fewer lines"

- 🏢 **Official Amalitech (§2.2, p.5):** "When working with others, prefer readability over conciseness." A short, clever one-liner can break KISS.
- ✅ **Industry best practice:** Count concepts the reader must hold in mind, not characters.

```java
import java.util.List;

class EvenCounterClever {
    // terse but cryptic
    long count(List<Integer> n) {
        return n.stream().filter(i -> (i & 1) == 0).count();
    }
}

class EvenCounter {
    long countEvenNumbers(List<Integer> numbers) {
        return numbers.stream().filter(number -> number % 2 == 0).count();
    }
}
```

## Practical example: do not build a framework to read one file

✅ **Industry best practice** (not from the PDF). A task "read a CSV of seats" does not need a plug-in architecture and an abstract factory. Start with a method that reads the file. Add structure when a second source really appears (see [YAGNI](../yagni/README.md)).

## Exercises

1. Find the most complex method you know. Ask the official question: "can this be written in a simpler way?" Rewrite it.
2. Replace a nested ternary with `if` statements or a small method.
3. A teammate proposes a generic `AbstractProcessorFactory` for one use case. Write your review comment citing §2.2.
4. List two cases where adding an interface made the design simpler, and one where it made it harder.

---

Next: [YAGNI](../yagni/README.md)

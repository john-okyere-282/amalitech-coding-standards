# §7 Formatting (pp.17-20)

> Back to [Official reference](../README.md) · Previous: [§6](../s06-error-handling/README.md) · Next: [§8 Objects and data structures](../s08-objects-and-data-structures/README.md)

**PDF pages:** 17-20 · **Changed in this edition:** none called out for §7 itself. The note in §7.8 refers to the Google Java Style Guide, which §11.1 adopts.

🏢 (p.17) "Formatting matters. Communication is the first job of a professional developer, and formatting is communication. AmaliTech developers are required to follow these formatting principles."

## 7.1 Vertical formatting (p.17)

🏢 "A source file should read like a newspaper article. Its name should be simple but tell you whether you are in the right place. The top of the file gives the high-level concepts; detail increases as you read down, until the lowest-level methods at the bottom."

## 7.2 Vertical openness between concepts (p.17)

🏢 "Code is read left to right and top to bottom. Each line is an expression or a statement, and each group of lines is a complete thought. Separate those thoughts with blank lines."

GOOD:

```java
// not compiled: PDF example (p.17), imports as shown in the PDF
package com.amalitech.cinema.pricing;

import java.math.BigDecimal;
import java.time.DayOfWeek;

public class TicketPricer {

    private static final BigDecimal WEEKEND_SURCHARGE = new BigDecimal("10.00");

    private final BigDecimal basePrice;

    public TicketPricer(BigDecimal basePrice) {
        this.basePrice = basePrice;
    }

    public BigDecimal priceFor(DayOfWeek day) {
        return isWeekend(day) ? basePrice.add(WEEKEND_SURCHARGE) : basePrice;
    }

    private boolean isWeekend(DayOfWeek day) {
        return day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY;
    }
}
```

## 7.3 Closely related lines should be vertically dense (pp.17-18)

🏢 "Lines that belong together should sit together. Comments that add nothing break the association."

BAD (p.18):

```java
// not compiled: PDF example (p.18)
class ReporterConfig {
    /**
     * The class name of the reporter listener
     */
    private String className;

    /**
     * The properties of the reporter listener
     */
    private List<Property> properties = new ArrayList<>();

    void addProperty(Property property) {
        properties.add(property);
    }
}
```

GOOD (p.18):

```java
// not compiled: PDF example (p.18)
class ReporterConfig {
    private String className;
    private List<Property> properties = new ArrayList<>();

    void addProperty(Property property) {
        properties.add(property);
    }
}
```

## 7.4 Vertical distance (p.18)

🏢 "Concepts that are closely related should be kept vertically close. Closely related concepts should not be split across files without a very good reason. Declare loop control variables in the loop statement, and local variables as close as possible to their first use."

## 7.5 Instance variables (p.18)

🏢 "Following Robert C. Martin, AmaliTech declares instance variables at the top of the class. The point is that everyone knows where to find them."

## 7.6 Dependent functions (pp.18-19)

🏢 "If one method calls another, keep them vertically close, with the caller above the callee where possible. The program then reads naturally from top to bottom, and readers can trust that a method's definition follows shortly after its first use."

GOOD (p.19):

```java
// not compiled: PDF example (p.19), PageStore, Request, Response and Page omitted
class PageResponder {
    private final PageStore pageStore;

    PageResponder(PageStore pageStore) {
        this.pageStore = pageStore;
    }

    Response respond(Request request) {
        String pageName = pageNameOrDefault(request, "FrontPage");
        Page page = pageStore.find(pageName);
        return page == null ? notFound(pageName) : render(page);
    }

    private String pageNameOrDefault(Request request, String defaultName) {
        String name = request.resource();
        return name == null || name.isBlank() ? defaultName : name;
    }

    private Response notFound(String pageName) {
        return Response.notFound("No page called " + pageName);
    }

    private Response render(Page page) {
        return Response.ok(page.toHtml());
    }
}
```

## 7.7 Horizontal openness and density (p.19)

🏢 "AmaliTech uses horizontal white space to associate things that are strongly related and to separate things that are more weakly related."

EXAMPLE:

```java
// not compiled: PDF example (p.19)
class LineStatistics {
    private int lineCount;
    private int totalChars;
    private int widestLine;

    void measureLine(String line) {
        lineCount++;
        int lineSize = line.length();
        totalChars += lineSize;
        recordWidestLine(lineSize);
    }

    private void recordWidestLine(int lineSize) {
        widestLine = Math.max(widestLine, lineSize);
    }
}
```

🏢 (p.19) "Assignment operators are surrounded by spaces to emphasise their two sides. There is no space between a method name and its opening parenthesis, because the method and its arguments belong together. Arguments are separated by a comma and a space to show they are separate."

## 7.8 Indentation (pp.19-20)

🏢 "A source file is a hierarchy: the file, the classes in it, the methods in each class, the blocks in each method. Indent each level so the hierarchy is visible:"

- Top-level declarations, such as most class declarations, are not indented.
- Members of a class are indented one level to the right of the class.
- Method bodies are indented one level to the right of the method declaration.
- Each block is indented one level to the right of the block that contains it.

🏢 **Note (p.20):** "Before a project starts, the team agrees the indentation width and enforces it with the IDE formatter. Where no agreement exists, follow the Google Java Style Guide (two spaces per level; this handbook's examples use four for print readability)."

BAD (p.20), everything on one line:

```java
// not compiled: PDF example (p.20), shown wrapped as in the PDF
public class CheckoutServer implements SocketServer { private final CheckoutContext context; 
public CheckoutServer(CheckoutContext context) { this.context = context; } public void 
serve(Socket socket) { serve(socket, 10_000); } public void serve(Socket socket, long 
timeoutMillis) { try { new RequestHandler(socket, context, timeoutMillis).start(); } catch 
(IOException e) { throw new UncheckedIOException(e); } } }
```

GOOD (p.20):

```java
// not compiled: PDF example (p.20), collaborators omitted
public class CheckoutServer implements SocketServer {
    private final CheckoutContext context;

    public CheckoutServer(CheckoutContext context) {
        this.context = context;
    }

    public void serve(Socket socket) {
        serve(socket, 10_000);
    }

    public void serve(Socket socket, long timeoutMillis) {
        try {
            new RequestHandler(socket, context, timeoutMillis).start();
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }
}
```

## Rules summary

| ID | Rule | Page |
|----|------|------|
| R7.1 | A source file reads like a newspaper article: simple name, high-level concepts first, detail below, lowest-level methods at the bottom. | p.17 |
| R7.2 | Separate concepts with blank lines. | p.17 |
| R7.3 | Closely related lines are vertically dense. Do not add comments that break the association. | pp.17-18 |
| R7.4 | Keep closely related concepts vertically close, and in the same file unless there is a very good reason. | p.18 |
| R7.4a | Declare loop variables in the loop statement and locals as close as possible to first use. | p.18 |
| R7.5 | Instance variables are declared at the top of the class. | p.18 |
| R7.6 | Dependent functions are vertically close, with the caller above the callee. | pp.18-19 |
| R7.7 | Use horizontal white space to associate strongly related things and separate weakly related ones. | p.19 |
| R7.7a | Spaces around assignment operators; no space between method name and `(`; comma followed by a space between arguments. | p.19 |
| R7.8 | Indent every level of the hierarchy so it is visible. | pp.19-20 |
| R7.8a | The team agrees indentation width before a project starts and enforces it with the IDE formatter. Default: Google Java Style Guide (two spaces). | p.20 |

## Where this is explained in the repository

- [01 Clean code: formatting](../../01-clean-code/formatting/README.md)
- [04 Java standards: formatting, braces, indentation](../../04-java-coding-standards/formatting-braces-indentation/README.md)
- For source file structure see [§11](../s11-source-code-structure/README.md)

---

Back: [§6](../s06-error-handling/README.md) · Next: [§8 Objects and data structures](../s08-objects-and-data-structures/README.md)
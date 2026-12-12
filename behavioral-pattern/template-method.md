# Template Method Design Pattern

**Short concept:** Defines an algorithm skeleton in a base class and lets subclasses customize selected steps.

## 1. Concept

Defines an algorithm skeleton in a base class and lets subclasses customize selected steps.

CSV and JSON imports share a read-parse-save workflow, but the reading and parsing steps differ. A base class controls the sequence while subclasses implement the variable steps.

## 2. Explanation

CSV and JSON imports share a read-parse-save workflow, but the reading and parsing steps differ. A base class controls the sequence while subclasses implement the variable steps.

### How does it work?

1. Identify the objects and responsibilities involved.
2. Define the abstraction or collaboration contract.
3. Implement the concrete participants and connect them.
4. Let the client use the abstraction instead of depending on implementation details.

### Concept diagram

![Template Method Design Pattern](../diagram-images/template-method.png)

## 3. Java Implementation

The following is one focused Java example demonstrating the pattern.

```java
abstract class DataImporter {
    public final void importData() {
        String raw = readData();
        String parsed = parseData(raw);
        saveData(parsed);
    }
    protected abstract String readData();
    protected abstract String parseData(String raw);
    protected void saveData(String data) { System.out.println("Saved: " + data); }
}
class CsvImporter extends DataImporter {
    protected String readData() { return "csv"; }
    protected String parseData(String raw) { return "CSV records"; }
}
class JsonImporter extends DataImporter {
    protected String readData() { return "json"; }
    protected String parseData(String raw) { return "JSON records"; }
}
public class Main {
    public static void main(String[] args) {
        new CsvImporter().importData();
        new JsonImporter().importData();
    }
}
```

**Expected output:**

```text
Saved: CSV records
Saved: JSON records
```

## 4. Advantages (Positive)

- Reuses invariant algorithm steps.
- Enforces a consistent execution sequence.
- Subclasses customize selected steps.

## 5. Disadvantages (Negative)

- Uses inheritance and can create rigid hierarchies.
- Base-class changes can affect subclasses.
- Less flexible than runtime composition.

## 6. Interview Questions and Trade-offs

### Q1. Template Method vs Strategy?

**Answer:** Template Method uses inheritance to vary steps in a fixed workflow. Strategy uses composition to replace an algorithm.

### Q2. Why final template method?

**Answer:** To prevent subclasses from changing the required sequence.

### Q3. What is a hook?

**Answer:** An optional overridable method with a default implementation.

### Q4. Main trade-off?

**Answer:** Consistent workflow and reuse versus inheritance coupling and less runtime flexibility.

## 7. Real-world use cases

Data import pipelines, report generation, and fixed processing workflows.

## 8. Interview Trade-off Summary

| Consideration | Guidance |
|---|---|
| When it fits | Defines an algorithm skeleton in a base class and lets subclasses customize selected steps. |
| Main benefit | Reuses invariant algorithm steps. |
| Main trade-off | Uses inheritance and can create rigid hierarchies. |

## 9. Key Takeaways

- Defines an algorithm skeleton in a base class and lets subclasses customize selected steps.
- Keep the pattern focused on its intended responsibility.
- Choose the simplest design that meets the requirement; patterns should reduce complexity, not add it.

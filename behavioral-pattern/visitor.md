# Visitor Design Pattern

**Short concept:** Adds new operations to an object structure without changing the element classes.

## 1. Concept

Adds new operations to an object structure without changing the element classes.

A cart contains books and electronics. A tax operation differs by item type. A visitor implements the operation for each element type, while elements accept the visitor.

## 2. Explanation

A cart contains books and electronics. A tax operation differs by item type. A visitor implements the operation for each element type, while elements accept the visitor.

### How does it work?

1. Identify the objects and responsibilities involved.
2. Define the abstraction or collaboration contract.
3. Implement the concrete participants and connect them.
4. Let the client use the abstraction instead of depending on implementation details.

### Concept diagram

![Visitor Design Pattern](../diagram-images/visitor.png)

## 3. Java Implementation

The following is one focused Java example demonstrating the pattern.

```java
interface Item { void accept(Visitor visitor); }
class Book implements Item {
    final double price;
    Book(double price) { this.price = price; }
    public void accept(Visitor v) { v.visit(this); }
}
class Electronics implements Item {
    final double price;
    Electronics(double price) { this.price = price; }
    public void accept(Visitor v) { v.visit(this); }
}
interface Visitor {
    void visit(Book book);
    void visit(Electronics electronics);
}
class TaxVisitor implements Visitor {
    public void visit(Book b) { System.out.println("Book tax: " + b.price * 0.05); }
    public void visit(Electronics e) { System.out.println("Electronics tax: " + e.price * 0.18); }
}
public class Main {
    public static void main(String[] args) {
        Item[] items = { new Book(100), new Electronics(100) };
        Visitor visitor = new TaxVisitor();
        for (Item item : items) item.accept(visitor);
    }
}
```

**Expected output:**

```text
Book tax: 5.0
Electronics tax: 18.0
```

## 4. Advantages (Positive)

- Adds operations without changing element classes.
- Keeps operation logic together.
- Useful for stable structures with many operations.

## 5. Disadvantages (Negative)

- Adding an element type requires updating every visitor.
- Visitors may need access to element internals.
- Not ideal when the element hierarchy changes frequently.

## 6. Interview Questions and Trade-offs

### Q1. What is double dispatch?

**Answer:** Behavior depends on concrete visitor and concrete element types; accept calls the matching overloaded visit method.

### Q2. Visitor vs Strategy?

**Answer:** Visitor adds operations across element types. Strategy swaps an algorithm behind a context.

### Q3. When is Visitor a good fit?

**Answer:** When the element hierarchy is stable but new operations are frequently added.

### Q4. Main trade-off?

**Answer:** Easy addition of operations versus costly changes for new element types.

## 7. Real-world use cases

Compiler operations, AST analysis, and reporting over stable object structures.

## 8. Interview Trade-off Summary

| Consideration | Guidance |
|---|---|
| When it fits | Adds new operations to an object structure without changing the element classes. |
| Main benefit | Adds operations without changing element classes. |
| Main trade-off | Adding an element type requires updating every visitor. |

## 9. Key Takeaways

- Adds new operations to an object structure without changing the element classes.
- Keep the pattern focused on its intended responsibility.
- Choose the simplest design that meets the requirement; patterns should reduce complexity, not add it.

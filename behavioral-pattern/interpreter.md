# Interpreter Design Pattern

**Short concept:** Defines a grammar and represents expressions as objects that can interpret themselves.

## 1. Concept

Defines a grammar and represents expressions as objects that can interpret themselves.

A tiny arithmetic language can represent numbers and addition as expression objects. An addition expression evaluates its child expressions and combines their values into an expression tree.

## 2. Explanation

A tiny arithmetic language can represent numbers and addition as expression objects. An addition expression evaluates its child expressions and combines their values into an expression tree.

### How does it work?

1. Identify the objects and responsibilities involved.
2. Define the abstraction or collaboration contract.
3. Implement the concrete participants and connect them.
4. Let the client use the abstraction instead of depending on implementation details.

### Concept diagram

![Interpreter Design Pattern](../diagram-images/interpreter.png)

## 3. Java Implementation

The following is one focused Java example demonstrating the pattern.

```java
interface Expression { int interpret(); }
class NumberExpression implements Expression {
    private final int value;
    NumberExpression(int value) { this.value = value; }
    public int interpret() { return value; }
}
class AddExpression implements Expression {
    private final Expression left, right;
    AddExpression(Expression left, Expression right) { this.left = left; this.right = right; }
    public int interpret() { return left.interpret() + right.interpret(); }
}
public class Main {
    public static void main(String[] args) {
        // Represents: 10 + (5 + 2)
        Expression expression = new AddExpression(
            new NumberExpression(10),
            new AddExpression(new NumberExpression(5), new NumberExpression(2))
        );
        System.out.println(expression.interpret());
    }
}
```

**Expected output:**

```text
17
```

## 4. Advantages (Positive)

- Represents grammar rules explicitly as objects.
- Simple grammars can be extended with new expressions.
- Expression trees are composable and testable.

## 5. Disadvantages (Negative)

- Class count grows as grammar expands.
- Complex grammars are difficult to model this way.
- A parser is still needed for real text input.

## 6. Interview Questions and Trade-offs

### Q1. Terminal vs non-terminal?

**Answer:** Terminal represents a basic grammar element such as a number. Non-terminal combines expressions, such as addition.

### Q2. Interpreter vs compiler?

**Answer:** An interpreter evaluates a representation. A compiler translates source into another representation or executable form.

### Q3. When avoid Interpreter?

**Answer:** For large grammars, use a dedicated parser or parser generator.

### Q4. Main trade-off?

**Answer:** Composable grammar representation versus class explosion and poor scalability for complex languages.

## 7. Real-world use cases

Simple query languages, rule expressions, and mathematical expression evaluation.

## 8. Interview Trade-off Summary

| Consideration | Guidance |
|---|---|
| When it fits | Defines a grammar and represents expressions as objects that can interpret themselves. |
| Main benefit | Represents grammar rules explicitly as objects. |
| Main trade-off | Class count grows as grammar expands. |

## 9. Key Takeaways

- Defines a grammar and represents expressions as objects that can interpret themselves.
- Keep the pattern focused on its intended responsibility.
- Choose the simplest design that meets the requirement; patterns should reduce complexity, not add it.

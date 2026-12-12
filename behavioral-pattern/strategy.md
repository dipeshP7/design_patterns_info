# Strategy Design Pattern

**Short concept:** Defines a family of algorithms, encapsulates each one, and makes them interchangeable at runtime.

## 1. Concept

Defines a family of algorithms, encapsulates each one, and makes them interchangeable at runtime.

Payment processing can use Credit Card or UPI. Each algorithm implements one contract, and a context delegates to the selected strategy instead of containing payment-specific conditionals.

## 2. Explanation

Payment processing can use Credit Card or UPI. Each algorithm implements one contract, and a context delegates to the selected strategy instead of containing payment-specific conditionals.

### How does it work?

1. Identify the objects and responsibilities involved.
2. Define the abstraction or collaboration contract.
3. Implement the concrete participants and connect them.
4. Let the client use the abstraction instead of depending on implementation details.

### Concept diagram

![Strategy Design Pattern](../diagram-images/strategy.png)

## 3. Java Implementation

The following is one focused Java example demonstrating the pattern.

```java
interface PaymentStrategy { void pay(double amount); }
class CardPayment implements PaymentStrategy {
    public void pay(double amount) { System.out.println("Paid " + amount + " by card"); }
}
class UpiPayment implements PaymentStrategy {
    public void pay(double amount) { System.out.println("Paid " + amount + " by UPI"); }
}
class PaymentContext {
    private final PaymentStrategy strategy;
    PaymentContext(PaymentStrategy strategy) { this.strategy = strategy; }
    void pay(double amount) { strategy.pay(amount); }
}
public class Main {
    public static void main(String[] args) {
        new PaymentContext(new CardPayment()).pay(1000);
        new PaymentContext(new UpiPayment()).pay(500);
    }
}
```

**Expected output:**

```text
Paid 1000.0 by card
Paid 500.0 by UPI
```

## 4. Advantages (Positive)

- Algorithms are isolated and interchangeable.
- Avoids large conditional statements in the context.
- New strategies can be added independently.

## 5. Disadvantages (Negative)

- Adds strategy classes and objects.
- The client/configuration must select a strategy.
- Unnecessary when there is only one simple algorithm.

## 6. Interview Questions and Trade-offs

### Q1. Strategy vs State?

**Answer:** Strategy selects an algorithm, usually from outside. State represents an object's current condition and often controls transitions.

### Q2. Strategy vs Template Method?

**Answer:** Strategy uses composition to delegate to an algorithm object. Template Method uses inheritance to customize steps in a fixed workflow.

### Q3. How select strategies in Spring?

**Answer:** Inject strategy beans as a map or collection and select by a stable key such as payment type.

### Q4. Main trade-off?

**Answer:** Flexibility and testability versus more classes and the need to select the correct strategy.

## 7. Real-world use cases

Payment methods, shipping-cost calculation, pricing rules, and compression algorithms.

## 8. Interview Trade-off Summary

| Consideration | Guidance |
|---|---|
| When it fits | Defines a family of algorithms, encapsulates each one, and makes them interchangeable at runtime. |
| Main benefit | Algorithms are isolated and interchangeable. |
| Main trade-off | Adds strategy classes and objects. |

## 9. Key Takeaways

- Defines a family of algorithms, encapsulates each one, and makes them interchangeable at runtime.
- Keep the pattern focused on its intended responsibility.
- Choose the simplest design that meets the requirement; patterns should reduce complexity, not add it.

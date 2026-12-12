# Chain of Responsibility Design Pattern

**Short concept:** Passes a request along a chain of handlers until one handles it or the chain ends.

## 1. Concept

Passes a request along a chain of handlers until one handles it or the chain ends.

An HTTP pipeline can pass a request through authentication, authorization, and rate-limit handlers. Each handler performs its responsibility and either continues or stops processing.

## 2. Explanation

An HTTP pipeline can pass a request through authentication, authorization, and rate-limit handlers. Each handler performs its responsibility and either continues or stops processing.

### How does it work?

1. Identify the objects and responsibilities involved.
2. Define the abstraction or collaboration contract.
3. Implement the concrete participants and connect them.
4. Let the client use the abstraction instead of depending on implementation details.

### Concept diagram

![Chain of Responsibility Design Pattern](../diagram-images/chain-of-responsibility.png)

## 3. Java Implementation

The following is one focused Java example demonstrating the pattern.

```java
abstract class Handler {
    private Handler next;
    public Handler setNext(Handler next) { this.next = next; return next; }
    public void handle(String request) {
        if (process(request) && next != null) next.handle(request);
    }
    protected abstract boolean process(String request);
}
class Authentication extends Handler {
    protected boolean process(String r) { System.out.println("Authentication checked"); return true; }
}
class Authorization extends Handler {
    protected boolean process(String r) { System.out.println("Authorization checked"); return true; }
}
class RateLimit extends Handler {
    protected boolean process(String r) { System.out.println("Rate limit checked"); return true; }
}
public class Main {
    public static void main(String[] args) {
        Handler first = new Authentication();
        first.setNext(new Authorization()).setNext(new RateLimit());
        first.handle("GET /orders");
    }
}
```

**Expected output:**

```text
Authentication checked
Authorization checked
Rate limit checked
```

## 4. Advantages (Positive)

- Decouples sender from concrete handlers.
- Each handler has focused responsibility.
- Chain can be reordered or extended.

## 5. Disadvantages (Negative)

- A request may not be handled.
- Long chains add latency.
- Incorrect configuration can skip required processing.

## 6. Interview Questions and Trade-offs

### Q1. Chain vs Decorator?

**Answer:** Chain handlers may stop or forward a request. Decorators add responsibilities while preserving a component interface.

### Q2. Can multiple handlers process a request?

**Answer:** Yes; a handler can process and then delegate, or stop the chain.

### Q3. Where is it used?

**Answer:** Servlet filters, Spring Security filters, middleware, and approval chains.

### Q4. Main trade-off?

**Answer:** Flexible processing versus less predictable paths, configuration risk, and latency.

## 7. Real-world use cases

Servlet filters, Spring Security filters, middleware, and approval chains.

## 8. Interview Trade-off Summary

| Consideration | Guidance |
|---|---|
| When it fits | Passes a request along a chain of handlers until one handles it or the chain ends. |
| Main benefit | Decouples sender from concrete handlers. |
| Main trade-off | A request may not be handled. |

## 9. Key Takeaways

- Passes a request along a chain of handlers until one handles it or the chain ends.
- Keep the pattern focused on its intended responsibility.
- Choose the simplest design that meets the requirement; patterns should reduce complexity, not add it.

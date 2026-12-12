# Observer Design Pattern

**Short concept:** Defines a one-to-many dependency so subscribers are notified when a subject changes state.

## 1. Concept

Defines a one-to-many dependency so subscribers are notified when a subject changes state.

When an order ships, customer notification and dashboard components need updates. The publisher notifies registered observers without depending on their concrete classes.

## 2. Explanation

When an order ships, customer notification and dashboard components need updates. The publisher notifies registered observers without depending on their concrete classes.

### How does it work?

1. Identify the objects and responsibilities involved.
2. Define the abstraction or collaboration contract.
3. Implement the concrete participants and connect them.
4. Let the client use the abstraction instead of depending on implementation details.

### Concept diagram

![Observer Design Pattern](../diagram-images/observer.png)

## 3. Java Implementation

The following is one focused Java example demonstrating the pattern.

```java
import java.util.ArrayList;
import java.util.List;
interface Observer { void update(String event); }
class OrderPublisher {
    private final List<Observer> observers = new ArrayList<>();
    void subscribe(Observer o) { observers.add(o); }
    void unsubscribe(Observer o) { observers.remove(o); }
    void ship() {
        for (Observer o : observers) o.update("Order shipped");
    }
}
class CustomerNotifier implements Observer {
    public void update(String e) { System.out.println("Customer: " + e); }
}
class Dashboard implements Observer {
    public void update(String e) { System.out.println("Dashboard: " + e); }
}
public class Main {
    public static void main(String[] args) {
        OrderPublisher p = new OrderPublisher();
        p.subscribe(new CustomerNotifier());
        p.subscribe(new Dashboard());
        p.ship();
    }
}
```

**Expected output:**

```text
Customer: Order shipped
Dashboard: Order shipped
```

## 4. Advantages (Positive)

- Reduces direct coupling between publisher and subscribers.
- Supports dynamic subscription and unsubscription.
- New listeners can be added without changing publisher.

## 5. Disadvantages (Negative)

- Slow synchronous observers can delay notification.
- Forgotten subscriptions can cause memory leaks.
- Cascading events can be difficult to debug.

## 6. Interview Questions and Trade-offs

### Q1. Observer vs Pub/Sub?

**Answer:** Observer commonly has a direct subject-observer relationship. Pub/Sub often uses a broker or event channel.

### Q2. Push vs Pull?

**Answer:** Push sends event data to observers. Pull notifies observers and lets them query the subject.

### Q3. How prevent listener leaks?

**Answer:** Unsubscribe at lifecycle end and use lifecycle-aware subscriptions.

### Q4. Main trade-off?

**Answer:** Loose coupling versus notification overhead, lifecycle management, and complex event flows.

## 7. Real-world use cases

Event listeners, order notifications, UI events, and application event systems.

## 8. Interview Trade-off Summary

| Consideration | Guidance |
|---|---|
| When it fits | Defines a one-to-many dependency so subscribers are notified when a subject changes state. |
| Main benefit | Reduces direct coupling between publisher and subscribers. |
| Main trade-off | Slow synchronous observers can delay notification. |

## 9. Key Takeaways

- Defines a one-to-many dependency so subscribers are notified when a subject changes state.
- Keep the pattern focused on its intended responsibility.
- Choose the simplest design that meets the requirement; patterns should reduce complexity, not add it.

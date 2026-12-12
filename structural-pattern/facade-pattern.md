# Facade Pattern

### Small heading — Hide subsystem complexity behind one simple interface.

## 1. Concept

The **Facade Pattern** is a structural design pattern that provides a unified, simplified interface to a set of interfaces in a subsystem. It makes a complex subsystem easier for clients to use without requiring them to understand every internal service.

**Easy way to remember:** A Facade is like a hotel reception desk: you make one request at the front desk instead of contacting every department yourself.

## 2. Explanation

Imagine an e-commerce checkout that requires several steps:

1. Check product inventory.
2. Process payment.
3. Arrange shipment.

Without a Facade, the client must know about and coordinate all three services. A `CheckoutFacade` provides one `placeOrder()` method and coordinates the subsystem calls.

The Facade does not necessarily replace or hide every subsystem API. It offers a convenient entry point for common workflows.

## 3. Java Code Example

```java
// Subsystem 1
class InventoryService {
    public boolean isAvailable(String productId) {
        System.out.println("Checking inventory for " + productId);
        return true;
    }
}

// Subsystem 2
class PaymentService {
    public boolean pay(double amount) {
        System.out.println("Processing payment: Rs. " + amount);
        return true;
    }
}

// Subsystem 3
class ShippingService {
    public void ship(String productId) {
        System.out.println("Shipping product: " + productId);
    }
}

// Facade
class CheckoutFacade {

    private final InventoryService inventory;
    private final PaymentService payment;
    private final ShippingService shipping;

    public CheckoutFacade(
            InventoryService inventory,
            PaymentService payment,
            ShippingService shipping) {
        this.inventory = inventory;
        this.payment = payment;
        this.shipping = shipping;
    }

    public boolean placeOrder(String productId, double amount) {
        if (!inventory.isAvailable(productId)) {
            System.out.println("Product unavailable");
            return false;
        }

        if (!payment.pay(amount)) {
            System.out.println("Payment failed");
            return false;
        }

        shipping.ship(productId);
        System.out.println("Order placed successfully");
        return true;
    }
}

// Client
public class FacadePatternDemo {
    public static void main(String[] args) {
        CheckoutFacade checkout = new CheckoutFacade(
            new InventoryService(),
            new PaymentService(),
            new ShippingService()
        );

        checkout.placeOrder("P101", 1500.0);
    }
}
```

### Expected output

```text
Checking inventory for P101
Processing payment: Rs. 1500.0
Shipping product: P101
Order placed successfully
```

### Runtime flow

1. The client calls `placeOrder()`.
2. The Facade checks inventory.
3. It requests payment.
4. If payment succeeds, it requests shipment.
5. The Facade returns the overall result to the client.

**Production note:** This simplified example does not implement transaction compensation. In a real checkout, payment success followed by shipping failure needs retry, refund, or saga-style recovery logic.

## 4. Concept Diagram

![Facade Pattern subsystem structure](./diagram-images/facade-pattern.png)

The client talks to one Facade. The Facade coordinates the inventory, payment, and shipping subsystem services.

## 5. Positive and Negative Points

### Advantages

- **Simplified client API:** Clients call one high-level method instead of coordinating many services.
- **Reduced coupling:** Clients need less knowledge of subsystem internals.
- **Centralized workflow:** Common orchestration can live in one place.
- **Easier onboarding:** Consumers can use a clear entry point.
- **Subsystem evolution:** Internal implementation can change while the Facade contract remains stable.

### Disadvantages

- **God object risk:** A Facade can accumulate too many responsibilities.
- **Limited flexibility:** A simplified API may not expose every advanced subsystem capability.
- **Extra layer:** Adds another class and indirection.
- **Workflow coupling:** Centralized orchestration can become tightly coupled to subsystem details.
- **False sense of transactionality:** One method call does not automatically make multiple service operations atomic.

## 6. Interview Trade-off Questions with Answers

### Q1. Why use Facade?

**Answer:** To provide a simple entry point to a complex subsystem and reduce the amount of subsystem knowledge required by clients.

**Trade-off:** It simplifies common usage but may not expose advanced capabilities directly.

### Q2. Facade vs Adapter?

**Answer:** Facade simplifies access to a subsystem. Adapter converts an existing interface into one expected by a client.

**Trade-off:** Facade is about ease of use; Adapter is about compatibility.

### Q3. Facade vs Mediator?

**Answer:** Facade provides a simplified interface to a subsystem. Mediator centralizes communication between collaborating objects to reduce direct dependencies among them.

**Trade-off:** Facade does not necessarily control all subsystem communication; Mediator coordinates peer interactions.

### Q4. Does Facade hide all subsystem classes?

**Answer:** No. It offers a convenient high-level interface. Clients may still use subsystem classes directly when they need advanced functionality.

**Trade-off:** Keeping lower-level APIs accessible preserves flexibility, but clients can still become coupled to subsystem details.

### Q5. Is Facade a business service layer?

**Answer:** It can act as an application-level entry point or orchestrator, but the pattern itself does not define business-layer architecture. Keep domain rules in appropriate domain services.

**Trade-off:** A Facade can coordinate workflows, but putting all business logic into it creates a God object.

### Q6. What if one subsystem operation fails midway?

**Answer:** The Facade should define failure behavior. Depending on the workflow, it may retry, compensate, roll back a local transaction, or start a saga.

**Trade-off:** Centralized orchestration makes the workflow visible, but distributed recovery requires explicit design.

### Q7. Can a system have multiple Facades?

**Answer:** Yes. Different use cases can have separate Facades, such as `CheckoutFacade`, `ReportingFacade`, and `AccountFacade`.

**Trade-off:** Focused Facades remain understandable; too many overlapping Facades can create duplication.

### Q8. Where is Facade used in real projects?

**Answer:** Checkout workflows, application service layers, SDK entry points, complex library APIs, and service orchestration.

**Trade-off:** It is useful when clients repeatedly coordinate the same subsystem operations.

### Q9. How would you test a Facade?

**Answer:** Mock its subsystem dependencies and test orchestration, call order, success paths, and failure paths. Add integration tests for actual subsystem interactions.

**Trade-off:** Unit tests validate coordination quickly, but cannot prove that the real services integrate correctly.

### Q10. When should you avoid Facade?

**Answer:** Avoid it when the subsystem is already simple, when only one client needs a one-off call, or when the Facade would merely forward every method without simplifying anything.

**Trade-off:** Do not add a layer unless it provides a meaningful abstraction or coordination benefit.

## 7. Quick Interview Summary

- **Category:** Structural design pattern.
- **Core idea:** Provide a unified, simplified interface to a complex subsystem.
- **Main goal:** Reduce client complexity and coupling.
- **Key relationship:** Client → Facade → Subsystem services.
- **Main trade-off:** Simplicity and centralized coordination versus reduced flexibility and God-object risk.
- **Remember:** Facade simplifies; Adapter converts; Mediator coordinates peer objects.

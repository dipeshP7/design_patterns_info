# Adapter Pattern

### Small heading — Make incompatible interfaces work together.

## 1. Concept

The **Adapter Pattern** is a structural design pattern that converts the interface of an existing class into another interface that a client expects. It lets classes with incompatible interfaces collaborate without changing their original source code.

**Easy way to remember:** Adapter acts like a travel plug converter: the device stays the same, but the adapter makes its plug fit the available socket.

## 2. Explanation

Suppose a payment application expects every payment provider to expose `pay(double amount)`, but an existing third-party gateway exposes `makePayment(String currency, int amountInPaise)`.

Changing the third-party library may be impossible. Instead:

1. `PaymentProcessor` is the Target interface expected by the application.
2. `LegacyPaymentGateway` is the Adaptee with an incompatible API.
3. `PaymentGatewayAdapter` implements the Target interface and holds the Adaptee.
4. The adapter translates the call and units, then delegates to the legacy gateway.

The client depends only on `PaymentProcessor`, not on the legacy API.

## 3. Java Code Example

```java
// Target: interface expected by the client
interface PaymentProcessor {
    void pay(double amountInRupees);
}

// Adaptee: existing third-party API
class LegacyPaymentGateway {
    public void makePayment(String currency, int amountInPaise) {
        System.out.println(
            "Legacy gateway processing " + currency + " " + amountInPaise
        );
    }
}

// Adapter: translates the expected API to the legacy API
class PaymentGatewayAdapter implements PaymentProcessor {

    private final LegacyPaymentGateway gateway;

    public PaymentGatewayAdapter(LegacyPaymentGateway gateway) {
        this.gateway = gateway;
    }

    @Override
    public void pay(double amountInRupees) {
        int amountInPaise = (int) Math.round(amountInRupees * 100);
        gateway.makePayment("INR", amountInPaise);
    }
}

// Client
public class AdapterPatternDemo {
    public static void main(String[] args) {
        PaymentProcessor processor =
            new PaymentGatewayAdapter(new LegacyPaymentGateway());

        processor.pay(125.50);
    }
}
```

### Expected output

```text
Legacy gateway processing INR 12550
```

### Runtime flow

1. The client calls `processor.pay(125.50)`.
2. The adapter receives the call through `PaymentProcessor`.
3. It converts rupees to paise.
4. It invokes the adaptee's `makePayment("INR", 12550)` method.

## 4. Concept Diagram

![Adapter Pattern class structure](./diagram-images/adapter-pattern.png)

The adapter implements the interface the client expects and delegates to the existing class through its incompatible API.

## 5. Positive and Negative Points

### Advantages

- **Reuse legacy code:** Integrate existing classes without modifying their source.
- **Loose coupling:** The client depends on the target interface rather than a vendor-specific API.
- **Integration boundary:** Keep vendor-specific conversions in one place.
- **Testability:** The target interface can be mocked in client tests.

### Disadvantages

- **Extra classes:** Each incompatible integration may need an adapter.
- **Translation complexity:** Data types, units, errors, and semantics may not map cleanly.
- **Hidden limitations:** The adaptee may not support every operation required by the target.
- **Maintenance:** Vendor API changes can require adapter updates.

## 6. Interview Trade-off Questions with Answers

### Q1. Why use Adapter instead of modifying the existing class?

**Answer:** The existing class may be a third-party library, legacy module, or shared component that should not be changed. Adapter translates its API at the boundary.

**Trade-off:** It avoids modifying stable code, but adds a translation layer to maintain.

### Q2. Adapter vs Decorator?

**Answer:** Adapter changes an interface so incompatible components can collaborate. Decorator keeps the same interface and adds responsibilities.

**Trade-off:** Both may wrap another object, but their intent is different.

### Q3. Adapter vs Facade?

**Answer:** Adapter makes one interface compatible with another. Facade provides a simpler entry point to a complex subsystem.

**Trade-off:** Adapter focuses on compatibility; Facade focuses on simplification.

### Q4. Should an adapter use inheritance or composition?

**Answer:** Object adapters commonly use composition: they hold an adaptee and delegate to it. Class adapters use inheritance where the language and design permit it.

**Trade-off:** Composition is more flexible and avoids tight coupling to an implementation hierarchy. Inheritance can be simpler but is less flexible.

### Q5. What if the source and target APIs have different error models?

**Answer:** The adapter should translate errors deliberately, preserving useful causes and mapping them to the target contract. It should not silently swallow failures.

**Trade-off:** Translation simplifies the client, but careless mapping can lose diagnostic information.

### Q6. Can one adapter support multiple target interfaces?

**Answer:** It can, but each target contract should remain clear. Separate adapters are often easier to test and maintain when responsibilities differ.

**Trade-off:** Reusing one adapter may reduce classes but increase coupling and conditional logic.

### Q7. Where is Adapter used in real projects?

**Answer:** Payment gateway integrations, legacy service wrappers, third-party SDK integration, database drivers, and wrappers that normalize different vendor APIs.

**Trade-off:** It is valuable at system boundaries, but avoid creating adapters when the APIs are already compatible.

### Q8. How would you test an adapter?

**Answer:** Verify argument conversion, delegation, return-value mapping, and error translation. Mock the adaptee to verify the exact interaction.

**Trade-off:** Unit tests are fast, but contract or integration tests are still needed to validate the real vendor behavior.

### Q9. Does Adapter follow SOLID principles?

**Answer:** It can support Single Responsibility by isolating conversion logic, and Dependency Inversion by allowing clients to depend on a target abstraction.

**Trade-off:** An adapter that accumulates many unrelated conversions can violate Single Responsibility.

### Q10. When should you not use Adapter?

**Answer:** When the interfaces already match, when a direct refactor is safe and simpler, or when the translation would conceal fundamental semantic incompatibilities.

**Trade-off:** Use it to isolate real incompatibility, not merely to add another abstraction.

## 7. Quick Interview Summary

- **Category:** Structural design pattern.
- **Core idea:** Convert an existing interface into the interface the client expects.
- **Main goal:** Make incompatible classes collaborate.
- **Key relationship:** Client → Target interface → Adapter → Adaptee.
- **Main trade-off:** Reuse and decoupling versus translation logic and extra classes.
- **Remember:** Adapter changes the interface; Decorator adds behavior; Facade simplifies a subsystem.

# Factory Method Design Pattern

**Short concept:** Defines an interface for creating an object, but lets subclasses decide which concrete class to instantiate.

## 1. Concept

Factory Method is a creational design pattern that defines a method for creating objects while allowing subclasses to decide which concrete implementation to return.

It separates object creation from the business logic that uses the created object.

**Key characteristics:**
- Defines a common product interface.
- Declares a factory method in a creator class.
- Concrete creators override the factory method to return specific products.
- Client code works with abstractions instead of directly creating concrete products.

## 2. Explanation

Consider a payment application that supports Credit Card and UPI payments.

Each payment method has a different implementation, but the application should process payments through a common `Payment` interface.

Instead of creating concrete payment objects inside the business service, we delegate creation to concrete factories.

The abstract creator also contains common payment-processing logic. It calls the factory method to obtain the payment implementation and then uses that implementation.

### How does it work?

1. Define a `Payment` interface.
2. Implement concrete products such as `CreditCardPayment` and `UpiPayment`.
3. Define an abstract `PaymentFactory` with a `createPayment()` factory method.
4. Implement concrete factories that return the required payment object.
5. The client selects a factory and invokes the common processing operation.

### Concept diagram

![Factory Method Design Pattern](../diagram-images/factory-method-pattern.png)

## 3. Java Implementation

### Step 1: Common product interface

```java
interface Payment {
    void pay();
}
```

### Step 2: Concrete implementations

```java
class CreditCardPayment implements Payment {

    public void pay() {
        System.out.println("Paying through Credit Card");
    }
}

class UpiPayment implements Payment {

    public void pay() {
        System.out.println("Paying through UPI");
    }
}
```

### Step 3: Abstract factory (creator)

```java
abstract class PaymentFactory {

    public abstract Payment createPayment();

    public void processPayment() {

        Payment payment = createPayment();

        payment.pay();
    }
}
```

`createPayment()` is the factory method. `processPayment()` is common business logic that uses the created product.

### Step 4: Concrete factories

```java
class CreditCardPaymentFactory extends PaymentFactory {

    @Override
    public Payment createPayment() {
        return new CreditCardPayment();
    }
}

class UpiPaymentFactory extends PaymentFactory {

    @Override
    public Payment createPayment() {
        return new UpiPayment();
    }
}
```

### Step 5: Client

```java
public class Main {

    public static void main(String[] args) {

        PaymentFactory factory =
                new CreditCardPaymentFactory();

        factory.processPayment();

        PaymentFactory upiFactory =
                new UpiPaymentFactory();

        upiFactory.processPayment();
    }
}
```

**Output:**

```text
Paying through Credit Card
Paying through UPI
```

## 4. Advantages (Positive)

1. **Loose coupling:** Client and business logic depend on the `Payment` abstraction rather than concrete payment classes.
2. **Extensibility:** A new payment implementation can be added with a corresponding concrete factory.
3. **Separation of concerns:** Object creation is separated from payment-processing logic.
4. **Polymorphism:** The creator works with different payment implementations through a common interface.
5. **Open/Closed Principle:** Existing creator logic can remain unchanged when new concrete creators are added.

## 5. Disadvantages (Negative)

1. **More classes:** Each new product type may require another concrete factory.
2. **Added complexity:** The pattern can be excessive when object creation is simple.
3. **Inheritance dependency:** The classic implementation uses creator subclasses, which can make hierarchies harder to manage.
4. **Factory selection:** The client still needs a way to select the appropriate concrete factory.

## 6. Interview Questions and Trade-offs

### Q1. What is Factory Method?

**Answer:**

Factory Method is a creational pattern that defines an interface or abstract method for object creation and lets subclasses decide which concrete product to instantiate.

### Q2. Why do we use Factory Method instead of directly using `new`?

**Answer:**

Directly using `new` in business logic couples the code to concrete implementations. Factory Method moves the creation decision into a creator abstraction and allows different implementations to be supplied through polymorphism.

### Q3. What is the difference between the Creator and Product?

**Answer:**

- Product is the interface or abstraction of the object being created, such as `Payment`.
- Creator declares the factory method and may contain business logic that uses the product, such as `PaymentFactory`.

### Q4. What is the difference between Factory Method and Simple Factory?

**Answer:**

| Factory Method | Simple Factory |
|---|---|
| Uses a creator abstraction and concrete creators | Usually uses one factory class |
| Subclasses override the creation method | A method often uses conditions to choose a product |
| Relies on polymorphism | Often relies on conditional logic |
| A GoF design pattern | An idiom, not one of the original GoF patterns |

### Q5. What is the difference between Factory Method and Abstract Factory?

**Answer:**

Factory Method focuses on creating a product through a factory method. Abstract Factory provides an interface for creating families of related products.

### Q6. Does Factory Method always eliminate the need for `new`?

**Answer:**

No. Concrete factory implementations usually still use `new`. The pattern encapsulates and delegates object creation; it does not eliminate object construction.

### Q7. When should you use Factory Method?

**Answer:**

Use it when a class cannot know in advance which concrete product it should create, or when subclasses should customize object creation while reusing common business logic.

### Q8. What is the main trade-off of Factory Method?

**Answer:**

It improves extensibility and separates creation from usage, but introduces additional creator classes and inheritance. For simple object creation, a direct constructor or a small factory may be more appropriate.

### Q9. How does Factory Method support the Open/Closed Principle?

**Answer:**

New concrete creators and products can be added without changing the existing creator's common processing workflow, provided the client can select the new creator without modifying that workflow.

### Q10. Can Factory Method be implemented without an abstract class?

**Answer:**

Yes. The creation method can be defined through an interface and implemented by different factory classes. The key idea is delegating object creation to implementations of a common creator contract.

## 7. Real-World Use Cases

| Use case | Example |
|---|---|
| Payment processing | Credit Card, UPI, Net Banking |
| Document generation | PDF, CSV, Excel exporters |
| Notifications | Email, SMS, Push notification senders |
| Storage providers | Local file, cloud storage implementations |
| Message processing | Different message handler implementations |

## 8. Interview Trade-off Summary

| Requirement | Suitable approach | Reason |
|---|---|---|
| Subclasses decide the product | Factory Method | Creation is delegated through polymorphism |
| Very simple object creation | Constructor | Avoids unnecessary abstractions |
| One central conditional creation point | Simple Factory | Straightforward when variants are limited |
| Family of related products | Abstract Factory | Creates compatible product families |
| Complex object with optional parameters | Builder | Separates construction steps |

## 9. Key Takeaways

- Factory Method is a creational design pattern.
- It defines a method for creating a product.
- Concrete creators decide which product implementation to instantiate.
- The client works with abstractions rather than concrete classes.
- Common business logic can live in the creator and use the factory method.
- It supports extensibility and polymorphism.
- Its main trade-off is additional classes and inheritance.

**Remember:** Factory Method = delegate the decision of which product to create to a concrete creator.

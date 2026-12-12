# Abstract Factory Design Pattern

**Short concept:** Provides an interface for creating families of related objects without specifying their concrete classes.

## 1. Concept

Abstract Factory is a creational design pattern that provides an interface for creating families of related or dependent objects without exposing their concrete implementations.

The client chooses a factory family and uses it to create compatible products.

**Key characteristics:**
- Defines an abstract factory interface.
- The factory exposes multiple creation methods for related products.
- Concrete factories create products belonging to the same family.
- The client depends on factory and product abstractions rather than concrete classes.

## 2. Explanation

Consider a cross-platform UI application that supports Windows and Mac.

Each platform has its own family of UI components:

| Windows family | Mac family |
|---|---|
| WindowsButton | MacButton |
| WindowsCheckbox | MacCheckbox |

If the application selects Windows, it should create both Windows components. It should not accidentally combine a Windows button with a Mac checkbox.

Abstract Factory solves this by creating a complete family of related products through one selected factory.

### How does it work?

1. Define product interfaces such as `Button` and `Checkbox`.
2. Implement concrete products for Windows and Mac.
3. Define an abstract `UIFactory` with methods to create both products.
4. Implement `WindowsFactory` and `MacFactory`.
5. Pass the selected factory to the application. The application creates and uses products through the factory interface.

### Concept diagram

![Abstract Factory Design Pattern](../diagram-images/abstract-factory-pattern.png)

## 3. Java Implementation

### Step 1: Product interfaces

```java
interface Button {
    void render();
}

interface Checkbox {
    void render();
}
```

### Step 2: Windows concrete products

```java
class WindowsButton implements Button {

    public void render() {
        System.out.println("Windows Button");
    }
}

class WindowsCheckbox implements Checkbox {

    public void render() {
        System.out.println("Windows Checkbox");
    }
}
```

### Step 3: Mac concrete products

```java
class MacButton implements Button {

    public void render() {
        System.out.println("Mac Button");
    }
}

class MacCheckbox implements Checkbox {

    public void render() {
        System.out.println("Mac Checkbox");
    }
}
```

### Step 4: Abstract Factory

```java
interface UIFactory {

    Button createButton();

    Checkbox createCheckbox();
}
```

### Step 5: Concrete factories

```java
class WindowsFactory implements UIFactory {

    public Button createButton() {
        return new WindowsButton();
    }

    public Checkbox createCheckbox() {
        return new WindowsCheckbox();
    }
}

class MacFactory implements UIFactory {

    public Button createButton() {
        return new MacButton();
    }

    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}
```

### Step 6: Client application

```java
class Application {

    private final Button button;
    private final Checkbox checkbox;

    public Application(UIFactory factory) {

        this.button = factory.createButton();
        this.checkbox = factory.createCheckbox();
    }

    public void renderUI() {

        button.render();
        checkbox.render();
    }
}
```

### Step 7: Main class

```java
public class Main {

    public static void main(String[] args) {

        UIFactory factory = new WindowsFactory();

        Application app = new Application(factory);

        app.renderUI();
    }
}
```

**Output:**

```text
Windows Button
Windows Checkbox
```

To use the Mac family, change the factory:

```java
UIFactory factory = new MacFactory();
```

The application code does not need to know the concrete product classes.

## 4. Advantages (Positive)

1. **Product consistency:** Ensures related products are created from the same family.
2. **Loose coupling:** Client code depends on interfaces rather than concrete implementations.
3. **Easy family switching:** A different concrete factory can be supplied to switch product families.
4. **Centralized creation:** Related object creation is managed by one factory abstraction.
5. **Open/Closed Principle:** New product families can be introduced by adding another concrete factory, without changing existing client logic.

## 5. Disadvantages (Negative)

1. **More classes and interfaces:** Each product family needs a concrete factory and concrete products.
2. **Complexity:** Can be excessive when there are only one or two simple products.
3. **Adding a new product type is difficult:** Adding another product interface, such as `TextField`, requires changing the abstract factory and every concrete factory.
4. **Initial design effort:** Product families and compatibility rules must be identified in advance.

## 6. Interview Questions and Trade-offs

### Q1. What is Abstract Factory?

**Answer:**

Abstract Factory is a creational design pattern that provides an interface for creating families of related products without exposing their concrete classes.

### Q2. Why do we need Abstract Factory?

**Answer:**

When an application needs multiple related objects that must work together, Abstract Factory ensures that all objects come from the same compatible family.

### Q3. What is a product family?

**Answer:**

A product family is a group of related products designed to work together.

For example:
- WindowsButton and WindowsCheckbox form a Windows UI family.
- MacButton and MacCheckbox form a Mac UI family.

### Q4. What is the difference between Factory Method and Abstract Factory?

**Answer:**

| Factory Method | Abstract Factory |
|---|---|
| Focuses on creating a product through a factory method | Focuses on creating a family of related products |
| Commonly uses creator inheritance | Uses a factory interface with multiple creation methods |
| Example: PaymentFactory | Example: UIFactory |
| One product creation method is central | Multiple product creation methods are grouped together |

Abstract Factory can itself use Factory Method implementations internally.

### Q5. What happens when we add a new product family?

**Answer:**

Create a new concrete factory and implement all product creation methods for that family. Existing client code can continue using the abstract factory interface.

### Q6. What happens when we add a new product type?

**Answer:**

The abstract factory interface must be extended with a new creation method. Every concrete factory must implement that method.

This is one of the main trade-offs of Abstract Factory.

### Q7. How does Abstract Factory enforce product compatibility?

**Answer:**

The client receives one concrete factory and creates all related products through that factory. Each factory implementation returns products from its own family.

However, the pattern does not automatically guarantee compatibility if developers deliberately mix products from different factories.

### Q8. Can Abstract Factory use Dependency Injection?

**Answer:**

Yes. A dependency injection container can inject the appropriate concrete factory based on application configuration or environment. The client remains dependent on the `UIFactory` abstraction.

### Q9. When should you use Abstract Factory instead of Factory Method?

**Answer:**

Use Abstract Factory when you need to create multiple related products that must be compatible. Use Factory Method when the main requirement is delegating creation of a product to a concrete creator.

### Q10. What is the main trade-off of Abstract Factory?

**Answer:**

It makes switching entire product families easy and protects compatibility, but it adds abstractions and makes adding a new product type expensive because every concrete factory must be updated.

## 7. Real-World Use Cases

| Use case | Example |
|---|---|
| Cross-platform UI | Windows and Mac UI components |
| Database vendors | Vendor-specific connection and command families |
| Payment gateways | Gateway-specific payment and refund components |
| Cloud providers | Provider-specific storage and messaging components |
| Themes | Light and dark theme component families |

## 8. Interview Trade-off Summary

| Requirement | Suitable approach | Reason |
|---|---|---|
| Create a family of compatible objects | Abstract Factory | Groups related creation methods |
| Create one product through subclasses | Factory Method | Delegates one product creation decision |
| Frequently add new product families | Abstract Factory | Add another concrete factory |
| Frequently add new product types | Consider another design | Every factory must be updated |
| Simple object creation | Constructor or simple factory | Avoids unnecessary abstraction |

## 9. Key Takeaways

- Abstract Factory is a creational design pattern.
- It creates families of related or dependent products.
- It provides an abstract factory interface with multiple creation methods.
- Concrete factories create compatible product families.
- The client depends on abstractions, not concrete implementations.
- Adding a new family is relatively easy.
- Adding a new product type requires changing all concrete factories.

**Remember:** Abstract Factory = create a complete family of related objects through one factory.

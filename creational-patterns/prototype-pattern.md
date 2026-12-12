# Prototype Design Pattern

**Short concept:** Creates new objects by copying an existing object (the prototype), rather than constructing each object from scratch.

## 1. Concept

Prototype is a creational design pattern in which an existing, preconfigured object is used as a template to create new objects.

The client asks the prototype to produce a copy of itself. The client does not need to know the concrete class or repeat the object's initialization steps.

**Key characteristics:**
- An existing object acts as the prototype.
- New objects are created by copying that prototype.
- The copy can be shallow or deep, depending on the object's structure and requirements.
- Each copy can be modified independently when the copy operation duplicates the required mutable state.

## 2. Explanation

Imagine a document-generation system that creates many reports with the same layout, company details, headers, and default formatting.

Creating and configuring every report from scratch repeats the same work. Instead, create one configured report template and copy it whenever a new report is needed.

The client can then customize the copied report, for example by changing its title or report-specific metadata.

### How does Prototype work?

1. Define a common prototype contract, such as `copy()`.
2. Implement the contract in classes that support copying.
3. Prepare and configure an initial prototype object.
4. Ask the prototype to create a copy.
5. Customize the copied object without changing the original prototype.

### Concept diagram

![Prototype Design Pattern](../diagram-images/prototype-pattern.png)

## 3. Java Implementation

### 3.1 Concrete prototype using `Cloneable`

Java provides the `Cloneable` marker interface and the `Object.clone()` method to support object cloning.

```java
class Employee implements Cloneable {

    private String name;
    private String department;
    private String designation;

    public Employee(
            String name,
            String department,
            String designation) {

        this.name = name;
        this.department = department;
        this.designation = designation;
    }

    public void setName(String name) {
        this.name = name;
    }

    @Override
    public Employee clone() {

        try {
            return (Employee) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);
        }
    }

    public void display() {
        System.out.println(
            name + " " + department + " " + designation
        );
    }
}
```

**How does this work?**

1. `implements Cloneable` marks the class as eligible for cloning through `Object.clone()`.
2. `super.clone()` creates a field-by-field copy of the current object.
3. The cast converts the returned `Object` reference into an `Employee` reference.
4. The overridden `clone()` method exposes cloning as a public operation.
5. The constructor is not called by `Object.clone()`.

### 3.2 Client

```java
public class Main {

    public static void main(String[] args) {

        Employee original = new Employee(
            "Rahul",
            "Engineering",
            "Developer"
        );

        Employee cloned = original.clone();

        cloned.setName("Amit");

        System.out.println("Original:");
        original.display();

        System.out.println("Cloned:");
        cloned.display();

        System.out.println(original == cloned);
    }
}
```

**Output:**

```text
Original:
Rahul Engineering Developer

Cloned:
Amit Engineering Developer

false
```

`original == cloned` returns `false` because cloning creates a different Employee object. The copied object initially has the same field values, but changing its `name` does not change the original object's `name`.

### 3.3 Shallow copy vs deep copy

This is one of the most important concepts to understand when implementing Prototype.

**Shallow copy**

The `super.clone()` method performs a shallow copy. It creates a new outer object, but copies references to nested objects rather than cloning those nested objects.

The Employee class above contains only `String` fields. Since `String` is immutable, sharing those String references is safe and does not demonstrate a visible mutation problem.

To see the difference, add a mutable `Address` object to Employee.

```java
class Address {

    private String city;

    public Address(String city) {
        this.city = city;
    }

    public void setCity(String city) {
        this.city = city;
    }

    @Override
    public String toString() {
        return city;
    }
}
```

**Employee with shallow cloning:**

```java
class Employee implements Cloneable {

    private String name;
    private String department;
    private String designation;
    private Address address;

    public Employee(
            String name,
            String department,
            String designation,
            Address address) {

        this.name = name;
        this.department = department;
        this.designation = designation;
        this.address = address;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setCity(String city) {
        this.address.setCity(city);
    }

    @Override
    public Employee clone() {

        try {
            return (Employee) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);
        }
    }

    public void display() {
        System.out.println(
            name + " " + department + " "
            + designation + " " + address
        );
    }
}
```

**Test shallow copy:**

```java
public class Main {

    public static void main(String[] args) {

        Employee original = new Employee(
            "Rahul",
            "Engineering",
            "Developer",
            new Address("Mumbai")
        );

        Employee cloned = original.clone();

        cloned.setName("Amit");
        cloned.setCity("Pune");

        System.out.println("Original:");
        original.display();

        System.out.println("Cloned:");
        cloned.display();
    }
}
```

**Output:**

```text
Original:
Rahul Engineering Developer Pune

Cloned:
Amit Engineering Developer Pune
```

**Why did the original address change?**

Because both Employee objects point to the same Address object.

- The Employee objects are different.
- Their `name` fields are independent.
- Their `address` references point to the same mutable Address object.

Conceptually:

```text
Original Employee              Cloned Employee
+------------------+            +------------------+
| name = Rahul     |            | name = Amit      |
| address ---------+----+  +-----+ address         |
+------------------+    |  |     +------------------+
                        |  |
                        v  v
                   +-------------+
                   | Address     |
                   | city = Pune |
                   +-------------+
                    Shared object
```

**Deep copy**

A deep copy creates a new outer object and also creates independent copies of the nested mutable objects that need to be independent.

First, make Address copyable:

```java
class Address {

    private String city;

    public Address(String city) {
        this.city = city;
    }

    public Address(Address source) {
        this.city = source.city;
    }

    public void setCity(String city) {
        this.city = city;
    }

    @Override
    public String toString() {
        return city;
    }
}
```

Now update Employee's `clone()` method:

```java
@Override
public Employee clone() {

    try {
        Employee cloned = (Employee) super.clone();

        // Create a separate Address object
        cloned.address = new Address(this.address);

        return cloned;

    } catch (CloneNotSupportedException e) {
        throw new AssertionError(e);
    }
}
```

The full Employee class remains the same as the shallow-copy version, except for this updated `clone()` method.

**Output after deep copy:**

```text
Original:
Rahul Engineering Developer Mumbai

Cloned:
Amit Engineering Developer Pune
```

Now the original and cloned Employee objects have separate Address objects.

**Comparison:**

| Shallow copy | Deep copy |
|---|---|
| Creates a new outer object | Creates a new outer object |
| Nested references are shared | Relevant nested mutable objects are copied |
| Usually faster and simpler | Can require more work and memory |
| Changes to shared mutable state can affect both | Changes to copied mutable state remain independent |
| Suitable when sharing is intentional | Suitable when independent object graphs are required |

**Important:** Deep copy does not necessarily mean recursively duplicating every reachable object. Decide which nested objects should be shared and which must be independent. Immutable objects such as `String` are generally safe to share.

### 3.4 Java `Cloneable` and `Object.clone()`

Important points:

- `Cloneable` is a marker interface; it does not declare a `clone()` method.
- `Object.clone()` performs a field-by-field shallow copy.
- It does not automatically deep-copy nested objects.
- A class typically overrides `clone()` with public visibility if it wants clients to clone its objects.
- `CloneNotSupportedException` can be thrown when cloning an object whose class does not implement `Cloneable`.
- `Object.clone()` does not invoke the class constructor.

In modern application code, copy constructors or explicit copy methods are often clearer and easier to control. However, understanding `Cloneable` and shallow/deep copying is important for Java interviews.

## 4. Advantages (Positive)

1. **Faster creation:** Can avoid repeating expensive initialization when copying is cheaper than constructing from scratch.
2. **Reduced initialization work:** Reuses an already configured template.
3. **Flexible object creation:** New objects can be customized after copying.
4. **Reduced coupling:** The client can work with a prototype abstraction rather than directly constructing concrete classes.
5. **Useful for similar objects:** Suitable when many objects share most of their initial state.

## 5. Disadvantages (Negative)

1. **Copy complexity:** Deep copying complex object graphs can be difficult.
2. **Reference-sharing bugs:** Shallow copies can accidentally share mutable nested objects.
3. **Circular references:** Copying cyclic object graphs requires careful handling to avoid recursion problems.
4. **Encapsulation concerns:** Copying internal state can be difficult when classes hide their fields or own resources.
5. **Memory overhead:** Deep copies may duplicate large object graphs and consume more memory.
6. **Not always faster:** If construction is cheap, copying may add unnecessary complexity and cost.

## 6. Interview Questions and Trade-offs

### Q1. What is the Prototype design pattern?

**Answer:**

Prototype is a creational design pattern that creates new objects by copying an existing object. The existing object acts as a template, so the client does not need to construct and configure every object from scratch.

### Q2. When should we use Prototype instead of Factory Method?

**Answer:**

Use Prototype when an existing configured object can be copied efficiently and new objects are mostly similar to it.

Use Factory Method when object creation should be delegated to a factory or subclass, especially when the concrete type is selected during creation.

| Prototype | Factory Method |
|---|---|
| Creates objects by copying an existing object | Creates objects through a creation method |
| Starts with a configured prototype | Starts with a factory/creator |
| Useful for similar objects with small differences | Useful when concrete product selection varies |

### Q3. What is the difference between shallow copy and deep copy?

**Answer:**

A shallow copy creates a new outer object but shares references to nested objects. A deep copy also creates independent copies of the nested mutable objects that need separate state.

### Q4. Does Java's `Object.clone()` perform a deep copy?

**Answer:**

No. `Object.clone()` performs a shallow, field-by-field copy. Nested object references are copied as references, not recursively cloned.

### Q5. What is the purpose of the `Cloneable` interface?

**Answer:**

`Cloneable` is a marker interface. It indicates that `Object.clone()` is permitted for that class. It does not define a `clone()` method itself.

### Q6. Why might a copy constructor be preferred over `Cloneable`?

**Answer:**

A copy constructor makes the copying behavior explicit. The developer can decide which fields to copy, which nested objects to duplicate, and which references to share. It also avoids the checked `CloneNotSupportedException` associated with `Object.clone()`.

### Q7. What happens if the prototype contains a mutable object?

**Answer:**

If the copy is shallow, the original and copied objects may share that mutable object. A modification through either reference can affect both. Use a deep copy for the nested state that must be independent.

### Q8. Is Prototype always faster than creating a new object?

**Answer:**

No. Prototype is useful when copying is cheaper than repeating initialization. Deep copying a large object graph can be more expensive than constructing a new object. Performance should be measured for the actual use case.

### Q9. How do you handle circular references during deep copying?

**Answer:**

Maintain a map of already-copied objects, typically mapping original object references to their copies. Before copying an object, check whether it has already been copied. This prevents infinite recursion and preserves reference relationships.

### Q10. Can Prototype be used in a multithreaded application?

**Answer:**

Yes, but thread safety must be considered.

If multiple threads copy the same prototype:
- Keep the prototype immutable after initialization, or synchronize access to mutable prototype state.
- Ensure the copy operation does not expose partially initialized objects.
- Give each thread independent mutable copies when required.

### Q11. Give real-world use cases of Prototype.

**Answer:**

- Document templates with predefined formatting.
- Game objects created from configured templates.
- Configuration objects with common defaults.
- UI components with predefined properties.
- Repeated test-data objects.
- Cloning preconfigured request or message templates.

### Q12. What are the trade-offs between Prototype and Builder?

**Answer:**

| Prototype | Builder |
|---|---|
| Copies an existing object | Constructs a new object step by step |
| Reuses existing state | Collects new configuration values |
| Useful for similar objects | Useful for complex objects with many optional fields |
| Copying logic is important | Construction logic is important |

## 7. Real-World Use Cases

| Use case | Example |
|---|---|
| Document generation | Copy a configured report template |
| Gaming | Clone enemies, characters, or game objects |
| Configuration | Create environment-specific configurations from defaults |
| UI development | Copy predefined component configurations |
| Testing | Create similar test fixtures with small changes |

## 8. Interview Trade-off Summary

| Requirement | Recommended approach | Reason |
|---|---|---|
| Many similar objects | Prototype | Reuse an existing configured object |
| Expensive initialization | Prototype, if copying is cheaper | Avoid repeating setup |
| Complex nested mutable state | Explicit deep-copy method | Control object independence |
| Simple object with few fields | Constructor | Prototype may be unnecessary |
| Many optional construction parameters | Builder | Step-by-step construction is clearer |
| Runtime selection of concrete type | Factory Method | Delegate creation decisions |

## 9. Key Takeaways

- Prototype is a creational design pattern.
- It creates new objects by copying existing objects.
- The existing object acts as a prototype or template.
- Shallow copy creates a new outer object but shares nested references.
- Deep copy duplicates the nested mutable state that must be independent.
- Java's `Object.clone()` performs a shallow copy by default.
- `Cloneable` is a marker interface, not a method contract.
- Copy constructors and explicit `copy()` methods are often easier to maintain.
- Prototype is useful when copying a configured object is more practical or efficient than building it from scratch.

**Recommended implementation:** Prefer an explicit copy constructor or `copy()` method, and implement deep copying only for the nested mutable state that needs to be independent.

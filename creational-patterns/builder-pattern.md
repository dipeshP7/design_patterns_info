# Builder Design Pattern

**Short concept:** Constructs a complex object step by step, separating the construction process from the final object.

## 1. Concept

Builder is a creational design pattern that helps construct complex objects with multiple optional parameters in a readable and maintainable way.

Instead of passing many arguments to a constructor, the client sets values through builder methods and calls `build()` to create the final object.

**Key characteristics:**
- Separates object construction from the final object.
- Supports step-by-step configuration.
- Makes optional parameters easier to handle.
- Commonly uses method chaining.
- Can create immutable objects when the final object's fields are final and no setters are exposed.

## 2. Explanation

Consider a `User` class with several fields:

- name
- age
- email
- address
- mobile

Some fields may be mandatory, while others are optional.

Using a constructor with many parameters creates readability problems:

```java
User user = new User(
    "Dipesh",
    33,
    "test@gmail.com",
    "Mumbai",
    "9999999999"
);
```

The caller must remember the order of the arguments. If the class has many optional fields, maintaining multiple constructors becomes difficult. This is known as the telescoping constructor problem.

Builder solves this by allowing the client to set values step by step.

### How does it work?

1. Create a `Builder` class, commonly as a static nested class.
2. Define fields in the Builder to hold the values required for the final object.
3. Provide methods such as `age()`, `email()`, and `address()` that update builder fields.
4. Return `this` from these methods to enable method chaining.
5. Implement `build()` to create and return the final object.
6. Keep the target object's constructor private when construction should happen only through the Builder.

### Concept diagram

![Builder Design Pattern](../diagram-images/builder-pattern.png)

## 3. Java Implementation

### Step 1: User class with Builder

```java
class User {

    private final String name;
    private final int age;
    private final String email;
    private final String address;
    private final String mobile;

    private User(Builder builder) {

        this.name = builder.name;
        this.age = builder.age;
        this.email = builder.email;
        this.address = builder.address;
        this.mobile = builder.mobile;
    }

    public static class Builder {

        private final String name;

        private int age;
        private String email;
        private String address;
        private String mobile;

        public Builder(String name) {
            this.name = name;
        }

        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public Builder email(String email) {
            this.email = email;
            return this;
        }

        public Builder address(String address) {
            this.address = address;
            return this;
        }

        public Builder mobile(String mobile) {
            this.mobile = mobile;
            return this;
        }

        public User build() {
            return new User(this);
        }
    }

    public void display() {
        System.out.println(name + " " + age + " " + email);
    }
}
```

### Step 2: Client

```java
public class Main {

    public static void main(String[] args) {

        User user = new User.Builder("Dipesh")
                .age(33)
                .email("test@gmail.com")
                .address("Mumbai")
                .mobile("9999999999")
                .build();

        user.display();
    }
}
```

**Output:**

```text
Dipesh 33 test@gmail.com
```

### 3.1 How does method chaining work?

Each builder method returns `this`, which refers to the current Builder object.

```java
public Builder age(int age) {
    this.age = age;
    return this;
}
```

This allows the client to call multiple methods on the same Builder object:

```java
new User.Builder("Dipesh")
        .age(33)
        .email("test@gmail.com")
        .address("Mumbai")
        .mobile("9999999999")
        .build();
```

### 3.2 Why is Builder a static nested class?

Builder is declared inside User:

```java
public static class Builder {
    // builder implementation
}
```

Because it is static, we can create a Builder object without first creating a User object:

```java
User.Builder builder = new User.Builder("Dipesh");
```

If Builder were a non-static inner class, we would first need an instance of User to create the Builder. That is unnecessary because Builder's responsibility is to construct a User object.

A static nested class does not have an implicit reference to an enclosing User instance.

### 3.3 Why is the User constructor private?

```java
private User(Builder builder) {
    // initialize fields
}
```

This ensures that clients cannot bypass the Builder and call this constructor directly.

The Builder is responsible for collecting values and passing them to the constructor through `build()`.

### 3.4 Why use final fields?

```java
private final String name;
private final int age;
```

The final fields can be assigned during construction and cannot be reassigned afterward.

Because the class also exposes no setters, the resulting User object is immutable after construction.

### 3.5 Two objects are created

In the expression:

```java
User user = new User.Builder("Dipesh")
        .age(33)
        .email("test@gmail.com")
        .build();
```

Two different objects are created:

| Expression | Object created | Responsibility |
|---|---|---|
| `new User.Builder("Dipesh")` | Builder object | Collects configuration values |
| `new User(this)` inside `build()` | User object | Creates the final object |

The builder object is not the final User object. It is a helper object used to construct it.

## 4. Advantages (Positive)

1. **Readable construction:** Method chaining makes object creation easier to understand.
2. **Optional parameters:** Clients can set only the optional values they need.
3. **Avoids telescoping constructors:** No need for many overloaded constructors.
4. **Immutability:** Supports immutable final objects by using final fields and no setters.
5. **Validation:** The `build()` method can validate required fields before creating the object.
6. **Maintainability:** Adding optional fields can be easier without changing every constructor call.

## 5. Disadvantages (Negative)

1. **More code:** Requires a separate Builder class and methods.
2. **Additional object:** A Builder object is created before the final object.
3. **Overkill for simple objects:** Not necessary for classes with only a few required fields.
4. **Maintenance:** When fields change, the Builder may need corresponding updates.
5. **Validation responsibility:** Required-field and cross-field validation must be designed carefully.

## 6. Interview Questions and Trade-offs

### Q1. What is the Builder design pattern?

**Answer:**

Builder is a creational design pattern that constructs complex objects step by step. It separates the construction process from the final object and is especially useful when objects have many optional parameters.

### Q2. What problem does Builder solve?

**Answer:**

It solves the telescoping constructor problem, where a class requires many overloaded constructors to support different combinations of optional parameters. Builder makes object creation more readable and manageable.

### Q3. Why do Builder methods return `this`?

**Answer:**

Returning `this` returns the current Builder object and enables method chaining.

### Q4. Why is the Builder class commonly static?

**Answer:**

A static nested Builder can be created without an existing instance of the outer class. This is appropriate because the Builder's responsibility is to construct the outer object.

### Q5. Why is the target object's constructor private?

**Answer:**

It ensures that object creation happens through the Builder and prevents clients from bypassing the construction process.

### Q6. Why do we use `build()`?

**Answer:**

`build()` creates the final target object using the values collected by the Builder. It can also perform validation before returning the object.

### Q7. How does Builder support immutability?

**Answer:**

The target class can use final fields, a private constructor that accepts the Builder, and no public setters. Once `build()` returns the object, its state cannot be changed through its public API.

### Q8. What is the difference between Builder and Factory Method?

**Answer:**

| Builder | Factory Method |
|---|---|
| Constructs a complex object step by step | Delegates product creation to concrete creators |
| Focuses on construction and configuration | Focuses on selecting which concrete product to create |
| Useful for many optional parameters | Useful when subclasses decide the product type |
| Example: User.Builder | Example: PaymentFactory |

### Q9. What is the difference between Builder and Abstract Factory?

**Answer:**

Builder focuses on constructing one complex object through a sequence of steps. Abstract Factory focuses on creating families of related objects.

### Q10. How do you validate mandatory fields in Builder?

**Answer:**

One approach is to require mandatory fields in the Builder constructor and validate other constraints inside `build()`.

For example:

```java
public User build() {

    if (email == null || email.isBlank()) {
        throw new IllegalStateException("Email is required");
    }

    return new User(this);
}
```

### Q11. Does Builder always create immutable objects?

**Answer:**

No. Builder is a construction pattern and does not automatically make the target immutable. Immutability depends on the target class design, such as final fields, no setters, and safe handling of mutable nested objects.

### Q12. When should you avoid Builder?

**Answer:**

Avoid Builder for simple objects with only a few required parameters and no meaningful optional configuration. A normal constructor is simpler in those cases.

### Q13. What is the main trade-off of Builder?

**Answer:**

Builder improves readability and handles optional parameters well, but introduces additional code and an additional helper object. It is worthwhile when construction complexity justifies that cost.

## 7. Real-World Java Examples

| Example | Usage |
|---|---|
| `HttpRequest.newBuilder()` | Configure an HTTP request step by step |
| `StringBuilder` | Build strings incrementally (builder-like API) |
| Lombok `@Builder` | Generate builder APIs |
| Configuration objects | Construct complex application configuration |
| Request objects | Create API request objects with optional fields |

**Note:** `StringBuilder` is an example of a builder-style API, not the same as the GoF Builder pattern.

## 8. Interview Trade-off Summary

| Requirement | Suitable approach | Reason |
|---|---|---|
| Many optional parameters | Builder | Readable step-by-step configuration |
| Few simple required fields | Constructor | Less code and complexity |
| Need immutable object | Builder with final fields | Controls final construction |
| Need to choose concrete implementation | Factory Method | Delegates product selection |
| Need a family of related objects | Abstract Factory | Creates compatible product families |
| Need validation before construction | Builder | Centralizes validation in `build()` |

## 9. Key Takeaways

- Builder is a creational design pattern.
- It constructs complex objects step by step.
- It avoids telescoping constructors.
- Builder methods commonly return `this` for method chaining.
- A static nested Builder does not require an outer object.
- `build()` creates the final target object.
- A private target constructor can enforce Builder-based construction.
- Builder can support immutable objects, but does not guarantee immutability automatically.
- Use Builder when construction complexity justifies the additional code.

**Remember:** Builder = collect configuration step by step, then create the final object using `build()`.

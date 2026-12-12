# Singleton Design Pattern

**Short concept:** Ensures that a class has only one instance and provides a global access point to that instance.

## 1. Concept

Singleton is a creational design pattern that restricts the instantiation of a class to exactly one object and provides a globally accessible method to retrieve that object.

The same instance is shared across all clients requesting it.

**Key characteristics:**
- Only one instance of the class should exist.
- Constructor must be private to prevent external object creation.
- A static variable holds the single instance.
- A public static method provides access to the instance.
- Must be thread-safe when used in a multithreaded environment.

## 2. Explanation

Consider a payment application where multiple services need access to a common configuration manager or application-level resource.

Instead of creating multiple instances, we can maintain a single shared instance.

### How does Singleton work?

1. Make the constructor private so external classes cannot create objects using `new`.
2. Declare a private static variable to hold the instance.
3. Create a public static method called `getInstance()`.
4. Return the existing instance if it is already created.
5. Otherwise, create the instance and return it.

### Important components

| Component | Responsibility |
|---|---|
| Private constructor | Prevents external instantiation |
| Private static variable | Stores the single instance |
| Public static method | Provides global access |
| Synchronization / safe initialization | Prevents multiple instances in concurrent execution |

### Concept diagram

![Singleton Design Pattern](../diagram-images/Singleton_Pattern.png)

## 3. Java Implementation

### 3.1 Problem: Naive Lazy Initialization

First, consider a basic Singleton implementation.

```java
public class DatabaseConnection {

    private static DatabaseConnection instance;

    private DatabaseConnection() {
        System.out.println("Database instance created");
    }

    public static DatabaseConnection getInstance() {

        if (instance == null) {
            instance = new DatabaseConnection();
        }

        return instance;
    }
}
```

Usage:

```java
public class Main {

    public static void main(String[] args) {

        DatabaseConnection db1 =
                DatabaseConnection.getInstance();

        DatabaseConnection db2 =
                DatabaseConnection.getInstance();

        System.out.println(db1 == db2);
    }
}
```

Output:

```text
Database instance created
true
```

**Problem with this implementation:**

This implementation is not thread-safe.

When multiple threads call `getInstance()` simultaneously, more than one object can be created.

### 3.2 Race Condition in Singleton

Consider two threads executing `getInstance()` simultaneously.

```java
if (instance == null) {
    instance = new DatabaseConnection();
}
```

Possible execution sequence:

| Step | Thread 1 | Thread 2 |
|---|---|---|
| 1 | Checks instance == null | |
| 2 | | Checks instance == null |
| 3 | Creates object A | |
| 4 | | Creates object B |
| 5 | Returns object A | |
| 6 | | Returns object B |

**Result:** Two different objects are created, violating the Singleton principle.

This is called a race condition because the result depends on the execution timing of multiple threads.

### 3.3 Solution 1: Synchronized Method

The simplest way to make lazy initialization thread-safe is to synchronize the entire `getInstance()` method.

```java
public class DatabaseConnection {

    private static DatabaseConnection instance;

    private DatabaseConnection() {
        System.out.println("Database instance created");
    }

    public static synchronized DatabaseConnection getInstance() {

        if (instance == null) {
            instance = new DatabaseConnection();
        }

        return instance;
    }
}
```

**How does it work?**

- Only one thread can execute the synchronized method at a time.
- Other threads must wait until the current thread releases the class-level lock.
- The next thread checks the instance again.
- If an instance already exists, it returns the same object.

**Trade-off:**

Every invocation requires acquiring the synchronization lock, even after the instance has been initialized.

This can introduce unnecessary synchronization overhead.

### 3.4 Solution 2: Double-Checked Locking

Double-Checked Locking reduces synchronization overhead by checking the instance twice.

```java
public class DatabaseConnection {

    private static volatile DatabaseConnection instance;

    private DatabaseConnection() {
        System.out.println("Database instance created");
    }

    public static DatabaseConnection getInstance() {

        if (instance == null) {

            synchronized (DatabaseConnection.class) {

                if (instance == null) {

                    instance = new DatabaseConnection();
                }
            }
        }

        return instance;
    }
}
```

**Why two checks?**

First check:

```java
if (instance == null)
```

Checks whether the object is already created without acquiring a lock.

Second check:

```java
if (instance == null)
```

Checks again after acquiring the lock.

This is necessary because another thread might have created the object while the current thread was waiting for the lock.

**Why use volatile?**

```java
private static volatile DatabaseConnection instance;
```

The `volatile` keyword provides visibility guarantees between threads and prevents problematic instruction reordering around publication of the instance.

Without volatile, another thread could theoretically observe a reference before the object's construction is fully visible.

**Advantages:**
- Lazy initialization.
- Thread-safe.
- Synchronization happens only during initial creation.
- Subsequent calls avoid synchronization.

**Trade-off:**
- More complex implementation.
- Easy to implement incorrectly if volatile is omitted.

### 3.5 Solution 3: Bill Pugh Singleton (Recommended)

This approach uses a static nested class to achieve lazy initialization and thread safety.

```java
public class DatabaseConnection {

    private DatabaseConnection() {
        System.out.println("Database instance created");
    }

    private static class SingletonHelper {

        private static final DatabaseConnection INSTANCE =
                new DatabaseConnection();
    }

    public static DatabaseConnection getInstance() {

        return SingletonHelper.INSTANCE;
    }
}
```

**How does it work?**

1. Loading the outer DatabaseConnection class does not immediately initialize the nested SingletonHelper class.
2. When `getInstance()` is called, the JVM initializes SingletonHelper.
3. The JVM guarantees thread-safe class initialization.
4. The static INSTANCE is created only once.
5. Every subsequent call returns the same instance.

**Why is it thread-safe?**

Java class initialization is synchronized by the JVM.

Therefore, when multiple threads try to initialize the nested class simultaneously, only one initialization occurs.

**Advantages:**
- Lazy initialization.
- Thread-safe without explicit synchronized blocks.
- No volatile required.
- Simple and efficient.
- No synchronization overhead on subsequent access.

**Trade-off:**
- Slightly less intuitive for developers unfamiliar with nested classes and class initialization.

### 3.6 Multithreading Test for Singleton

Use the following test to verify that multiple threads receive the same instance.

This example uses the Bill Pugh implementation.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        ExecutorService executor =
                Executors.newFixedThreadPool(10);

        for (int i = 0; i < 20; i++) {

            executor.submit(() -> {

                DatabaseConnection db =
                        DatabaseConnection.getInstance();

                System.out.println(
                        Thread.currentThread().getName()
                        + " : "
                        + System.identityHashCode(db)
                );
            });
        }

        executor.shutdown();

        executor.awaitTermination(5, TimeUnit.SECONDS);
    }
}
```

**Expected behavior:**

```text
pool-1-thread-1 : 12345678
pool-1-thread-2 : 12345678
pool-1-thread-3 : 12345678
pool-1-thread-4 : 12345678
pool-1-thread-5 : 12345678
...
```

The identity hash code should be the same for every thread in this execution.

This demonstrates that all threads are accessing the same object.

## 4. Advantages (Positive)

1. **Single instance:** Ensures only one instance is created through the intended access mechanism.
2. **Memory efficiency:** Avoids creating unnecessary duplicate objects.
3. **Global access:** Provides a common access point.
4. **Resource management:** Useful for shared application-level resources and configuration.
5. **Controlled instantiation:** The private constructor prevents ordinary external instantiation.

## 5. Disadvantages (Negative)

1. **Global state:** Any class can access and potentially modify the shared instance.
2. **Tight coupling:** Classes become dependent on a globally accessible implementation.
3. **Testing difficulties:** Shared state can make unit testing and test isolation difficult.
4. **Multithreading complexity:** Incorrect implementations can introduce race conditions.
5. **Scalability limitations:** A Singleton instance is generally one per classloader, not necessarily one per application across multiple JVMs.
6. **Violates SRP in some designs:** A class can become responsible for both its business functionality and managing its own lifecycle.

**Important:** Singleton does not automatically guarantee one instance across distributed servers, multiple JVMs, or multiple classloaders.

## 6. Interview Questions and Trade-offs

### Q1. Why is the Singleton constructor private?

**Answer:**

To prevent external classes from creating objects using the `new` keyword.

The instance must be created and controlled within the Singleton class itself.

### Q2. Why do we use a static variable in Singleton?

**Answer:**

Because a static variable belongs to the class rather than an individual object.

It provides a shared location to store the single instance.

### Q3. Why should getInstance() be static?

**Answer:**

Because we need to access the instance without creating an object first.

If getInstance() were non-static, we would need an object to call it, which would defeat the purpose of Singleton.

### Q4. What is a race condition in Singleton?

**Answer:**

When multiple threads simultaneously check whether the instance is null, they may all observe null and create separate objects.

This violates the Singleton principle.

### Q5. What is the difference between synchronized method and double-checked locking?

**Answer:**

| Synchronized method | Double-checked locking |
|---|---|
| Synchronizes every invocation | Synchronizes only during initial creation |
| Simple implementation | More complex |
| Thread-safe | Thread-safe with volatile |
| More synchronization overhead | Lower synchronization overhead |

### Q6. Why is volatile required in double-checked locking?

**Answer:**

Volatile ensures visibility of changes between threads and prevents unsafe reordering of operations during object publication.

It ensures other threads do not observe an incompletely published Singleton instance.

### Q7. What is Bill Pugh Singleton?

**Answer:**

Bill Pugh Singleton uses a static nested helper class to create the instance lazily.

The JVM guarantees thread-safe class initialization, so explicit synchronization is not required.

### Q8. Which Singleton implementation is best?

**Answer:**

It depends on requirements.

| Implementation | Use case |
|---|---|
| Eager initialization | Instance is always needed and creation is inexpensive |
| Synchronized method | Simple lazy thread-safe initialization |
| Double-checked locking | Lazy initialization with reduced synchronization overhead |
| Bill Pugh | General-purpose lazy, thread-safe Singleton |
| Enum Singleton | Strong protection against serialization and reflection-related duplication |

For ordinary Java applications, Bill Pugh is a good choice when lazy initialization is required.

### Q9. Can Singleton be broken using reflection?

**Answer:**

Yes. Reflection can access a private constructor and attempt to create another instance.

For example:

```java
Constructor<DatabaseConnection> constructor =
        DatabaseConnection.class.getDeclaredConstructor();

constructor.setAccessible(true);

DatabaseConnection db1 =
        DatabaseConnection.getInstance();

DatabaseConnection db2 =
        constructor.newInstance();
```

Now two instances may exist.

An enum-based Singleton provides stronger protection against reflective instantiation through its constructor rules.

### Q10. Can Singleton be broken through serialization?

**Answer:**

Yes. A Serializable Singleton can produce another object during deserialization unless `readResolve()` is implemented.

Example:

```java
protected Object readResolve() {
    return getInstance();
}
```

This ensures deserialization returns the existing instance.

### Q11. Is Singleton thread-safe in a distributed environment?

**Answer:**

No.

A Java Singleton guarantees one instance per classloader, not one instance across multiple JVMs.

For example, if an application runs on three servers, each JVM can have its own Singleton instance.

For distributed coordination, we need an external mechanism such as:
- Database locking.
- Distributed locking.
- Redis-based coordination.
- A dedicated centralized service.

### Q12. Is Singleton an anti-pattern?

**Answer:**

Not always.

Singleton can be useful for genuinely shared resources or stateless services.

However, excessive use introduces global state, hidden dependencies, and testing difficulties.

Dependency Injection is often a better approach in enterprise applications.

## 7. Real-World Use Cases

| Use case | Example |
|---|---|
| Application configuration | Shared application configuration |
| Logging | Centralized logging service |
| Cache management | Shared in-memory cache |
| Registry | Application-level service registry |
| Resource management | Shared resource manager |

**Important Spring Boot distinction:**

Spring beans are singleton-scoped by default.

However, Spring manages their lifecycle through its IoC container. This is not the same as manually implementing the Singleton design pattern.

A Spring singleton bean is generally one instance per bean definition per ApplicationContext, not necessarily one instance per JVM.

## 8. Interview Trade-off Summary

| Requirement | Recommended approach | Reason |
|---|---|---|
| Simple and eager creation | Eager Singleton | Simple and thread-safe |
| Lazy creation | Bill Pugh | JVM class initialization guarantees thread safety |
| Lazy creation with explicit locking | Double-checked locking | Avoids synchronization on every call |
| Serialization safety | Enum Singleton | Built-in serialization guarantees |
| Multiple application servers | Distributed coordination | JVM Singleton is insufficient |

## 9. Key Takeaways

- Singleton is a creational design pattern.
- Private constructor prevents normal external object creation.
- Static variable stores the shared instance.
- Static getInstance() provides global access.
- Lazy initialization creates the object only when required.
- Naive lazy initialization is not thread-safe.
- Double-checked locking requires volatile.
- Bill Pugh uses JVM class initialization guarantees.
- Singleton scope is not equivalent to distributed singleton.
- Avoid overusing Singleton because it introduces global state and tight coupling.

**Recommended implementation for general-purpose lazy Singleton: Bill Pugh Singleton.**
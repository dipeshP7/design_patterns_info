# Proxy Pattern

### Small heading — Control access to an object through a substitute.

## 1. Concept

The **Proxy Pattern** is a structural design pattern that provides a substitute object (proxy) that controls access to another object (real subject). The proxy implements the same interface and can perform work before or after delegating to the real object.

**Easy way to remember:** A security guard is a proxy: you interact with the guard, who decides whether and how you can reach the actual person or resource.

## 2. Explanation

Suppose an application loads a large report from a remote service. Loading it for every request may be expensive. A virtual proxy can delay loading until the report is first requested.

The pattern has three roles:

1. `Report` is the Subject interface.
2. `RealReport` is the Real Subject that performs the expensive work.
3. `ReportProxy` implements the same interface and controls access, for example by lazy initialization.
4. The client uses `Report` and does not need to know whether it has the real object or proxy.

Other proxy variants include protection proxies, remote proxies, and caching proxies.

## 3. Java Code Example

```java
// Subject
interface Report {
    void display();
}

// Real Subject
class RealReport implements Report {

    private final String fileName;

    public RealReport(String fileName) {
        this.fileName = fileName;
        loadFromDisk();
    }

    private void loadFromDisk() {
        System.out.println("Loading report: " + fileName);
    }

    @Override
    public void display() {
        System.out.println("Displaying report: " + fileName);
    }
}

// Proxy
class ReportProxy implements Report {

    private final String fileName;
    private RealReport realReport;

    public ReportProxy(String fileName) {
        this.fileName = fileName;
    }

    @Override
    public void display() {
        if (realReport == null) {
            realReport = new RealReport(fileName);
        }

        realReport.display();
    }
}

// Client
public class ProxyPatternDemo {
    public static void main(String[] args) {
        Report report = new ReportProxy("annual-report.pdf");

        System.out.println("Proxy created");
        report.display();

        System.out.println("Displaying again");
        report.display();
    }
}
```

### Expected output

```text
Proxy created
Loading report: annual-report.pdf
Displaying report: annual-report.pdf
Displaying again
Displaying report: annual-report.pdf
```

### Runtime flow

1. The client creates a `ReportProxy`; the real report is not loaded yet.
2. The first `display()` call reaches the proxy.
3. The proxy creates `RealReport`, which loads the file.
4. The proxy delegates the display operation.
5. Later calls reuse the same real object.

**Production note:** The example is not thread-safe. Concurrent first calls could create multiple real objects. Use safe lazy initialization, synchronization, or dependency injection as appropriate.

## 4. Concept Diagram

![Proxy Pattern class structure](./diagram-images/proxy-pattern.png)

The client depends on the Subject interface. The proxy and real subject implement that same interface, and the proxy delegates to the real subject when appropriate.

## 5. Positive and Negative Points

### Advantages

- **Access control:** Check permissions before allowing access.
- **Lazy loading:** Create expensive objects only when required.
- **Caching:** Reuse results and reduce repeated work.
- **Remote access:** Represent an object located in another process or system.
- **Separation of concerns:** Access-related behavior can be kept outside the real subject.

### Disadvantages

- **Extra indirection:** Every call may pass through another object.
- **Latency:** Remote proxies can introduce network delays.
- **Complexity:** Caching, synchronization, failures, and lifecycle management need care.
- **Debugging:** The actual behavior may be distributed between proxy and real subject.
- **Consistency risks:** Cached data can become stale.

## 6. Interview Trade-off Questions with Answers

### Q1. Why use Proxy?

**Answer:** To control access to an object without changing the client's interaction contract. It can provide lazy loading, access control, caching, or remote access.

**Trade-off:** Adds an indirection layer and potentially more complexity.

### Q2. Proxy vs Decorator?

**Answer:** Proxy controls access to the underlying object. Decorator adds responsibilities or behavior to an object. Both commonly implement the same interface and wrap another object.

**Trade-off:** Their structure can look almost identical; distinguish them by intent.

### Q3. Proxy vs Adapter?

**Answer:** Proxy preserves the same interface to control access. Adapter changes the interface to make incompatible components work together.

**Trade-off:** Proxy is about access; Adapter is about compatibility.

### Q4. What is a virtual proxy?

**Answer:** A virtual proxy delays creation or loading of an expensive real object until it is actually needed.

**Trade-off:** Improves startup or initial response cost, but the first access may be slower.

### Q5. What is a protection proxy?

**Answer:** It checks authorization before delegating to the real object.

**Trade-off:** Centralizes access checks, but authorization must still be enforced at trusted security boundaries. A client-side proxy alone is not a security boundary.

### Q6. What is a remote proxy?

**Answer:** It represents an object in another process or machine and forwards method calls across a network.

**Trade-off:** Hides communication details, but cannot eliminate network latency, timeouts, partial failures, or serialization concerns.

### Q7. How do you make lazy proxy initialization thread-safe?

**Answer:** Use synchronized initialization, a safely published volatile field with correct double-checked locking, an initialization holder, or a thread-safe provider.

**Trade-off:** Thread safety adds synchronization or implementation complexity; choose based on contention and lifecycle needs.

### Q8. Where is Proxy used in Java and Spring?

**Answer:** Java dynamic proxies and libraries such as CGLIB can create proxies. Spring uses proxies for features such as declarative transactions and method-level aspects in supported configurations.

**Trade-off:** Proxy-based behavior is convenient, but self-invocation and proxy boundaries can affect whether advice is applied.

### Q9. What is the difference between JDK dynamic proxy and CGLIB proxy?

**Answer:** JDK dynamic proxies implement interfaces. CGLIB creates a subclass-based proxy for classes, subject to restrictions such as final classes or methods.

**Trade-off:** Interface proxies are explicit and interface-based; subclass proxies can proxy classes but have inheritance limitations.

### Q10. When should you avoid Proxy?

**Answer:** Avoid it when access is already cheap and direct, when the proxy hides important latency or failure behavior, or when its lifecycle and consistency costs outweigh the benefit.

**Trade-off:** Use it when access control, deferred creation, caching, or remote representation is a real requirement.

## 7. Quick Interview Summary

- **Category:** Structural design pattern.
- **Core idea:** A substitute object controls access to a real object.
- **Main goal:** Add access-related behavior without changing the client contract.
- **Key roles:** Subject, Proxy, Real Subject, Client.
- **Main trade-off:** Access control and deferred work versus indirection and lifecycle complexity.
- **Remember:** Proxy controls access; Decorator adds responsibility; Adapter changes the interface.

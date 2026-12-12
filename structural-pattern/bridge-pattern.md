# Bridge Pattern

### Small heading — Separate what something does from how it is implemented.

## 1. Concept

The **Bridge Pattern** is a structural design pattern that separates an abstraction from its implementation so both can evolve independently. The abstraction holds a reference to an implementor interface and delegates implementation-specific work to it.

**Easy way to remember:** Instead of creating a subclass for every combination of feature and platform, connect two independently extensible hierarchies through a bridge.

## 2. Explanation

Imagine a remote control that can operate different devices such as TVs and radios. You may have basic and advanced remote controls, and multiple device types.

With inheritance alone, combinations can multiply: `BasicTvRemote`, `AdvancedTvRemote`, `BasicRadioRemote`, and `AdvancedRadioRemote`.

Bridge separates the two dimensions:

1. `Device` is the Implementor interface.
2. `TV` and `Radio` are concrete implementors.
3. `RemoteControl` is the abstraction and contains a `Device`.
4. `AdvancedRemoteControl` extends the abstraction with more controls.
5. Each remote can work with any device that implements `Device`.

The abstraction and implementation can change independently.

## 3. Java Code Example

```java
// Implementor
interface Device {
    void turnOn();
    void turnOff();
    void setVolume(int volume);
}

// Concrete Implementor
class TV implements Device {
    public void turnOn() {
        System.out.println("TV is ON");
    }

    public void turnOff() {
        System.out.println("TV is OFF");
    }

    public void setVolume(int volume) {
        System.out.println("TV volume: " + volume);
    }
}

// Concrete Implementor
class Radio implements Device {
    public void turnOn() {
        System.out.println("Radio is ON");
    }

    public void turnOff() {
        System.out.println("Radio is OFF");
    }

    public void setVolume(int volume) {
        System.out.println("Radio volume: " + volume);
    }
}

// Abstraction
class RemoteControl {
    protected final Device device;

    public RemoteControl(Device device) {
        this.device = device;
    }

    public void powerOn() {
        device.turnOn();
    }

    public void powerOff() {
        device.turnOff();
    }
}

// Refined Abstraction
class AdvancedRemoteControl extends RemoteControl {
    public AdvancedRemoteControl(Device device) {
        super(device);
    }

    public void setVolume(int volume) {
        device.setVolume(volume);
    }
}

// Client
public class BridgePatternDemo {
    public static void main(String[] args) {
        RemoteControl tvRemote =
            new AdvancedRemoteControl(new TV());

        RemoteControl radioRemote =
            new AdvancedRemoteControl(new Radio());

        tvRemote.powerOn();
        ((AdvancedRemoteControl) tvRemote).setVolume(20);

        radioRemote.powerOn();
        ((AdvancedRemoteControl) radioRemote).setVolume(10);
    }
}
```

### Expected output

```text
TV is ON
TV volume: 20
Radio is ON
Radio volume: 10
```

### Runtime flow

1. The client creates a remote and injects a device implementation.
2. The remote exposes high-level operations such as `powerOn()`.
3. The remote delegates to the `Device` interface.
4. The actual device implementation performs the operation.

## 4. Concept Diagram

![Bridge Pattern class structure](./diagram-images/bridge-pattern.png)

The abstraction hierarchy and implementation hierarchy are independent. Composition connects them through the implementor interface.

## 5. Positive and Negative Points

### Advantages

- **Independent evolution:** Abstraction and implementation can change separately.
- **Avoids class explosion:** Prevents subclasses for every cross-product of features and platforms.
- **Runtime flexibility:** An implementation can be supplied through composition.
- **Loose coupling:** High-level logic depends on an implementor interface.
- **Extensibility:** New devices and new remote types can be added independently.

### Disadvantages

- **More abstractions:** Requires interfaces and multiple classes.
- **Initial complexity:** The two dimensions must be identified correctly.
- **Overengineering risk:** Not useful when there is only one stable implementation.
- **Design discipline:** Poorly designed interfaces can leak implementation details into the abstraction.

## 6. Interview Trade-off Questions with Answers

### Q1. Why use Bridge instead of inheritance?

**Answer:** Inheritance combines abstraction and implementation into one hierarchy. When both dimensions vary, subclasses can multiply. Bridge separates the dimensions and connects them with composition.

**Trade-off:** More initial design effort, but less coupling and fewer combination classes as variation grows.

### Q2. Bridge vs Adapter?

**Answer:** Bridge is designed up front to let abstraction and implementation vary independently. Adapter is generally used to make an existing incompatible interface fit a required one.

**Trade-off:** Bridge is an architectural separation; Adapter is usually an integration solution.

### Q3. Bridge vs Strategy?

**Answer:** Both use composition and delegation. Strategy encapsulates interchangeable algorithms or policies. Bridge separates an abstraction from its implementation across two independently varying dimensions.

**Trade-off:** The structures can look similar; choose based on intent and the dimensions that need to vary.

### Q4. Why is composition important in Bridge?

**Answer:** The abstraction holds an implementor reference rather than inheriting a concrete implementation. This allows different implementations to be supplied independently.

**Trade-off:** Runtime flexibility increases, but object construction and dependency management become more explicit.

### Q5. Can Bridge support runtime implementation changes?

**Answer:** Yes, if the abstraction allows its implementor reference to be replaced safely. Often the implementation is selected at construction time, which is simpler and safer.

**Trade-off:** Runtime switching is flexible, but can introduce state and lifecycle concerns.

### Q6. When does Bridge prevent class explosion?

**Answer:** When there are two or more independent variation dimensions, such as remote type and device type, or report type and output format.

**Trade-off:** If the dimensions are not truly independent, separating them may create unnecessary abstractions.

### Q7. Where is Bridge used in real systems?

**Answer:** Cross-platform UI frameworks, rendering systems, database abstraction layers, notification channels, and report generation across multiple output formats.

**Trade-off:** It helps when both sides evolve independently; it may be excessive for a single implementation.

### Q8. Does Bridge follow Dependency Inversion?

**Answer:** Typically yes. The abstraction depends on the implementor interface, not on concrete devices.

**Trade-off:** The abstraction is decoupled, but the implementor interface must be designed around stable capabilities.

### Q9. How would you test Bridge?

**Answer:** Test abstraction behavior against mock implementors, then test each concrete implementor independently. Add integration tests for important combinations.

**Trade-off:** Separation improves unit testing, but combinations still need integration coverage where behavior interacts.

### Q10. When should you avoid Bridge?

**Answer:** Avoid it when there is only one stable dimension, no expected independent variation, or the abstraction and implementation are tightly bound by domain rules.

**Trade-off:** Prefer straightforward composition or inheritance when it communicates the design more clearly.

## 7. Quick Interview Summary

- **Category:** Structural design pattern.
- **Core idea:** Separate abstraction from implementation.
- **Main goal:** Let both hierarchies evolve independently.
- **Key relationship:** Abstraction has an Implementor.
- **Main trade-off:** Independent extensibility versus additional abstractions.
- **Remember:** Bridge separates two dimensions; Strategy swaps an algorithm; Adapter reconciles incompatible interfaces.

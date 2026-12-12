# Command Design Pattern

**Short concept:** Encapsulates a request as an object so it can be queued, logged, retried, or undone.

## 1. Concept

Encapsulates a request as an object so it can be queued, logged, retried, or undone.

A remote-control button invokes a command object. The command calls an operation on the Light receiver, so the remote does not need to know the light's implementation.

## 2. Explanation

A remote-control button invokes a command object. The command calls an operation on the Light receiver, so the remote does not need to know the light's implementation.

### How does it work?

1. Identify the objects and responsibilities involved.
2. Define the abstraction or collaboration contract.
3. Implement the concrete participants and connect them.
4. Let the client use the abstraction instead of depending on implementation details.

### Concept diagram

![Command Design Pattern](../diagram-images/command.png)

## 3. Java Implementation

The following is one focused Java example demonstrating the pattern.

```java
interface Command { void execute(); }
class Light {
    void turnOn() { System.out.println("Light is ON"); }
}
class TurnOnCommand implements Command {
    private final Light light;
    TurnOnCommand(Light light) { this.light = light; }
    public void execute() { light.turnOn(); }
}
class RemoteControl {
    private Command command;
    void setCommand(Command c) { command = c; }
    void pressButton() { command.execute(); }
}
public class Main {
    public static void main(String[] args) {
        Light light = new Light();
        RemoteControl remote = new RemoteControl();
        remote.setCommand(new TurnOnCommand(light));
        remote.pressButton();
    }
}
```

**Expected output:**

```text
Light is ON
```

## 4. Advantages (Positive)

- Separates invoker from receiver.
- Commands can be queued, logged, or retried.
- Supports undo when prior state is retained.

## 5. Disadvantages (Negative)

- Creates many small command classes.
- Undo is difficult for irreversible operations.
- Retry and failure semantics need careful design.

## 6. Interview Questions and Trade-offs

### Q1. Command vs Strategy?

**Answer:** Command represents a request/action and may carry execution metadata. Strategy represents an interchangeable algorithm.

### Q2. Participants?

**Answer:** Command, ConcreteCommand, Receiver, Invoker, and Client.

### Q3. How implement undo?

**Answer:** Store prior state or the information needed to reverse an action; some operations need compensating commands.

### Q4. Main trade-off?

**Answer:** Decoupled, queueable operations versus additional objects and history complexity.

## 7. Real-world use cases

Remote controls, job queues, transaction actions, and undo/redo workflows.

## 8. Interview Trade-off Summary

| Consideration | Guidance |
|---|---|
| When it fits | Encapsulates a request as an object so it can be queued, logged, retried, or undone. |
| Main benefit | Separates invoker from receiver. |
| Main trade-off | Creates many small command classes. |

## 9. Key Takeaways

- Encapsulates a request as an object so it can be queued, logged, retried, or undone.
- Keep the pattern focused on its intended responsibility.
- Choose the simplest design that meets the requirement; patterns should reduce complexity, not add it.

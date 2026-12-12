# Mediator Design Pattern

**Short concept:** Centralizes communication between collaborating objects so they do not reference each other directly.

## 1. Concept

Centralizes communication between collaborating objects so they do not reference each other directly.

In a group chat, users send messages to a chat-room mediator, which distributes them. Users do not need direct references to every other user.

## 2. Explanation

In a group chat, users send messages to a chat-room mediator, which distributes them. Users do not need direct references to every other user.

### How does it work?

1. Identify the objects and responsibilities involved.
2. Define the abstraction or collaboration contract.
3. Implement the concrete participants and connect them.
4. Let the client use the abstraction instead of depending on implementation details.

### Concept diagram

![Mediator Design Pattern](../diagram-images/mediator.png)

## 3. Java Implementation

The following is one focused Java example demonstrating the pattern.

```java
import java.util.ArrayList;
import java.util.List;
interface ChatMediator { void send(String message, User sender); }
class ChatRoom implements ChatMediator {
    private final List<User> users = new ArrayList<>();
    void addUser(User user) { users.add(user); }
    public void send(String message, User sender) {
        for (User user : users)
            if (user != sender) user.receive(message);
    }
}
class User {
    private final String name;
    private final ChatMediator mediator;
    User(String name, ChatMediator mediator) { this.name = name; this.mediator = mediator; }
    void send(String message) { mediator.send(name + ": " + message, this); }
    void receive(String message) { System.out.println(name + " received: " + message); }
}
public class Main {
    public static void main(String[] args) {
        ChatRoom room = new ChatRoom();
        User alice = new User("Alice", room);
        User bob = new User("Bob", room);
        room.addUser(alice); room.addUser(bob);
        alice.send("Hello!");
    }
}
```

**Expected output:**

```text
Bob received: Alice: Hello!
```

## 4. Advantages (Positive)

- Reduces direct dependencies between colleagues.
- Centralizes coordination rules.
- Colleagues are easier to reuse independently.

## 5. Disadvantages (Negative)

- Mediator can become a god object.
- Central coordination can be a bottleneck.
- Communication can be harder to trace.

## 6. Interview Questions and Trade-offs

### Q1. Mediator vs Observer?

**Answer:** Observer notifies subscribers of changes. Mediator coordinates interactions and rules among peer objects.

### Q2. Mediator vs Facade?

**Answer:** Facade simplifies access to a subsystem. Mediator coordinates communication among collaborating objects.

### Q3. How avoid a god mediator?

**Answer:** Split responsibilities into cohesive mediators or domain services.

### Q4. Main trade-off?

**Answer:** Less peer coupling versus concentrated coordination complexity.

## 7. Real-world use cases

Chat rooms, UI component coordination, and workflow orchestration.

## 8. Interview Trade-off Summary

| Consideration | Guidance |
|---|---|
| When it fits | Centralizes communication between collaborating objects so they do not reference each other directly. |
| Main benefit | Reduces direct dependencies between colleagues. |
| Main trade-off | Mediator can become a god object. |

## 9. Key Takeaways

- Centralizes communication between collaborating objects so they do not reference each other directly.
- Keep the pattern focused on its intended responsibility.
- Choose the simplest design that meets the requirement; patterns should reduce complexity, not add it.

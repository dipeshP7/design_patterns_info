# State Design Pattern

**Short concept:** Allows an object to change its behavior when its internal state changes.

## 1. Concept

Allows an object to change its behavior when its internal state changes.

A media player has Playing and Paused states. The same play request has a different effect depending on the current state, so state objects hold the behavior instead of large conditionals.

## 2. Explanation

A media player has Playing and Paused states. The same play request has a different effect depending on the current state, so state objects hold the behavior instead of large conditionals.

### How does it work?

1. Identify the objects and responsibilities involved.
2. Define the abstraction or collaboration contract.
3. Implement the concrete participants and connect them.
4. Let the client use the abstraction instead of depending on implementation details.

### Concept diagram

![State Design Pattern](../diagram-images/state.png)

## 3. Java Implementation

The following is one focused Java example demonstrating the pattern.

```java
interface PlayerState { void pressPlay(MediaPlayer player); }
class PlayingState implements PlayerState {
    public void pressPlay(MediaPlayer p) {
        System.out.println("Pausing playback");
        p.setState(new PausedState());
    }
}
class PausedState implements PlayerState {
    public void pressPlay(MediaPlayer p) {
        System.out.println("Resuming playback");
        p.setState(new PlayingState());
    }
}
class MediaPlayer {
    private PlayerState state = new PausedState();
    void setState(PlayerState s) { state = s; }
    void pressPlay() { state.pressPlay(this); }
}
public class Main {
    public static void main(String[] args) {
        MediaPlayer player = new MediaPlayer();
        player.pressPlay();
        player.pressPlay();
    }
}
```

**Expected output:**

```text
Resuming playback
Pausing playback
```

## 4. Advantages (Positive)

- Removes state-dependent conditionals from context.
- Localizes behavior for each state.
- Makes transitions explicit.

## 5. Disadvantages (Negative)

- Introduces a class for each state.
- Transitions can become distributed.
- May be excessive for simple state models.

## 6. Interview Questions and Trade-offs

### Q1. State vs Strategy?

**Answer:** Both delegate behavior. Strategy varies an algorithm; State represents an object's condition and often controls transitions.

### Q2. Who controls transitions?

**Answer:** The context or concrete states can own transitions; use one consistent approach.

### Q3. Can states be singletons?

**Answer:** Yes, if stateless; avoid shared state objects with per-context mutable data.

### Q4. Main trade-off?

**Answer:** Clear state-specific behavior versus more classes and distributed transition logic.

## 7. Real-world use cases

Order lifecycle, media players, vending machines, and workflow states.

## 8. Interview Trade-off Summary

| Consideration | Guidance |
|---|---|
| When it fits | Allows an object to change its behavior when its internal state changes. |
| Main benefit | Removes state-dependent conditionals from context. |
| Main trade-off | Introduces a class for each state. |

## 9. Key Takeaways

- Allows an object to change its behavior when its internal state changes.
- Keep the pattern focused on its intended responsibility.
- Choose the simplest design that meets the requirement; patterns should reduce complexity, not add it.

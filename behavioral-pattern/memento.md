# Memento Design Pattern

**Short concept:** Captures an object's internal state so it can be restored later without exposing its internals.

## 1. Concept

Captures an object's internal state so it can be restored later without exposing its internals.

A text editor can create a snapshot before an edit. A history caretaker stores snapshots, while the editor controls saving and restoration.

## 2. Explanation

A text editor can create a snapshot before an edit. A history caretaker stores snapshots, while the editor controls saving and restoration.

### How does it work?

1. Identify the objects and responsibilities involved.
2. Define the abstraction or collaboration contract.
3. Implement the concrete participants and connect them.
4. Let the client use the abstraction instead of depending on implementation details.

### Concept diagram

![Memento Design Pattern](../diagram-images/memento.png)

## 3. Java Implementation

The following is one focused Java example demonstrating the pattern.

```java
import java.util.ArrayDeque;
import java.util.Deque;
class TextEditor {
    private String content = "";
    void write(String text) { content += text; }
    Memento save() { return new Memento(content); }
    void restore(Memento m) { content = m.content; }
    void show() { System.out.println(content); }
    static class Memento {
        private final String content;
        private Memento(String content) { this.content = content; }
    }
}
class History {
    private final Deque<TextEditor.Memento> snapshots = new ArrayDeque<>();
    void save(TextEditor editor) { snapshots.push(editor.save()); }
    void undo(TextEditor editor) {
        if (!snapshots.isEmpty()) editor.restore(snapshots.pop());
    }
}
public class Main {
    public static void main(String[] args) {
        TextEditor editor = new TextEditor();
        History history = new History();
        editor.write("Hello"); history.save(editor);
        editor.write(" World"); editor.show();
        history.undo(editor); editor.show();
    }
}
```

**Expected output:**

```text
Hello World
Hello
```

## 4. Advantages (Positive)

- Supports undo, rollback, and checkpoints.
- Preserves originator encapsulation.
- Caretaker need not understand snapshot contents.

## 5. Disadvantages (Negative)

- Snapshots can consume substantial memory.
- Frequent snapshots affect performance.
- Complex object graphs can be hard to snapshot safely.

## 6. Interview Questions and Trade-offs

### Q1. Memento vs Command undo?

**Answer:** Memento restores snapshots. Command undo reverses an action using stored information; they can be combined.

### Q2. Participants?

**Answer:** Originator creates/restores, Memento stores snapshot, Caretaker manages history.

### Q3. How reduce memory?

**Answer:** Use deltas, persistent data structures, compression, or bounded history.

### Q4. Main trade-off?

**Answer:** Restoration without exposing internals versus snapshot memory and management cost.

## 7. Real-world use cases

Text editor undo, game save points, and draft/version restoration.

## 8. Interview Trade-off Summary

| Consideration | Guidance |
|---|---|
| When it fits | Captures an object's internal state so it can be restored later without exposing its internals. |
| Main benefit | Supports undo, rollback, and checkpoints. |
| Main trade-off | Snapshots can consume substantial memory. |

## 9. Key Takeaways

- Captures an object's internal state so it can be restored later without exposing its internals.
- Keep the pattern focused on its intended responsibility.
- Choose the simplest design that meets the requirement; patterns should reduce complexity, not add it.

# Flyweight Pattern

### Small heading — Save memory by sharing common object state.

## 1. Concept

The **Flyweight Pattern** is a structural design pattern that reduces memory usage by sharing common, reusable object state across many objects instead of storing duplicate data in every instance.

It separates state into:

- **Intrinsic state:** Shared, relatively stable data stored inside the flyweight.
- **Extrinsic state:** Context-specific data supplied by the client when the flyweight is used.

**Easy way to remember:** If thousands of trees use the same species data, store the shared species information once and keep each tree's position separately.

## 2. Explanation

Imagine a map application displaying thousands of trees. Each tree has a species, color, and shape, but also has its own coordinates.

Creating a full object with all this repeated data for every tree wastes memory.

With Flyweight:

1. `TreeType` is the Flyweight containing intrinsic state such as name, color, and texture.
2. `TreeFactory` stores and reuses shared `TreeType` instances.
3. `Tree` is the context holding extrinsic state such as x and y coordinates.
4. Many Tree objects can refer to the same TreeType.

The shared flyweight should be immutable or otherwise safely shared. Context-specific values should not be stored in the shared object.

## 3. Java Code Example

```java
import java.util.HashMap;
import java.util.Map;

// Flyweight: shared intrinsic state
final class TreeType {
    private final String name;
    private final String color;

    public TreeType(String name, String color) {
        this.name = name;
        this.color = color;
    }

    public void draw(int x, int y) {
        System.out.println(
            "Drawing " + name + " tree in " + color
            + " at (" + x + ", " + y + ")"
        );
    }
}

// Flyweight Factory
class TreeFactory {
    private static final Map<String, TreeType> CACHE = new HashMap<>();

    public static TreeType getTreeType(String name, String color) {
        String key = name + ":" + color;

        return CACHE.computeIfAbsent(
            key,
            k -> new TreeType(name, color)
        );
    }

    public static int getCachedTypeCount() {
        return CACHE.size();
    }
}

// Context: extrinsic state
class Tree {
    private final int x;
    private final int y;
    private final TreeType type;

    public Tree(int x, int y, TreeType type) {
        this.x = x;
        this.y = y;
        this.type = type;
    }

    public void draw() {
        type.draw(x, y);
    }
}

// Client
public class FlyweightPatternDemo {
    public static void main(String[] args) {
        TreeType oakType =
            TreeFactory.getTreeType("Oak", "Green");

        TreeType anotherOakType =
            TreeFactory.getTreeType("Oak", "Green");

        Tree tree1 = new Tree(10, 20, oakType);
        Tree tree2 = new Tree(30, 40, anotherOakType);

        tree1.draw();
        tree2.draw();

        System.out.println(
            "Same shared type: " + (oakType == anotherOakType)
        );

        System.out.println(
            "Cached tree types: " + TreeFactory.getCachedTypeCount()
        );
    }
}
```

### Expected output

```text
Drawing Oak tree in Green at (10, 20)
Drawing Oak tree in Green at (30, 40)
Same shared type: true
Cached tree types: 1
```

### Runtime flow

1. The client requests an Oak tree type from the factory.
2. The factory creates and caches the type if it does not exist.
3. A second request for the same type reuses the cached object.
4. Each Tree stores its own coordinates but shares the same TreeType.
5. Drawing combines shared intrinsic state with the context's extrinsic state.

**Production note:** The static `HashMap` example is suitable for illustrating the idea, not every production workload. For concurrent access, use a concurrent cache or controlled initialization. Consider cache growth, eviction, and key design.

## 4. Concept Diagram

![Flyweight Pattern shared intrinsic and extrinsic state](./diagram-images/flyweight-pattern.png)

Multiple contexts share one flyweight object for intrinsic state while supplying their own extrinsic state when invoking it.

## 5. Positive and Negative Points

### Advantages

- **Lower memory usage:** Avoids duplicate copies of common state.
- **Object reuse:** A factory can reuse shared instances.
- **Scalability:** Useful when a very large number of similar logical objects exist.
- **Centralized sharing:** A factory manages creation and reuse.
- **Clear state separation:** Distinguishes shared data from per-instance context.

### Disadvantages

- **More complex design:** Intrinsic and extrinsic state must be identified correctly.
- **Client responsibility:** Context-specific data must be supplied when needed.
- **Thread-safety concerns:** Shared flyweights must be safe for concurrent use.
- **Cache management:** Factories may need eviction or bounded storage.
- **Limited benefit:** If objects are few or shared state is small, the extra complexity may not be worthwhile.

## 6. Interview Trade-off Questions with Answers

### Q1. Why use Flyweight?

**Answer:** To reduce memory consumption when a large number of objects share repeated state. Instead of storing duplicate intrinsic data, objects reuse a shared flyweight.

**Trade-off:** Memory savings come at the cost of separating state and managing shared instances.

### Q2. What is intrinsic state?

**Answer:** Intrinsic state is common, reusable data stored inside the flyweight, such as a tree species name, color, or texture.

**Trade-off:** It is memory-efficient, but should not contain per-context values that differ between users or objects.

### Q3. What is extrinsic state?

**Answer:** Extrinsic state varies by context and is passed by the client when using the flyweight, such as each tree's coordinates.

**Trade-off:** The flyweight remains reusable, but callers must manage and supply the extra context.

### Q4. Flyweight vs Singleton?

**Answer:** Singleton ensures one instance of a particular class is made available through a controlled access point. Flyweight shares instances representing reusable intrinsic state, often with many distinct keys.

**Trade-off:** A Flyweight factory can manage many shared instances; Singleton is about instance uniqueness.

### Q5. Flyweight vs Object Pool?

**Answer:** Flyweight shares reusable state among many logical objects. Object Pool reuses a limited set of objects that are checked out and returned, often because creation is expensive.

**Trade-off:** Flyweight instances are typically shared simultaneously and should be safe to share; pooled objects are usually leased to one borrower at a time.

### Q6. How do you make Flyweight thread-safe?

**Answer:** Make shared flyweight state immutable and use a thread-safe factory/cache, such as `ConcurrentHashMap.computeIfAbsent()` where appropriate.

**Trade-off:** Thread-safe creation avoids races, but cache contention and memory growth still need consideration.

### Q7. Where is Flyweight used in real systems?

**Answer:** Text rendering (shared glyph/font data), game engines (shared tree or particle definitions), icon registries, and systems with many repeated immutable values.

**Trade-off:** It is valuable when shared state is substantial and repeated at scale.

### Q8. How do you decide whether Flyweight is worth using?

**Answer:** Estimate object count, duplicated memory, proportion of shared state, allocation rate, and expected cache overhead. Measure with profiling before and after.

**Trade-off:** A design that saves memory theoretically may not improve real performance if lookup and indirection costs dominate.

### Q9. Can Flyweight objects be mutable?

**Answer:** They can be, but shared mutable state is dangerous because one client can affect others. Prefer immutable flyweights; keep changing state in each context.

**Trade-off:** Immutability makes sharing safer, but may require creating a new flyweight when shared attributes change.

### Q10. What are common Flyweight implementation mistakes?

**Answer:** Putting context-specific data inside the shared object, using an unbounded cache without considering cardinality, building incorrect cache keys, or sharing mutable objects unsafely.

**Trade-off:** Correct state separation and cache policy are essential for the memory benefit to outweigh the complexity.

## 7. Quick Interview Summary

- **Category:** Structural design pattern.
- **Core idea:** Share common intrinsic state across many logical objects.
- **Main goal:** Reduce memory usage.
- **Key roles:** Flyweight, Concrete Flyweight, Flyweight Factory, Context, Client.
- **Main trade-off:** Memory savings versus state separation, cache management, and sharing complexity.
- **Remember:** Intrinsic state is shared; extrinsic state is supplied by the context.

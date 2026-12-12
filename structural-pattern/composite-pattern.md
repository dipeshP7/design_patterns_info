# Composite Pattern

### Small heading — Treat individual objects and groups uniformly.

## 1. Concept

The **Composite Pattern** is a structural design pattern that composes objects into tree structures to represent part-whole hierarchies. It lets clients treat individual objects (leaves) and groups of objects (composites) through the same component interface.

**Easy way to remember:** A file and a folder can both be treated as a file-system item, even though a folder contains other items.

## 2. Explanation

Consider a file system:

- A `File` is an individual item and has no children.
- A `Folder` can contain files and other folders.
- Both expose a common operation such as `show()`.

The pattern has three roles:

1. `FileSystemItem` is the Component interface.
2. `File` is a Leaf. It performs its operation directly.
3. `Folder` is a Composite. It stores child components and delegates the operation to each child.
4. The client calls `show()` without needing to distinguish between a file and a folder.

This naturally supports recursive tree structures.

## 3. Java Code Example

```java
import java.util.ArrayList;
import java.util.List;

// Component
interface FileSystemItem {
    void show(String indent);
}

// Leaf
class File implements FileSystemItem {
    private final String name;

    public File(String name) {
        this.name = name;
    }

    @Override
    public void show(String indent) {
        System.out.println(indent + "File: " + name);
    }
}

// Composite
class Folder implements FileSystemItem {
    private final String name;
    private final List<FileSystemItem> children = new ArrayList<>();

    public Folder(String name) {
        this.name = name;
    }

    public void add(FileSystemItem item) {
        children.add(item);
    }

    public void remove(FileSystemItem item) {
        children.remove(item);
    }

    @Override
    public void show(String indent) {
        System.out.println(indent + "Folder: " + name);

        for (FileSystemItem child : children) {
            child.show(indent + "  ");
        }
    }
}

// Client
public class CompositePatternDemo {
    public static void main(String[] args) {
        FileSystemItem resume = new File("resume.pdf");
        FileSystemItem photo = new File("photo.png");

        Folder documents = new Folder("Documents");
        documents.add(resume);
        documents.add(photo);

        Folder root = new Folder("Root");
        root.add(documents);
        root.add(new File("readme.txt"));

        root.show("");
    }
}
```

### Expected output

```text
Folder: Root
  Folder: Documents
    File: resume.pdf
    File: photo.png
  File: readme.txt
```

### Runtime flow

1. The client creates leaf objects and composite folders.
2. It adds files and folders to parent folders.
3. The client calls `show()` on the root component.
4. Each folder recursively calls `show()` on its children.
5. Leaf objects perform the operation directly.

## 4. Concept Diagram

![Composite Pattern class structure](./diagram-images/composite-pattern.png)

The client uses the common component interface. A composite stores child components, which may themselves be leaves or other composites.

## 5. Positive and Negative Points

### Advantages

- **Uniform treatment:** Clients can work with leaves and composites through one abstraction.
- **Natural tree model:** Represents hierarchical structures cleanly.
- **Recursive operations:** Operations can be applied to an entire hierarchy.
- **Extensibility:** New leaf or composite types can be added.
- **Simpler clients:** Clients need less branching based on concrete types.

### Disadvantages

- **Common interface compromises:** Some operations make sense only for composites, such as `add()` and `remove()`.
- **Validation complexity:** Rules may be needed to prevent cycles or invalid parent-child relationships.
- **Harder restrictions:** A broad component interface may make it easy to build invalid structures.
- **Recursive cost:** Deep or large trees can cause performance or stack-depth issues.

## 6. Interview Trade-off Questions with Answers

### Q1. Why use Composite instead of separate File and Folder handling?

**Answer:** Without Composite, clients often need `instanceof` checks or separate code paths for files and folders. Composite gives both a common interface.

**Trade-off:** Client logic becomes simpler, but the component abstraction may expose operations that are not meaningful for every node.

### Q2. What is the difference between Leaf and Composite?

**Answer:** A Leaf is an individual object with no children. A Composite contains child components and delegates operations to them.

**Trade-off:** Both look uniform to the client, but their internal behavior is different.

### Q3. How do you prevent cycles in a composite tree?

**Answer:** Before adding a child, validate that the child is not the parent itself and is not an ancestor of the parent. Also consider enforcing single-parent ownership if required.

**Trade-off:** Validation adds complexity but prevents infinite recursion and invalid hierarchies.

### Q4. Should `add()` and `remove()` exist on the Component interface?

**Answer:** There are two common approaches. A transparent design puts child-management methods on the Component interface, but leaves may reject them. A safer design keeps these methods only on Composite, but clients may need to know the concrete type.

**Trade-off:** Transparency improves uniformity; safety improves type correctness.

### Q5. Composite vs Decorator?

**Answer:** Composite organizes objects into tree structures and treats groups like individual components. Decorator wraps one component to add responsibilities.

**Trade-off:** Both use recursive object references, but Composite represents hierarchy while Decorator represents layered behavior.

### Q6. How would you calculate the total size of a folder?

**Answer:** Add `size()` to the component interface. A File returns its own size, while a Folder sums the sizes of its children recursively.

**Trade-off:** This is elegant for tree operations, but repeated recursive calculations may be expensive; caching requires invalidation when the tree changes.

### Q7. Where is Composite used in real systems?

**Answer:** File systems, UI component trees, organization hierarchies, product category trees, and expression syntax trees.

**Trade-off:** It is a natural fit for part-whole hierarchies, but not every parent-child relationship needs a full Composite abstraction.

### Q8. How do you handle a very deep tree?

**Answer:** Consider iterative traversal with an explicit stack or queue instead of recursive calls. Also validate maximum depth if the domain requires it.

**Trade-off:** Iteration avoids call-stack limits but can make traversal code more verbose.

### Q9. Can a Composite have different child types?

**Answer:** Yes, if they implement the same component interface. For example, a folder can contain files and folders.

**Trade-off:** Flexibility is useful, but domain rules may need to restrict which component types can be nested.

### Q10. When should you avoid Composite?

**Answer:** Avoid it when the structure is flat, parent and child behavior is substantially different, or uniform operations cannot be defined meaningfully.

**Trade-off:** A simpler collection or explicit hierarchy may be easier to understand.

## 7. Quick Interview Summary

- **Category:** Structural design pattern.
- **Core idea:** Compose objects into tree structures.
- **Main goal:** Treat individual objects and groups uniformly.
- **Key roles:** Component, Leaf, Composite, Client.
- **Main trade-off:** Uniform recursive handling versus broad interfaces and hierarchy validation.
- **Remember:** Composite builds part-whole trees; Decorator adds layers around an object.

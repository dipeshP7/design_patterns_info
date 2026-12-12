# Iterator Design Pattern

**Short concept:** Provides sequential access to elements without exposing the collection's internal representation.

## 1. Concept

Provides sequential access to elements without exposing the collection's internal representation.

A playlist can expose an iterator so clients traverse songs without knowing whether storage uses an array, linked list, or another structure.

## 2. Explanation

A playlist can expose an iterator so clients traverse songs without knowing whether storage uses an array, linked list, or another structure.

### How does it work?

1. Identify the objects and responsibilities involved.
2. Define the abstraction or collaboration contract.
3. Implement the concrete participants and connect them.
4. Let the client use the abstraction instead of depending on implementation details.

### Concept diagram

![Iterator Design Pattern](../diagram-images/iterator.png)

## 3. Java Implementation

The following is one focused Java example demonstrating the pattern.

```java
import java.util.NoSuchElementException;
interface SimpleIterator<T> {
    boolean hasNext();
    T next();
}
class Playlist {
    private final String[] songs;
    Playlist(String... songs) { this.songs = songs; }
    SimpleIterator<String> iterator() {
        return new SimpleIterator<String>() {
            private int index;
            public boolean hasNext() { return index < songs.length; }
            public String next() {
                if (!hasNext()) throw new NoSuchElementException();
                return songs[index++];
            }
        };
    }
}
public class Main {
    public static void main(String[] args) {
        Playlist p = new Playlist("Song A", "Song B", "Song C");
        SimpleIterator<String> it = p.iterator();
        while (it.hasNext()) System.out.println(it.next());
    }
}
```

**Expected output:**

```text
Song A
Song B
Song C
```

## 4. Advantages (Positive)

- Hides collection representation.
- Provides uniform traversal.
- Supports multiple independent traversals.

## 5. Disadvantages (Negative)

- Adds iterator objects and interfaces.
- Concurrent structural modification needs care.
- Custom iterators may duplicate library functionality.

## 6. Interview Questions and Trade-offs

### Q1. Iterator vs Iterable in Java?

**Answer:** Iterable provides an iterator; Iterator represents traversal state and exposes hasNext() and next().

### Q2. Why not expose a List?

**Answer:** Iterator hides the underlying structure and gives clients a traversal abstraction.

### Q3. What is fail-fast?

**Answer:** Many Java iterators best-effort detect structural modification and may throw ConcurrentModificationException; this is not synchronization.

### Q4. Main trade-off?

**Answer:** Uniform encapsulated traversal versus iterator complexity and modification rules.

## 7. Real-world use cases

Java collection traversal, playlists, tree traversal, and paginated data access.

## 8. Interview Trade-off Summary

| Consideration | Guidance |
|---|---|
| When it fits | Provides sequential access to elements without exposing the collection's internal representation. |
| Main benefit | Hides collection representation. |
| Main trade-off | Adds iterator objects and interfaces. |

## 9. Key Takeaways

- Provides sequential access to elements without exposing the collection's internal representation.
- Keep the pattern focused on its intended responsibility.
- Choose the simplest design that meets the requirement; patterns should reduce complexity, not add it.

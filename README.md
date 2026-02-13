# LRU Cache Implementation in Go

A simple and efficient implementation of a **Least Recently Used (LRU) Cache** in Go, demonstrating classic cache eviction algorithms using a combination of hash maps and doubly-linked lists.

## What is an LRU Cache?

An **LRU (Least Recently Used) Cache** is a data structure that stores a limited number of items. When the cache reaches its maximum capacity and a new item needs to be added, it automatically removes the **least recently used** item to make room.

### Real-World Use Cases

- **Web browser caching**: Store recently visited pages
- **Database query caching**: Cache frequently accessed query results
- **CDN (Content Delivery Network)**: Cache popular content closer to users
- **Operating systems**: Manage memory pages
- **API rate limiting**: Track and limit request rates

## How This Implementation Works

This LRU cache uses **three data structures** working together to achieve O(1) time complexity for all operations:

### 1. **Node** Structure
```go
type Node struct {
    Val   string  // The cached value
    Left  *Node   // Pointer to previous node in queue
    Right *Node   // Pointer to next node in queue
}
```
Each node is part of a doubly-linked list, allowing O(1) insertion and removal from any position.

### 2. **Queue** Structure (Doubly-Linked List)
```go
type Queue struct {
    Head   *Node  // Sentinel node at the start
    Tail   *Node  // Sentinel node at the end
    Length int    // Current number of items
}
```
The queue maintains the **access order** of items:
- **Most recently used** items are at the front (right after Head)
- **Least recently used** items are at the back (right before Tail)

### 3. **Hash Map**
```go
type Hash map[string]*Node
```
The hash map provides **O(1) lookup** by mapping keys directly to their nodes in the queue.

### 4. **Cache** Structure
```go
type Cache struct {
    Queue Queue  // Maintains LRU order
    Hash  Hash   // Provides fast lookups
}
```

## Algorithm

When an item is accessed (via `Check` method):

1. **Check if item exists** in the hash map:
   - **If YES (Cache Hit)**:
     - Remove the node from its current position in the queue
     - Move it to the front (most recently used position)
   - **If NO (Cache Miss)**:
     - Create a new node with the value

2. **Add the node** to the front of the queue

3. **Update the hash map** to point to this node

4. **Check cache capacity**:
   - If size exceeds limit (SIZE = 5):
     - Remove the node at the tail (least recently used)
     - Delete its entry from the hash map

## Code Flow Example

Given the cache size of **5**, let's trace the operations:

```
Operation: Check("Parrot")
→ Cache Miss: Add "Parrot"
Queue: [Parrot]

Operation: Check("Avocado")
→ Cache Miss: Add "Avocado"
Queue: [Avocado ↔ Parrot]

Operation: Check("Tree")
→ Cache Miss: Add "Tree"
Queue: [Tree ↔ Avocado ↔ Parrot]

Operation: Check("Potato")
→ Cache Miss: Add "Potato"
Queue: [Potato ↔ Tree ↔ Avocado ↔ Parrot]

Operation: Check("Tomato")
→ Cache Miss: Add "Tomato"
Queue: [Tomato ↔ Potato ↔ Tree ↔ Avocado ↔ Parrot]

Operation: Check("Tree")
→ Cache Hit: Move "Tree" to front
Queue: [Tree ↔ Tomato ↔ Potato ↔ Avocado ↔ Parrot]

Operation: Check("Dog")
→ Cache Miss: Add "Dog", Evict "Parrot" (least recent)
Queue: [Dog ↔ Tree ↔ Tomato ↔ Potato ↔ Avocado]
```

## Running the Project

### Prerequisites
- Go 1.24.4 or later

### Run the program
```bash
go run main.go
```

### Expected Output
```
Start Cache
add: Parrot
1 - [{Parrot}]
add: Avocado
2 - [{Avocado}<--->{Parrot}]
add: Tree
3 - [{Tree}<--->{Avocado}<--->{Parrot}]
add: Potato
4 - [{Potato}<--->{Tree}<--->{Avocado}<--->{Parrot}]
add: Tomato
5 - [{Tomato}<--->{Potato}<--->{Tree}<--->{Avocado}<--->{Parrot}]
remove: Tree
add: Tree
5 - [{Tree}<--->{Tomato}<--->{Potato}<--->{Avocado}<--->{Parrot}]
add: Dog
remove: Parrot
5 - [{Dog}<--->{Tree}<--->{Tomato}<--->{Potato}<--->{Avocado}]
```

## Visual Demonstration

This repository includes an **interactive HTML visualization** (`index.html`) that demonstrates how the LRU cache works in real-time:

- View the hash map and doubly-linked queue side by side
- See cache hits, misses, and evictions as they happen
- Track statistics (cache size, hits, misses, evictions)
- Run automated demos or manually test with your own keys

To view the visualization, simply open `index.html` in a web browser.

## Key Features

✅ **O(1) Time Complexity** for all operations (get, put, evict)  
✅ **Space Efficient** with minimal overhead  
✅ **Simple Implementation** using standard data structures  
✅ **Visual Demonstration** with interactive HTML page  
✅ **Console Output** showing each operation in real-time  

## Time Complexity

| Operation | Time Complexity |
|-----------|----------------|
| Check (Get/Put) | O(1) |
| Add to front | O(1) |
| Remove from anywhere | O(1) |
| Display | O(n) |

## Space Complexity

**O(n)** where n is the cache capacity (SIZE constant).

## Configuration

To change the cache size, modify the `SIZE` constant in `main.go`:

```go
const SIZE = 5  // Change this to your desired cache size
```

## License

This is an educational project demonstrating LRU cache implementation.

## Contributing

Feel free to fork, improve, and submit pull requests!

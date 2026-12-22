# Assignment 05: Custom LRU Cache

## Objective
Implement a fixed-capacity Least Recently Used (LRU) cache.

An LRU cache evicts the least recently accessed entry when inserting a new key would exceed capacity.

## Concepts
HashMap, doubly linked list, references, OOP, algorithmic complexity.

## Required API
```java
public class LruCache<K, V> {
    public LruCache(int capacity) { /* ... */ }
    public V get(K key) { /* ... */ }
    public void put(K key, V value) { /* ... */ }
    public int size() { /* ... */ }
}
```

## Behaviour
- `get(key)` returns the value if present and marks the entry as most recently used.
- A missing key returns `null` (or use Optional in a redesigned API).
- `put(key, value)` inserts or updates a key and marks it most recently used.
- If capacity is exceeded, evict the least recently used entry.
- Capacity must be positive; reject zero or negative capacity.

## Recommended data structure
- HashMap: key → linked-list node.
- Doubly linked list: most recently used at the front, least recently used at the back.
- Use sentinel head and tail nodes to simplify edge cases.

## Complexity target
- `get`: `O(1)` expected.
- `put`: `O(1)` expected.
- `size`: `O(1)`.

## Test scenario
Capacity = 2:
1. `put(1, A)`
2. `put(2, B)`
3. `get(1)` → A (key 1 becomes most recently used)
4. `put(3, C)` → key 2 is evicted
5. `get(2)` → missing
6. `get(3)` → C

## Acceptance criteria
- [ ] Capacity is enforced.
- [ ] Updating an existing key does not increase size.
- [ ] A successful get updates recency.
- [ ] Eviction removes the correct key from both structures.
- [ ] No stale map entries remain.
- [ ] Core operations meet the target complexity.

## Extension
Add a method to expose cache keys from most recently to least recently used. Do not expose internal mutable nodes.

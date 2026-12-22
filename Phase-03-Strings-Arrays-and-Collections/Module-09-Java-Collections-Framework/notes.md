# Module 09: Java Collections Framework

## 1. What is the Java Collections Framework?

The Java Collections Framework (JCF) provides interfaces, implementations, and algorithms for storing and processing groups of objects.

It helps developers avoid implementing common data structures from scratch.

Core areas:

- Interfaces: `List`, `Set`, `Queue`, `Deque`, and `Map`.
- Implementations: `ArrayList`, `HashSet`, `TreeSet`, `HashMap`, and others.
- Algorithms/utilities: `Collections` and `Arrays`.
- Iteration: `Iterator`, enhanced `for`, and streams.

`Map` is part of the framework but is not a subtype of the `Collection` interface.

## 2. Collection hierarchy overview

```text
Iterable
  └── Collection
      ├── List
      │   ├── ArrayList
      │   └── LinkedList
      ├── Set
      │   ├── HashSet
      │   ├── LinkedHashSet
      │   └── SortedSet
      │       └── NavigableSet
      │           └── TreeSet
      └── Queue
          ├── PriorityQueue
          └── Deque
              ├── ArrayDeque
              └── LinkedList

Map (separate hierarchy)
  ├── HashMap
  ├── LinkedHashMap
  ├── Hashtable
  └── SortedMap
      └── NavigableMap
          └── TreeMap
```

This is a simplified view of common interfaces and implementations.

## 3. Generics

Generics provide compile-time type safety.

```java
List<String> names = new ArrayList<>();
names.add("Aman");
// names.add(10); // compile-time error
String first = names.get(0);
```

Without generics, code may require casts and can fail at runtime.

Primitive types cannot be used as generic type arguments. Use wrapper classes:

- `int` → `Integer`
- `long` → `Long`
- `double` → `Double`
- `boolean` → `Boolean`
- `char` → `Character`

## 4. List

A `List` is an ordered collection that allows duplicates and supports positional access.

```java
List<String> names = new ArrayList<>();
names.add("Aman");
names.add("Riya");
names.add("Aman");

System.out.println(names.get(1)); // Riya
names.set(1, "Neha");
names.remove("Aman");
```

### ArrayList

- Resizable-array implementation.
- Fast indexed access: `O(1)`.
- Append is amortised `O(1)`.
- Insert/remove near the beginning or middle usually costs `O(n)` due to shifting.
- Allows duplicates and null elements.

Use it as the default general-purpose List when indexed access and iteration are common.

### LinkedList

- Doubly linked list implementation.
- Indexed access is `O(n)` because traversal is required.
- Adding/removing at either end is `O(1)` when using deque operations.
- Implements both `List` and `Deque`.
- Allows duplicates and null elements.

Do not assume LinkedList is automatically faster for insertions. Finding the position may still require `O(n)` traversal, and node allocation has overhead.

## 5. Set

A `Set` stores unique elements according to its equality/ordering rules.

### HashSet

- Hash-table-backed.
- No guaranteed iteration order.
- Average expected `O(1)` add, remove, and contains, assuming good hash distribution.
- Allows one null element.

```java
Set<Integer> ids = new HashSet<>();
ids.add(10);
ids.add(10);
System.out.println(ids.size()); // 1
```

### LinkedHashSet

- Maintains insertion iteration order.
- Expected average `O(1)` basic operations.
- Useful when uniqueness and predictable insertion order are both required.

### TreeSet

- Sorted set backed by a tree.
- Basic add, remove, and contains are `O(log n)`.
- Uses natural ordering or a Comparator.
- Does not allow null with natural ordering in normal use.
- Elements are unique according to comparison (`compareTo`/Comparator returns zero).

```java
Set<Integer> scores = new TreeSet<>();
scores.add(40);
scores.add(10);
scores.add(30);
System.out.println(scores); // [10, 30, 40]
```

## 6. Queue and Deque

A `Queue` typically processes elements in FIFO order.

```java
Queue<String> queue = new ArrayDeque<>();
queue.offer("A");
queue.offer("B");

System.out.println(queue.poll()); // A
System.out.println(queue.peek()); // B
```

Common queue method pairs:

| Operation | Throws on failure | Special value on failure |
|---|---|---|
| Insert | `add(e)` | `offer(e)` |
| Remove head | `remove()` | `poll()` |
| Examine head | `element()` | `peek()` |

Prefer `offer`, `poll`, and `peek` when failure/emptiness should be represented by a return value.

### Deque

A double-ended queue supports insertion and removal at both ends.

```java
Deque<Integer> deque = new ArrayDeque<>();
deque.offerFirst(10);
deque.offerLast(20);

System.out.println(deque.pollFirst()); // 10
System.out.println(deque.pollLast());  // 20
```

`ArrayDeque` is commonly preferred for stack and queue behaviour. It does not allow null elements.

### Stack

The legacy `Stack` class extends `Vector`. Prefer `Deque` for modern stack usage:

```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(10);
stack.push(20);

System.out.println(stack.pop());  // 20
System.out.println(stack.peek()); // 10
```

## 7. Map

A `Map` stores key-value pairs. Keys are unique according to the map's equality rules.

```java
Map<String, Integer> ages = new HashMap<>();
ages.put("Aman", 22);
ages.put("Riya", 21);

System.out.println(ages.get("Aman")); // 22
System.out.println(ages.getOrDefault("Neha", 0)); // 0
```

Useful methods:

- `put(key, value)`: insert or replace.
- `get(key)`: retrieve value or null if absent.
- `getOrDefault(key, defaultValue)`: retrieve with fallback.
- `containsKey(key)`: check key existence.
- `remove(key)`: remove mapping.
- `putIfAbsent(key, value)`: add only when no mapping exists.
- `replace(key, value)`: replace an existing mapping.
- `keySet()`, `values()`, `entrySet()`: views of map contents.
- `computeIfAbsent()`: compute and store a value when key is absent.

### HashMap

- Hash-table-based implementation.
- No guaranteed iteration order.
- Average expected `O(1)` get/put/remove under suitable hashing.
- Allows one null key and multiple null values.
- Not synchronised for concurrent mutation.

### LinkedHashMap

- Predictable iteration order, normally insertion order.
- Can be configured for access order.
- Useful for ordered maps and building an LRU cache.

### TreeMap

- Sorted by key.
- `O(log n)` get, put, and remove.
- Uses natural ordering or a Comparator.
- Null keys are not supported with natural ordering.

## 8. `equals()` and `hashCode()`

Hash-based collections rely on the equals/hashCode contract.

Rules:

1. If `a.equals(b)` is true, then `a.hashCode() == b.hashCode()` must be true.
2. Equal hash codes do not mean objects are equal.
3. If two objects are not equal, they may still have the same hash code.
4. If fields used by equals/hashCode change while an object is a key in a hash-based collection, lookup behaviour can break.

When creating a custom key class, override both methods consistently. Records are often convenient for immutable value keys.

```java
record EmployeeKey(int id) {}

Map<EmployeeKey, String> employees = new HashMap<>();
employees.put(new EmployeeKey(101), "Aman");
System.out.println(employees.get(new EmployeeKey(101))); // Aman
```

## 9. Comparable vs Comparator

### Comparable

Defines a class's natural ordering using `compareTo()`.

```java
class Student implements Comparable<Student> {
    private final int rollNumber;

    Student(int rollNumber) {
        this.rollNumber = rollNumber;
    }

    @Override
    public int compareTo(Student other) {
        return Integer.compare(this.rollNumber, other.rollNumber);
    }
}
```

### Comparator

Defines an external/custom ordering.

```java
Comparator<Student> byName =
        Comparator.comparing(Student::getName);

Comparator<Student> byMarks =
        Comparator.comparingInt(Student::getMarks).reversed();
```

Use `Integer.compare(a, b)` rather than `a - b`, which can overflow.

Chaining:

```java
Comparator<Employee> order =
        Comparator.comparing(Employee::getDepartment)
                  .thenComparing(Employee::getName)
                  .thenComparingInt(Employee::getId);
```

## 10. Iteration

```java
for (String name : names) {
    System.out.println(name);
}

Iterator<String> iterator = names.iterator();
while (iterator.hasNext()) {
    String name = iterator.next();
    if (name.isBlank()) {
        iterator.remove();
    }
}
```

Use an Iterator's `remove()` for supported removal during iteration. Modifying most collections structurally through another path during iteration can trigger `ConcurrentModificationException`.

Fail-fast behaviour is best-effort bug detection, not a concurrency guarantee.

## 11. `Collections` utility class

`Collections` provides static algorithms and wrappers for collections.

```java
List<Integer> values = new ArrayList<>(List.of(5, 1, 4));

Collections.sort(values);
Collections.reverse(values);
Collections.shuffle(values);

int min = Collections.min(values);
int max = Collections.max(values);
int count = Collections.frequency(values, 4);
```

`List.of(...)` creates an unmodifiable list. It rejects null elements. To get a mutable list:

```java
List<String> mutable = new ArrayList<>(List.of("A", "B"));
```

## 12. Big-O comparison

Typical expected complexities; actual performance depends on implementation, data distribution, and operation.

| Structure | Access/search | Add | Remove | Notes |
|---|---:|---:|---:|---|
| Array | index `O(1)`, search `O(n)` | fixed size | fixed size | contiguous indexed storage |
| ArrayList | index `O(1)`, search `O(n)` | end amortised `O(1)` | middle `O(n)` | common default List |
| LinkedList | index `O(n)` | ends `O(1)` | ends `O(1)` | node-based |
| HashSet | contains expected `O(1)` | expected `O(1)` | expected `O(1)` | no order guarantee |
| TreeSet | contains `O(log n)` | `O(log n)` | `O(log n)` | sorted |
| HashMap | get expected `O(1)` | put expected `O(1)` | expected `O(1)` | no order guarantee |
| TreeMap | get `O(log n)` | put `O(log n)` | `O(log n)` | sorted keys |
| PriorityQueue | peek `O(1)` | `O(log n)` | poll `O(log n)` | head has highest priority by ordering |

## 13. Choosing the right structure

| Requirement | Good starting choice |
|---|---|
| Ordered items, duplicates, frequent indexed reads | `ArrayList` |
| Unique items, order irrelevant | `HashSet` |
| Unique items, insertion order matters | `LinkedHashSet` |
| Unique sorted items | `TreeSet` |
| Key-value lookup, order irrelevant | `HashMap` |
| Key-value lookup, insertion order | `LinkedHashMap` |
| Sorted keys | `TreeMap` |
| FIFO processing | `ArrayDeque` |
| LIFO stack | `ArrayDeque` |
| Repeatedly retrieve smallest/largest priority item | `PriorityQueue` |

## 14. Streams: a brief introduction

Collections work with streams for declarative processing.

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);

List<Integer> evenSquares = numbers.stream()
        .filter(n -> n % 2 == 0)
        .map(n -> n * n)
        .toList();

System.out.println(evenSquares); // [4, 16]
```

`toList()` returns an unmodifiable list in modern Java. Use a collector such as `Collectors.toCollection(ArrayList::new)` when a mutable result is needed.

Do not use streams when a simple loop is clearer or when debugging/control flow becomes unnecessarily complicated.

## 15. Common mistakes

1. Assuming HashMap or HashSet has a stable iteration order.
2. Using a mutable object as a hash key and then changing equality fields.
3. Forgetting that Map is not a subtype of Collection.
4. Assuming LinkedList indexed access is constant time.
5. Using `==` instead of `equals()` for object values.
6. Removing directly from a collection inside an enhanced for loop.
7. Assuming `List.of()` returns a mutable list.
8. Using subtraction in a Comparator and risking overflow.
9. Expecting TreeSet to retain two elements that compare as equal.
10. Choosing a data structure without considering ordering, uniqueness, and access patterns.

## 16. Interview questions

**Q1. Difference between Collection and Collections?**  
`Collection` is an interface; `Collections` is a utility class with static methods.

**Q2. Is Map a Collection?**  
No. Map is a separate hierarchy.

**Q3. ArrayList vs LinkedList?**  
ArrayList has fast indexed access and efficient append; LinkedList has efficient end operations but slow indexed traversal.

**Q4. HashSet vs TreeSet?**  
HashSet offers expected constant-time basic operations without sorted order; TreeSet maintains sorted order with logarithmic operations.

**Q5. HashMap vs TreeMap?**  
HashMap has expected constant-time basic operations and no order guarantee; TreeMap sorts keys and has logarithmic operations.

**Q6. How does HashMap use hashCode and equals?**  
Hashing locates a bucket; equality distinguishes keys that share a bucket.

**Q7. Why override equals and hashCode together?**  
Hash-based collections require equal objects to have equal hash codes.

**Q8. Comparable vs Comparator?**  
Comparable defines natural order in the class; Comparator defines an external ordering.

**Q9. What is fail-fast iteration?**  
Many iterators detect unexpected structural modification and may throw ConcurrentModificationException. It is not a thread-safety mechanism.

**Q10. How can a Deque act as a stack?**  
Use `push`, `pop`, and `peek`.

**Q11. What is a PriorityQueue?**  
A heap-based queue where the head is the least element by natural ordering, or the highest-priority element according to a supplied Comparator.

**Q12. Does HashMap allow null?**  
The standard HashMap permits one null key and multiple null values.

## 17. Revision summary

- Select interfaces in variable declarations and implementations at construction.
- List = ordered, duplicates allowed; Set = uniqueness; Queue = processing order; Map = key-value mapping.
- Hash structures depend on equals/hashCode.
- Tree structures maintain ordering.
- Comparable = natural ordering; Comparator = custom ordering.
- Know average complexity and ordering guarantees before choosing a collection.

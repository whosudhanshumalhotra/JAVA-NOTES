# Module 09: Java Collections Framework - Practice Set

## Level 1: Core operations

1. Create an ArrayList of names. Add, update, remove, and search for a name.
2. Remove duplicate integers using HashSet.
3. Preserve insertion order while removing duplicates using LinkedHashSet.
4. Store student roll numbers and names in a HashMap.
5. Count word frequency using `Map<String, Integer>`.
6. Use a Queue to simulate customers waiting for service.
7. Use a Deque as a stack and reverse a sequence.
8. Sort strings alphabetically and in reverse order.

## Level 2: Comparators and maps

9. Create an Employee class and sort by salary.
10. Sort employees by department, then salary descending, then name.
11. Store students by roll number in a TreeMap.
12. Find the first non-repeating character using LinkedHashMap.
13. Find the top `k` most frequent numbers using a HashMap and PriorityQueue.
14. Group words by anagram signature using a Map.
15. Find common elements of two lists while preserving the first list's order.
16. Build a phone book with add, search, update, and delete operations.
17. Demonstrate why mutable keys are dangerous in HashMap.
18. Implement a custom immutable key with correct equals/hashCode.

## Level 3: Application-style tasks

19. **Inventory tracker:** map product ID to product details; update stock and search products.
20. **Task scheduler:** use PriorityQueue to process tasks by priority.
21. **Browser history:** use two Deques to model back and forward navigation.
22. **Leaderboard:** use a Map for player scores and a sorted view for ranking.
23. **LRU cache:** use LinkedHashMap in access-order mode or implement the structure using a HashMap plus doubly linked list.
24. **Department directory:** map each department to a list of employees.

## Complexity drill

For each operation, estimate complexity and explain the reason:

- `ArrayList.get(index)`
- `ArrayList.add(element)`
- `ArrayList.remove(index)`
- `HashSet.contains(value)`
- `TreeSet.add(value)`
- `HashMap.get(key)`
- `TreeMap.put(key, value)`
- `PriorityQueue.offer(value)`
- `PriorityQueue.poll()`

## Self-review

- [ ] I know the difference between List, Set, Queue, Deque, and Map.
- [ ] I can choose a suitable implementation for a requirement.
- [ ] I can write a Comparator without integer subtraction.
- [ ] I understand equals/hashCode.
- [ ] I can use an Iterator safely for removal.
- [ ] I can explain ordering and complexity guarantees.

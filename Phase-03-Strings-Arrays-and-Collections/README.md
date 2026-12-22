# Phase 03: Strings, Arrays and Collections

A practical, interview-focused Java 21 learning phase covering text processing, fixed-size data structures, and the Java Collections Framework.

## Learning outcomes

By the end of this phase, you should be able to:

- Explain Java `String` immutability, the String Pool, equality, and common string APIs.
- Solve string problems using loops, arrays, maps, and sets.
- Declare, initialize, traverse, search, copy, and sort arrays.
- Use multidimensional and jagged arrays.
- Choose suitable `List`, `Set`, `Queue`, and `Map` implementations.
- Explain hashing, ordering, comparators, iterators, generics, and collection complexity.
- Build small applications using clean Java classes and appropriate data structures.

## Prerequisites

- Java 21 and a working IDE (IntelliJ IDEA recommended).
- Familiarity with variables, loops, methods, classes, objects, and basic OOP.
- Ability to compile and run a simple Java program.

## Suggested study sequence

| Order | Work | Suggested time |
|---|---|---:|
| 1 | Module 07: Strings notes + practice | 2–3 days |
| 2 | Module 08: Arrays notes + practice | 2–3 days |
| 3 | Module 09: Collections notes + practice | 3–4 days |
| 4 | Practical assignments | 4–6 days |
| 5 | Revision and interview drills | 1 day |

## Folder guide

- `Module-07-Strings/notes.md`: concepts, examples, pitfalls, interview questions.
- `Module-07-Strings/practice.md`: coding exercises and expected behaviour.
- `Module-08-Arrays/notes.md`: array fundamentals, algorithms, complexity.
- `Module-08-Arrays/practice.md`: progressive array exercises.
- `Module-09-Java-Collections-Framework/notes.md`: collection hierarchy and implementations.
- `Module-09-Java-Collections-Framework/practice.md`: collection exercises.
- `Practical-Assignments/`: six mini-project specifications with acceptance criteria and implementation guidance.

## How to use this repository

1. Read one concept and type the example yourself. Do not only copy and paste.
2. Run the example, change an input, and observe the result.
3. Complete practice problems without looking at solutions first.
4. For each assignment, create a Maven or plain Java project inside its folder.
5. Commit progress in small, meaningful steps.

Suggested commit messages:

```text
docs: add string immutability notes
feat: implement character frequency counter
test: cover empty and duplicate array cases
refactor: extract employee sorting comparator
```

## Java conventions

- Use Java 21.
- Prefer descriptive names and small methods.
- Validate inputs at application boundaries.
- Use `equals()` for value equality, not `==`, unless reference identity is intended.
- State time and space complexity for non-trivial algorithms.
- Do not use a collection just because it is convenient; choose it based on required behaviour.

## Completion checklist

- [ ] I can explain String immutability and the String Pool.
- [ ] I can solve common string manipulation problems.
- [ ] I can work confidently with 1D and 2D arrays.
- [ ] I understand the difference between `ArrayList`, `LinkedList`, `HashSet`, `TreeSet`, `HashMap`, and `TreeMap`.
- [ ] I can use `Comparable` and `Comparator`.
- [ ] I can explain Big-O costs for common operations.
- [ ] I have completed all six practical assignments.
- [ ] I can explain my implementation choices in an interview.

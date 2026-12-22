# Assignment 03: Student Ranking System

## Objective
Build a student record manager that ranks students by academic performance.

## Concepts
Classes, encapsulation, ArrayList, Comparator, sorting, validation.

## Student fields
- `rollNumber` (unique integer)
- `name`
- `marks` (0–100)
- Optional: `department`

## Functional requirements
1. Add a student with validation.
2. Prevent duplicate roll numbers.
3. Display all students.
4. Search by roll number.
5. Update marks.
6. Rank students by marks descending.
7. Break ties by name ascending, then roll number ascending.
8. Display the top `k` students.

## Suggested design
- `Student`: immutable identity and validated fields; provide controlled mark update if needed.
- `StudentService`: add, find, update, rank.
- `Main`: menu and user interaction.

## Comparator
```java
Comparator<Student> ranking =
    Comparator.comparingInt(Student::getMarks).reversed()
              .thenComparing(Student::getName)
              .thenComparingInt(Student::getRollNumber);
```

## Acceptance criteria
- [ ] Roll numbers are unique.
- [ ] Marks outside 0–100 are rejected.
- [ ] Ranking is deterministic.
- [ ] Updating a student's marks changes their ranking.
- [ ] Empty student list is handled.

## Extension
Add grade calculation, average marks, and subject-wise results.

# Assignment 02: Remove Duplicates from Array

## Objective
Create a program that removes duplicate integer values while preserving first-occurrence order.

## Concepts
Arrays, loops, `LinkedHashSet`, copying, time/space complexity.

## Functional requirements
1. Accept an integer array.
2. Remove duplicates.
3. Preserve the order of first appearances.
4. Display original and resulting arrays.
5. Handle empty and single-element arrays.

## Example
Input: `[4, 2, 4, 1, 2, 5, 1]`  
Output: `[4, 2, 1, 5]`

## Implementation approaches
**Approach A: LinkedHashSet**
- Add each value to a LinkedHashSet.
- Convert the set to an array.
- Expected time: `O(n)`; extra space: `O(n)`.

**Approach B: Manual scan**
- For each element, check whether it has already been added to a result buffer.
- Worst-case time: `O(n²)`; extra space: `O(n)`.

## Acceptance criteria
- [ ] First occurrence order is preserved.
- [ ] No duplicates remain.
- [ ] Empty input is supported.
- [ ] Complexity is documented.

## Extension
Implement a version for a sorted array in-place, returning the new logical length.

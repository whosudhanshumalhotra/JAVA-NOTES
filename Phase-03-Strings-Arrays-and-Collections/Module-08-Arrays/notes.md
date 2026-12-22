# Module 08: Arrays

## 1. What is an array?

An array is an object that stores a fixed number of elements of one declared type. Elements are accessed by zero-based index.

```java
int[] marks = new int[5];
marks[0] = 85;
marks[1] = 90;

System.out.println(marks[0]); // 85
System.out.println(marks.length); // 5
```

The length is fixed after creation. Array elements can be updated.

## 2. Declaration, creation, and initialization

```java
int[] numbers;              // declaration
numbers = new int[3];       // creation
numbers[0] = 10;            // assignment

int[] values = {10, 20, 30}; // declaration + creation + initialization
int[] other = new int[]{1, 2, 3};
```

`length` is a field, not a method. Use `array.length`, not `array.length()`.

## 3. Default values

When an array is created, its elements receive default values.

| Element type | Default |
|---|---|
| `byte`, `short`, `int`, `long` | `0` |
| `float`, `double` | `0.0` |
| `char` | `'\u0000'` |
| `boolean` | `false` |
| Reference types | `null` |

Local variables themselves do not receive automatic default values; they must be definitely assigned before use.

## 4. Access and traversal

```java
int[] numbers = {4, 8, 12};

for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}

for (int number : numbers) {
    System.out.println(number);
}
```

Use the traditional `for` loop when the index is needed. Use the enhanced `for` loop for simple traversal.

## 5. Array bounds

Valid indexes are `0` through `length - 1`.

```java
int[] data = {10, 20, 30};
System.out.println(data[3]); // ArrayIndexOutOfBoundsException
```

Always check bounds when an index comes from user input or calculations.

## 6. Arrays are reference types

An array variable stores a reference to an array object.

```java
int[] first = {1, 2, 3};
int[] second = first;

second[0] = 99;
System.out.println(first[0]); // 99
```

Both variables refer to the same array. To create a separate copy:

```java
int[] copy1 = first.clone();
int[] copy2 = Arrays.copyOf(first, first.length);
int[] copy3 = new int[first.length];
System.arraycopy(first, 0, copy3, 0, first.length);
```

Add `import java.util.Arrays;` or `import java.util.*;`.

## 7. Passing arrays to methods

Java passes arguments by value. When an array is passed, the value copied is the reference.

```java
static void updateFirst(int[] values) {
    values[0] = 500; // modifies the shared array object
}

static void reassign(int[] values) {
    values = new int[]{7, 8, 9}; // only changes this local parameter
}
```

A method can mutate the referenced array, but reassigning its local parameter does not reassign the caller's variable.

## 8. Common utility methods: `Arrays`

```java
int[] data = {5, 2, 8, 1};

Arrays.sort(data);
System.out.println(Arrays.toString(data)); // [1, 2, 5, 8]

int index = Arrays.binarySearch(data, 5); // array must be sorted
int[] copy = Arrays.copyOf(data, 6);
Arrays.fill(copy, 0);
boolean same = Arrays.equals(data, new int[]{1, 2, 5, 8});
```

Important methods:

- `toString(array)`: readable one-dimensional output.
- `deepToString(array)`: readable nested array output.
- `sort(array)`: sorts in place.
- `binarySearch(array, key)`: searches a sorted array.
- `copyOf(array, newLength)`: creates a copy with requested length.
- `equals(a, b)`: compares corresponding elements.
- `deepEquals(a, b)`: compares nested array contents.
- `fill(array, value)`: fills elements with a value.
- `mismatch(a, b)`: returns the first differing index, or `-1` if equal.

`binarySearch()` returns a non-negative matching index when found. When not found, it returns a negative insertion-point encoding. Do not assume every negative result is simply `-1`.

## 9. Searching

### Linear search

```java
static int linearSearch(int[] array, int target) {
    for (int i = 0; i < array.length; i++) {
        if (array[i] == target) return i;
    }
    return -1;
}
```

Time: `O(n)`. Works on sorted or unsorted arrays.

### Binary search

```java
static int binarySearch(int[] array, int target) {
    int left = 0;
    int right = array.length - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (array[mid] == target) return mid;
        if (array[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

Time: `O(log n)`. Requires sorted input and a consistent ordering.

## 10. Basic array algorithms

### Find minimum and maximum

```java
static int[] minMax(int[] array) {
    if (array == null || array.length == 0) {
        throw new IllegalArgumentException("Array must not be empty");
    }

    int min = array[0];
    int max = array[0];

    for (int value : array) {
        if (value < min) min = value;
        if (value > max) max = value;
    }
    return new int[]{min, max};
}
```

Time: `O(n)`, extra space: `O(1)` excluding the two-value result.

### Reverse in place

```java
static void reverse(int[] array) {
    int left = 0;
    int right = array.length - 1;

    while (left < right) {
        int temp = array[left];
        array[left] = array[right];
        array[right] = temp;
        left++;
        right--;
    }
}
```

Time: `O(n)`, extra space: `O(1)`.

### Rotate right by `k`

A robust approach normalises `k` and uses reversal:

```java
static void rotateRight(int[] a, int k) {
    if (a == null || a.length == 0) return;
    k = ((k % a.length) + a.length) % a.length;

    reverseRange(a, 0, a.length - 1);
    reverseRange(a, 0, k - 1);
    reverseRange(a, k, a.length - 1);
}

static void reverseRange(int[] a, int left, int right) {
    while (left < right) {
        int temp = a[left];
        a[left++] = a[right];
        a[right--] = temp;
    }
}
```

Time: `O(n)`, extra space: `O(1)`.

## 11. Two-dimensional arrays

A 2D array is an array whose elements are references to other arrays.

```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6}
};

System.out.println(matrix[1][2]); // 6
```

Traverse using nested loops:

```java
for (int row = 0; row < matrix.length; row++) {
    for (int col = 0; col < matrix[row].length; col++) {
        System.out.print(matrix[row][col] + " ");
    }
    System.out.println();
}
```

Use `matrix[row].length`, not `matrix[0].length`, when rows may have different lengths.

## 12. Jagged arrays

Rows can have different lengths.

```java
int[][] jagged = new int[3][];
jagged[0] = new int[]{1, 2};
jagged[1] = new int[]{3, 4, 5};
jagged[2] = new int[]{6};
```

A Java 2D array is not necessarily a rectangular matrix.

## 13. Sorting

```java
int[] values = {9, 2, 7, 1};
Arrays.sort(values);
```

For object arrays, use a Comparator:

```java
String[] names = {"Ravi", "Aman", "Zoya"};
Arrays.sort(names, Comparator.reverseOrder());
```

Primitive arrays do not accept a Comparator overload. For custom sorting, use wrapper/object types or sort a collection.

## 14. Array vs ArrayList

| Array | ArrayList |
|---|---|
| Fixed length | Resizable |
| Can store primitives directly | Stores objects; primitives use wrappers |
| Built-in indexing | Built-in indexing and collection methods |
| `length` field | `size()` method |
| Can be multidimensional/jagged | Nested lists can model rows |
| Lower overhead for simple fixed data | More flexible for dynamic data |

## 15. Complexity reference

| Operation | Typical time |
|---|---:|
| Read/write by index | `O(1)` |
| Linear search | `O(n)` |
| Binary search on sorted array | `O(log n)` |
| Traverse | `O(n)` |
| Reverse in place | `O(n)` |
| Copy | `O(n)` |
| General comparison sort | `O(n log n)` |
| Insert/delete in middle | `O(n)` due to shifting |

## 16. Common mistakes

- Using `length()` instead of `length`.
- Accessing an invalid index.
- Comparing arrays with `==` when content equality is intended.
- Forgetting that assigning an array variable copies the reference.
- Calling binary search on an unsorted array.
- Assuming a 2D array must be rectangular.
- Sorting when the original order must be preserved.
- Forgetting empty-array handling in min/max algorithms.

## 17. Interview questions

**Q1. Are arrays objects in Java?**  
Yes. Arrays are objects and inherit from `Object`.

**Q2. Is array size fixed?**  
Yes, after the array object is created.

**Q3. What is the default value of an int array element?**  
Zero.

**Q4. Difference between `array.length` and `list.size()`?**  
`length` is an array field; `size()` is a collection method.

**Q5. Does Java support multidimensional arrays?**  
Yes, as arrays of arrays, including jagged arrays.

**Q6. Does assigning one array to another copy its elements?**  
No. It copies the reference.

**Q7. When can binary search be used?**  
When the data is sorted according to the same ordering used by the search.

**Q8. How do you compare array contents?**  
Use `Arrays.equals()` for one-dimensional arrays and `Arrays.deepEquals()` for nested arrays.

**Q9. Is an array passed by reference in Java?**  
Java is always pass-by-value. The copied value can be an object reference.

**Q10. Array or ArrayList?**  
Use an array for fixed-size data and `ArrayList` when the number of elements changes.

## 18. Revision summary

- Arrays are fixed-size objects with zero-based indexing.
- `length` is a field.
- Array assignment copies a reference, not the contents.
- Use `Arrays` utilities for common operations.
- Binary search requires sorted data.
- 2D arrays are arrays of arrays and can be jagged.
- State complexity and validate empty/null input where appropriate.

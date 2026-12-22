# Module 07: Strings

> **Java Core | Phase 3: Strings, Arrays and Collections**

## Table of Contents

1. String Fundamentals
2. String Immutability
3. String Pool
4. String Literals vs `new String()`
5. `==` vs `equals()`
6. Important String Methods
7. StringBuilder
8. StringBuffer
9. StringBuilder vs StringBuffer
10. Why Strings Are Immutable
11. String Concatenation Internally
12. Text Blocks
13. Important Interview Questions
14. Common Mistakes

---

## 1. String Fundamentals

A `String` in Java is an object that represents a sequence of characters.

- String belongs to the `java.lang` package.
- It is a class, not a primitive data type.
- Strings are immutable.
- String literals are stored in the String Pool.
- String implements `CharSequence`, `Comparable<String>` and `Serializable`.

**Declaration:**

```java
String name = "Java";
String language = new String("Java");
```

Both represent the same text, but their object creation and memory behaviour differ.

### String Internal Representation

In modern Java (Java 9 onwards), String uses:

- A `byte[]` array to store character data.
- A `coder` field to identify the encoding.
- A cached hash value for efficient hashing.

Java uses Compact Strings:

- Latin-1 encoding: 1 byte per character.
- UTF-16 encoding: 2 bytes per code unit.

This reduces memory usage for strings containing characters that fit in Latin-1.

**Important:** A Java `String` is not internally stored as a traditional `char[]` in modern Java.

---

## 2. String Immutability

Immutability means that an object's state cannot be changed after its creation.

Once a String object is created, its character sequence cannot be modified.

### Example

```java
String str = "Java";

str.concat(" Programming");

System.out.println(str);
```

**Output:**

```text
Java
```

Why?

`concat()` creates and returns a new String. It does not modify the original object.

To retain the result:

```java
String str = "Java";

str = str.concat(" Programming");

System.out.println(str);
```

**Output:**

```text
Java Programming
```

The variable now refers to the new String object.

### Important Point

String immutability applies to the object, not the reference variable.

```java
String str = "Java";
str = "Python";
```

This is valid because the reference is reassigned. The original String remains unchanged.

---

## 3. String Pool

The String Pool is a special storage area within the Java Heap where JVM maintains canonical String instances.

It helps reuse identical String literals and reduces unnecessary object creation.

### Example

```java
String s1 = "Java";
String s2 = "Java";

System.out.println(s1 == s2);
```

**Output:**

```text
true
```

Both references point to the same pooled String object.

### Memory Representation

```text
          String Pool
        +-------------+
        |   "Java"    |
        +-------------+
           ↑     ↑
           |     |
          s1    s2
```

### How String Pool Works

1. JVM encounters a String literal.
2. It checks whether an equivalent String already exists in the pool.
3. If it exists, the existing reference is reused.
4. Otherwise, a pooled String is created.

### intern() Method

The `intern()` method returns the canonical pooled representation of a String.

```java
String s1 = new String("Java");
String s2 = s1.intern();

String s3 = "Java";

System.out.println(s2 == s3);
```

**Output:**

```text
true
```

`intern()` returns the pooled reference.

**Interview Point:** Since Java 7, the String Pool is maintained in the Java Heap, rather than the old PermGen area.

---

## 4. String Literals vs new String()

There are two common ways to create String objects.

### A. String Literal

```java
String s1 = "Java";
```

- Uses the String Pool.
- Reuses an existing pooled object if available.
- More memory-efficient.

### B. Using new String()

```java
String s2 = new String("Java");
```

- Explicitly creates a new String object.
- The literal `"Java"` is also resolved through the pool.
- The newly created object is distinct from the pooled object.

### Comparison

| Feature | String Literal | new String() |
|---|---|---|
| Creation | Uses pool | Creates new object |
| Pool reuse | Yes | Constructor does not reuse the pooled object as its result |
| Memory | More efficient | Additional object |
| Equality | Content-based | Content-based |

### Example

```java
String s1 = "Java";
String s2 = "Java";
String s3 = new String("Java");

System.out.println(s1 == s2);
System.out.println(s1 == s3);
System.out.println(s1.equals(s3));
```

**Output:**

```text
true
false
true
```

---

## 5. == vs equals()

Both are used for comparison, but their behaviour is different.

### == Operator

- Compares primitive values when used with primitives.
- Compares object references when used with objects.
- Checks whether two references point to the same object.

### equals() Method

- Compares object content when the class provides an appropriate implementation.
- String overrides `equals()` to compare character sequences.

### Example

```java
String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```

**Output:**

```text
false
true
```

### Comparison Table

| `==` | `equals()` |
|---|---|
| Operator | Method |
| Compares references for objects | Compares content for String |
| Cannot be overridden | Can be overridden |
| Also works with primitives | Not applicable to primitives |

**Interview Tip:** Always use `equals()` when comparing String content.

### equalsIgnoreCase()

```java
String a = "JAVA";
String b = "java";

System.out.println(a.equalsIgnoreCase(b));
```

**Output:** `true`

---

## 6. Important String Methods

String provides several built-in methods for working with text.

### A. Length and Character Access

| Method | Purpose |
|---|---|
| `length()` | Returns the number of UTF-16 code units |
| `charAt(index)` | Returns character at an index |
| `toCharArray()` | Converts String into char array |
| `isEmpty()` | Checks whether length is zero |
| `isBlank()` | Checks whether String is empty or contains only whitespace |

```java
String str = "Java";

System.out.println(str.length());       // 4
System.out.println(str.charAt(0));      // J
System.out.println(str.isEmpty());      // false
System.out.println(str.toCharArray());  // [J, a, v, a]
```

**Note:** `length()` counts UTF-16 code units, not necessarily Unicode code points or user-perceived characters.

### B. Comparison Methods

| Method | Purpose |
|---|---|
| `equals()` | Compares content |
| `equalsIgnoreCase()` | Compares ignoring case |
| `compareTo()` | Lexicographical comparison |
| `compareToIgnoreCase()` | Lexicographical comparison ignoring case |
| `startsWith()` | Checks starting sequence |
| `endsWith()` | Checks ending sequence |
| `contains()` | Checks whether a sequence exists |

```java
String a = "Java";
String b = "Python";

System.out.println(a.equals(b));          // false
System.out.println(a.startsWith("Ja"));   // true
System.out.println(a.endsWith("va"));     // true
System.out.println(a.contains("av"));     // true
System.out.println(a.compareTo(b));       // Positive value
```

`compareTo()` returns:

- `0`: Both strings are equal.
- Negative: First String is lexicographically smaller.
- Positive: First String is lexicographically greater.

It does not guarantee only `-1`, `0` or `1`.

### C. Modification and Transformation Methods

These methods return new String objects when the result differs.

| Method | Purpose |
|---|---|
| `toUpperCase()` | Converts to uppercase |
| `toLowerCase()` | Converts to lowercase |
| `trim()` | Removes leading/trailing characters with code points ≤ U+0020 |
| `strip()` | Removes leading/trailing Unicode whitespace |
| `substring()` | Extracts a portion |
| `replace()` | Replaces characters or literal sequences |
| `replaceAll()` | Replaces regex matches |
| `replaceFirst()` | Replaces first regex match |
| `concat()` | Joins strings |
| `repeat()` | Repeats a String |
| `indent()` | Adjusts line indentation |
| `stripIndent()` | Removes common indentation |

```java
String str = "  Java Programming  ";

System.out.println(str.toUpperCase());
System.out.println(str.toLowerCase());
System.out.println(str.trim());
System.out.println(str.strip());
System.out.println(str.substring(2, 6));
System.out.println(str.replace("Java", "Python"));
```

### D. Searching Methods

| Method | Purpose |
|---|---|
| `indexOf()` | Finds first occurrence |
| `lastIndexOf()` | Finds last occurrence |
| `matches()` | Checks full String against regex |
| `split()` | Splits String using regex |

```java
String str = "Java Programming Java";

System.out.println(str.indexOf("Java"));      // 0
System.out.println(str.lastIndexOf("Java"));  // 17
System.out.println(str.matches(".*Java.*"));  // true
```

### E. Joining Strings

```java
String result = String.join("-", "Java", "Python", "SQL");

System.out.println(result);
```

**Output:**

```text
Java-Python-SQL
```

### Important: split()

```java
String str = "Java,Python,SQL";

String[] languages = str.split(",");

for (String language : languages) {
    System.out.println(language);
}
```

**Output:**

```text
Java
Python
SQL
```

Remember: `split()` accepts a regular expression, not a plain delimiter in every case.

---

## 7. StringBuilder

`StringBuilder` is a mutable sequence of characters.

Unlike String, it allows modification of the existing object without creating a new String for every operation.

It is generally preferred for repeated String modifications in single-threaded code.

### Example

```java
StringBuilder sb = new StringBuilder("Java");

sb.append(" Programming");
sb.insert(4, " Language");

System.out.println(sb);
```

**Output:**

```text
Java Language Programming
```

### Important Methods

| Method | Purpose |
|---|---|
| `append()` | Adds content at the end |
| `insert()` | Inserts content at an index |
| `replace()` | Replaces a range |
| `delete()` | Deletes a range |
| `deleteCharAt()` | Deletes a character |
| `reverse()` | Reverses the sequence |
| `charAt()` | Returns a character |
| `setCharAt()` | Modifies a character |
| `length()` | Returns current length |
| `capacity()` | Returns current capacity |
| `ensureCapacity()` | Ensures minimum capacity |
| `toString()` | Converts to String |

### Example: Reverse a String

```java
StringBuilder sb = new StringBuilder("Java");

sb.reverse();

System.out.println(sb);
```

**Output:**

```text
avaJ
```

### Length vs Capacity

- `length()` = Number of characters currently stored.
- `capacity()` = Available storage capacity before expansion is required.

```java
StringBuilder sb = new StringBuilder();

System.out.println(sb.length());    // 0
System.out.println(sb.capacity());  // 16
```

The default capacity of an empty StringBuilder is 16.

When capacity is insufficient, it expands automatically. A commonly used growth formula is:

```text
New Capacity = Old Capacity * 2 + 2
```

---

## 8. StringBuffer

`StringBuffer` is a mutable sequence of characters, similar to StringBuilder.

Its main difference is synchronization.

- Methods are synchronized.
- Designed for thread-safe access to its individual operations.
- Generally slower than StringBuilder due to synchronization overhead.
- Useful when multiple threads share and modify the same buffer.

### Example

```java
StringBuffer sb = new StringBuffer("Java");

sb.append(" Programming");

System.out.println(sb);
```

**Output:**

```text
Java Programming
```

### Important Methods

StringBuffer supports methods similar to StringBuilder:

- `append()`
- `insert()`
- `replace()`
- `delete()`
- `reverse()`
- `capacity()`
- `length()`
- `toString()`

**Interview Point:** Synchronization of individual StringBuffer methods does not automatically make a multi-operation sequence atomic.

---

## 9. StringBuilder vs StringBuffer vs String

| Feature | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutability | Immutable | Mutable | Mutable |
| Thread safety | Immutable state | Not synchronized | Synchronized methods |
| Performance for repeated modification | Poorer | Generally fastest | Synchronization overhead |
| Memory behaviour | New objects when changed | Modifies existing buffer | Modifies existing buffer |
| Best use | Fixed text | Single-threaded modifications | Shared mutable buffer |

### When to Use What?

- **String:** When text does not need frequent modification.
- **StringBuilder:** When repeatedly modifying text in normal single-threaded code.
- **StringBuffer:** When synchronized mutable String operations are needed.

**Interview Question: Why is StringBuilder generally faster than StringBuffer?**

Because StringBuilder does not use synchronized methods, so it avoids synchronization overhead.

---

## 10. Why Are Strings Immutable?

String immutability is a deliberate design decision in Java.

### 1. Security

Strings are frequently used for:

- File paths
- Database URLs
- Network connections
- Class names
- Configuration values

Immutability prevents the String content from changing unexpectedly after validation.

### 2. String Pool Optimization

Multiple references can safely share the same String object because its content cannot change.

### 3. Thread Safety

Immutable String objects can be safely shared between threads without synchronization for their state.

### 4. HashCode Caching

String can cache its hash code because its content never changes.

This is useful when String objects are used as HashMap keys.

### 5. Reliability

Immutable objects provide predictable behaviour and reduce accidental modification.

**Interview Answer:**

Strings are immutable in Java for security, thread safety, String Pool optimization, reliable hashing and predictable behaviour.

---

## 11. String Concatenation Internally

String concatenation combines multiple strings into a single String.

Java supports concatenation using the `+` operator and `concat()` method.

### A. Using + Operator

```java
String first = "Hello";
String second = "Java";

String result = first + " " + second;

System.out.println(result);
```

**Output:**

```text
Hello Java
```

### B. Using concat()

```java
String result = "Hello".concat(" Java");

System.out.println(result);
```

**Output:**

```text
Hello Java
```

### Internal Working

Consider:

```java
String result = "Java" + " Programming";
```

The compiler can resolve constant String concatenation at compile time.

The resulting String is effectively:

```java
String result = "Java Programming";
```

Now consider:

```java
String name = "Java";
String result = name + " Programming";
```

The result depends on a runtime variable.

Modern Java compilers generally use `invokedynamic` with `StringConcatFactory` for dynamic String concatenation.

The runtime can optimize the concatenation operation.

**Important:** Do not assume that every `+` operation always creates an explicit StringBuilder. The exact implementation depends on the compiler and Java runtime.

### Repeated Concatenation

Avoid this pattern inside large loops:

```java
String result = "";

for (int i = 0; i < 1000; i++) {
    result += i;
}
```

Because String is immutable, repeated concatenation can create many intermediate String objects.

**Better Approach:**

```java
StringBuilder sb = new StringBuilder();

for (int i = 0; i < 1000; i++) {
    sb.append(i);
}

String result = sb.toString();
```

This is generally more efficient for repeated modifications.

---

## 12. Text Blocks

Text Blocks were introduced as a preview feature in Java 13 and became a permanent feature in Java 15.

They allow multiline String literals using triple double quotes (`"""`).

### Traditional String

```java
String json = "{\n" +
              "  \"name\": \"Java\",\n" +
              "  \"version\": 21\n" +
              "}";
```

### Using Text Blocks

```java
String json = """
        {
          "name": "Java",
          "version": 21
        }
        """;

System.out.println(json);
```

### Benefits

- Easier multiline String creation.
- Better readability.
- Less escaping of quotation marks.
- Useful for JSON, SQL, HTML and formatted text.

### Important Rules

1. Text Blocks start with three double quotes.
2. Opening delimiter must be followed by a line terminator.
3. Closing delimiter determines incidental indentation.
4. Escape sequences are still supported.
5. Text Blocks are still immutable String objects.

### Example: SQL Query

```java
String query = """
        SELECT *
        FROM employees
        WHERE salary > 50000
        ORDER BY salary DESC
        """;
```

**Interview Point:** Text Blocks improve readability. They do not introduce a new data type.

---

# 13. Important Interview Questions

### Q1. Is String a primitive or non-primitive data type?

String is a non-primitive reference type. It is a class in `java.lang`.

### Q2. Why is String immutable?

For security, thread safety, String Pool optimization, reliable hashing and predictable behaviour.

### Q3. Where is the String Pool stored?

In the Java Heap in modern Java versions.

### Q4. What is the difference between `==` and `equals()`?

`==` compares object references, whereas String's `equals()` compares content.

### Q5. What does intern() do?

It returns the canonical pooled representation of a String.

### Q6. Can we modify a String object?

No. Operations that appear to modify a String return another String instead.

### Q7. What is the difference between StringBuilder and StringBuffer?

StringBuilder is not synchronized, while StringBuffer provides synchronized methods.

### Q8. Is StringBuilder thread-safe?

No. It does not guarantee thread-safe concurrent modifications.

### Q9. What is the default capacity of StringBuilder?

16 characters.

### Q10. What is the difference between length and capacity?

Length is the number of stored characters. Capacity is the available buffer storage.

### Q11. Why should StringBuilder be used inside loops?

It avoids repeated intermediate String creation during repeated modifications.

### Q12. What is Compact String in Java?

Since Java 9, String uses a byte array with a coder field to store Latin-1 or UTF-16 data efficiently.

### Q13. What is the difference between trim() and strip()?

`trim()` removes characters with code points up to U+0020 at the ends. `strip()` uses Unicode whitespace rules.

### Q14. What is a Text Block?

A multiline String literal introduced as a preview in Java 13 and standardized in Java 15.

### Q15. Does String concatenation always use StringBuilder internally?

No. Modern Java generally uses `invokedynamic` and `StringConcatFactory` for dynamic concatenation, while constant concatenation can be optimized at compile time.

### Q16. Can String be used as a HashMap key?

Yes. String is immutable and has consistent `equals()` and `hashCode()` behaviour.

---

# 14. Common Mistakes and Interview Traps

### Mistake 1: Assuming concat() changes the original String

```java
String s = "Java";
s.concat(" Programming");

System.out.println(s);
```

**Output:** `Java`

### Mistake 2: Confusing == with equals()

```java
String a = new String("Hello");
String b = new String("Hello");

System.out.println(a == b);       // false
System.out.println(a.equals(b));  // true
```

### Mistake 3: Thinking StringBuilder is immutable

StringBuilder is mutable. Its content can be changed without creating a new String for every operation.

### Mistake 4: Confusing length() and capacity()

```java
StringBuilder sb = new StringBuilder("Java");

System.out.println(sb.length());    // 4
System.out.println(sb.capacity());  // 20
```

### Mistake 5: Assuming every String literal creates a new object

Identical String literals can share a pooled instance.

### Mistake 6: Thinking StringBuilder is automatically thread-safe

StringBuilder does not provide synchronized methods.

---

## Quick Revision Sheet

| Concept | Remember |
|---|---|
| String | Immutable class |
| String Pool | Reuses String instances |
| `==` | Reference comparison |
| `equals()` | Content comparison for String |
| `intern()` | Returns pooled canonical reference |
| StringBuilder | Mutable, not synchronized |
| StringBuffer | Mutable, synchronized methods |
| Default StringBuilder capacity | 16 |
| `length()` | Number of UTF-16 code units |
| `capacity()` | Buffer capacity |
| Compact Strings | Java 9 |
| Text Blocks | Standardized in Java 15 |
| Dynamic concatenation | `invokedynamic` / StringConcatFactory |
| String hash code | Can be cached |

---

## Final Interview Takeaway

Before moving to the next module, make sure you can explain these concepts without looking at the notes:

1. String immutability and its advantages.
2. String Pool and `intern()`.
3. String literal vs `new String()`.
4. `==` vs `equals()`.
5. StringBuilder vs StringBuffer.
6. String internal representation in modern Java.
7. String concatenation and its optimization.
8. Text Blocks and their purpose.

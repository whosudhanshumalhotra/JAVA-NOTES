# Module 07: Strings

## 1. What is a String?

A `String` represents a sequence of characters. In Java, `String` is a class in `java.lang`, so it is available without an explicit import.

```java
String language = "Java";
String message = new String("Hello");
```

A String is an object. A variable of type `String` stores a reference to that object, not the character sequence directly.

## 2. String immutability

A String is **immutable**: after a String object is created, its character content cannot be changed.

```java
String value = "Java";
value.concat(" Developer");

System.out.println(value); // Java
```

`concat()` creates and returns another String. It does not modify the original.

```java
value = value.concat(" Developer");
System.out.println(value); // Java Developer
```

The variable now refers to the new String object.

### Why is String immutable?

- **Security:** values such as file paths, class names, and URLs cannot be modified through another reference after validation.
- **Thread safety:** immutable objects can be shared without synchronization for their state.
- **String Pool:** safe reuse is possible because pooled String values cannot be changed.
- **Hashing:** a String's hash code remains stable, which is important when it is used as a `HashMap` key.

Remember: immutability applies to the object, not to the reference variable. A reference can be reassigned.

## 3. String Pool

The String Pool is a special area managed by the JVM for canonical String instances. String literals with the same content can refer to the same pooled object.

```java
String a = "Java";
String b = "Java";

System.out.println(a == b);      // true
System.out.println(a.equals(b)); // true
```

Both literals normally refer to the same pooled instance.

### Literal vs `new String()`

```java
String a = "Java";
String b = new String("Java");

System.out.println(a == b);      // false
System.out.println(a.equals(b)); // true
```

`new String()` explicitly creates a distinct String object. The literal `"Java"` is still eligible for the pool.

### `intern()`

`intern()` returns the canonical pooled representation of a String.

```java
String a = new String("Java");
String b = a.intern();
String c = "Java";

System.out.println(b == c); // true
```

Use `intern()` only when there is a clear reason. It is not a default performance optimisation.

## 4. `==` vs `equals()`

- `==` compares primitive values, but for objects it compares references.
- `equals()` compares logical content when the class implements value-based equality.

```java
String first = new String("hello");
String second = new String("hello");

System.out.println(first == second);      // false
System.out.println(first.equals(second)); // true
```

For case-insensitive comparison, use `equalsIgnoreCase()`.

```java
"JAVA".equalsIgnoreCase("java"); // true
```

Calling `equals()` on a possibly null reference can throw `NullPointerException`. A safe pattern is:

```java
if ("ADMIN".equals(role)) {
    // ...
}
```

## 5. Important String methods

| Method | Purpose | Example result |
|---|---|---|
| `length()` | Number of UTF-16 code units | `"Java".length()` → `4` |
| `charAt(i)` | Character at index | `"Java".charAt(1)` → `'a'` |
| `substring(a)` | From index `a` to end | `"Java".substring(2)` → `"va"` |
| `substring(a, b)` | `a` inclusive, `b` exclusive | `"Java".substring(1, 3)` → `"av"` |
| `contains(s)` | Checks a subsequence | `"Java".contains("av")` → `true` |
| `indexOf(s)` | First matching index, or `-1` | `"banana".indexOf("na")` → `2` |
| `lastIndexOf(s)` | Last matching index | `"banana".lastIndexOf("na")` → `4` |
| `startsWith(s)` | Prefix check | `"Java".startsWith("Ja")` |
| `endsWith(s)` | Suffix check | `"Java".endsWith("va")` |
| `toUpperCase()` | Uppercase copy | `"java"` → `"JAVA"` |
| `toLowerCase()` | Lowercase copy | `"JAVA"` → `"java"` |
| `trim()` | Removes leading/trailing chars ≤ U+0020 | `" hi ".trim()` → `"hi"` |
| `strip()` | Unicode-aware whitespace removal | `" hi ".strip()` → `"hi"` |
| `replace(a, b)` | Literal replacement | `"a-b".replace("-", "_")` |
| `split(regex)` | Splits using a regular expression | `"a,b".split(",")` |
| `isEmpty()` | Checks length is zero | `"".isEmpty()` |
| `isBlank()` | Checks empty or whitespace-only | `"  ".isBlank()` |
| `toCharArray()` | Creates a char array | `"abc".toCharArray()` |

Indexes start at zero. For a String of length `n`, valid `charAt` indexes are `0` through `n - 1`.

### `trim()` vs `strip()`

`strip()` recognises a broader range of Unicode whitespace. Prefer `strip()` for modern Java text handling when Unicode-aware whitespace behaviour is desired.

### `split()` and regex

`split()` accepts a regular expression, not a plain delimiter string in every case.

```java
String csv = "red,green,blue";
String[] colors = csv.split(",");

String data = "one.two.three";
String[] parts = data.split("\\."); // dot is escaped in regex
```

To preserve trailing empty fields:

```java
String[] values = "a,b,".split(",", -1);
```

## 6. String concatenation

```java
String fullName = "Ada" + " " + "Lovelace";
```

The `+` operator is convenient for a small number of concatenations. Repeated concatenation inside a loop can create many intermediate String objects.

Avoid:

```java
String result = "";
for (int i = 0; i < 10_000; i++) {
    result += i;
}
```

Prefer `StringBuilder` for repeated changes.

## 7. StringBuilder and StringBuffer

Both are mutable character-sequence classes.

| Feature | StringBuilder | StringBuffer |
|---|---|---|
| Mutable | Yes | Yes |
| Synchronised methods | No | Yes |
| Typical use | Single-threaded building | Legacy/shared synchronised use |
| Performance | Usually faster | Synchronisation can add overhead |

```java
StringBuilder builder = new StringBuilder();
builder.append("Java");
builder.append(" ");
builder.append("21");

String result = builder.toString();
System.out.println(result); // Java 21
```

Useful methods: `append()`, `insert()`, `delete()`, `deleteCharAt()`, `replace()`, `reverse()`, `length()`, and `toString()`.

`StringBuilder` is not automatically thread-safe. If multiple threads modify shared state, use a suitable concurrency design rather than assuming safety.

## 8. Character handling

A Java `char` is a 16-bit UTF-16 code unit. Some Unicode characters use two `char` values (a surrogate pair), so `length()` is not always the number of user-perceived characters.

For basic English-letter problems:

```java
char ch = 'A';
System.out.println(Character.isLetter(ch));
System.out.println(Character.isDigit(ch));
System.out.println(Character.isWhitespace(ch));
System.out.println(Character.toLowerCase(ch));
```

For full Unicode code-point processing, use `codePoints()` rather than assuming every character fits in one `char`.

## 9. Common string algorithms

### Reverse a String

```java
static String reverse(String input) {
    return new StringBuilder(input).reverse().toString();
}
```

Time: `O(n)`. Additional space: `O(n)` for the resulting sequence.

### Palindrome check

```java
static boolean isPalindrome(String input) {
    int left = 0;
    int right = input.length() - 1;

    while (left < right) {
        if (input.charAt(left) != input.charAt(right)) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

This version is case-sensitive and includes spaces and punctuation. Clarify the expected definition before changing the algorithm.

### Character frequency

```java
static void printFrequency(String input) {
    Map<Character, Integer> frequency = new LinkedHashMap<>();

    for (char ch : input.toCharArray()) {
        frequency.put(ch, frequency.getOrDefault(ch, 0) + 1);
    }

    frequency.forEach((ch, count) ->
            System.out.println(ch + " : " + count));
}
```

Add `import java.util.*;`. `LinkedHashMap` preserves insertion order.

### Anagram check (basic ASCII letters)

```java
static boolean areAnagrams(String first, String second) {
    String a = first.replaceAll("\\s+", "").toLowerCase();
    String b = second.replaceAll("\\s+", "").toLowerCase();

    if (a.length() != b.length()) return false;

    char[] x = a.toCharArray();
    char[] y = b.toCharArray();
    Arrays.sort(x);
    Arrays.sort(y);

    return Arrays.equals(x, y);
}
```

This approach is simple and readable. Its time complexity is `O(n log n)` due to sorting.

## 10. Complexity quick reference

| Operation | Typical time |
|---|---:|
| `length()` | `O(1)` |
| `charAt(index)` | `O(1)` |
| `equals()` | `O(n)` worst case |
| `substring()` | `O(k)` to create/copy result in modern Java |
| `indexOf()` | Up to `O(nm)` depending on implementation and pattern |
| `StringBuilder.append()` | Amortised `O(1)` |
| `StringBuilder.reverse()` | `O(n)` |

Treat implementation-specific optimisations as details, not guarantees of the Java language.

## 11. Common mistakes

1. Using `==` to compare String content.
2. Expecting `concat()`, `replace()`, or `toUpperCase()` to mutate the original.
3. Using `+` repeatedly inside a large loop.
4. Forgetting that `substring(begin, end)` excludes `end`.
5. Assuming `split(".")` means a literal dot. It means any character in regex.
6. Accessing `charAt(length())`, which is out of bounds.
7. Assuming `char` always represents one complete Unicode character.
8. Forgetting null checks when a String may be absent.

## 12. Interview questions

**Q1. Why is String immutable?**  
For security, safe sharing, String Pool reuse, and stable hashing.

**Q2. What is the String Pool?**  
A JVM-managed pool of canonical String instances that allows equal literals to share an object.

**Q3. Difference between `==` and `equals()`?**  
For references, `==` checks identity; `equals()` checks logical equality as defined by the class.

**Q4. Difference between StringBuilder and StringBuffer?**  
Both are mutable. StringBuffer synchronises its methods; StringBuilder does not.

**Q5. Is String thread-safe?**  
Its immutability makes its state safe to share between threads.

**Q6. Does `final String s` make the String immutable?**  
No. String is already immutable. `final` prevents reassignment of the reference.

**Q7. What does `intern()` do?**  
It returns the canonical pooled String for the same content.

**Q8. Why is String a good HashMap key?**  
Its content and hash code remain stable after creation.

**Q9. Difference between `isEmpty()` and `isBlank()`?**  
`isEmpty()` checks zero length; `isBlank()` also treats whitespace-only content as blank.

**Q10. Is Java String length the same as visible character count?**  
Not always. `length()` counts UTF-16 code units.

## 13. Revision summary

- String objects are immutable; references can be reassigned.
- Use `equals()` for content equality.
- Literals are pooled; `new String()` creates a separate object.
- Use StringBuilder for repeated modifications.
- Indexing begins at zero and the end index of `substring()` is exclusive.
- Be explicit about case, whitespace, punctuation, and Unicode assumptions in string problems.

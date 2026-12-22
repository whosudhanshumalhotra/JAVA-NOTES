# Module 02: Java Syntax and Fundamentals

> Learn Java's basic syntax, data types, operators, conditional statements, loops, and input handling.

## Table of Contents

1. [Structure of a Java Program](#1-structure-of-a-java-program)
2. [Main Method](#2-main-method)
3. [Variables and Constants](#3-variables-and-constants)
4. [Primitive Data Types](#4-primitive-data-types)
5. [Non-Primitive Data Types](#5-non-primitive-data-types)
6. [Type Casting](#6-type-casting)
7. [Type Conversion](#7-type-conversion)
8. [Wrapper Classes](#8-wrapper-classes)
9. [Autoboxing and Unboxing](#9-autoboxing-and-unboxing)
10. [Operators](#10-operators)
11. [Operator Precedence](#11-operator-precedence)
12. [Conditional Statements](#12-conditional-statements)
13. [Loops](#13-loops)
14. [Break and Continue](#14-break-and-continue)
15. [User Input Using Scanner](#15-user-input-using-scanner)
16. [Command-Line Arguments](#16-command-line-arguments)
17. [Interview Questions](#17-interview-questions)
18. [Coding Assignments](#18-coding-assignments)

---

## 1. Structure of a Java Program

A Java program consists of classes, methods, statements, and expressions.

```java
package com.example;

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

### Key Components

| Component | Purpose |
|---|---|
| `package` | Groups related classes |
| `import` | Includes classes from other packages |
| `class` | Defines a blueprint for objects |
| `main()` | Entry point of a standard Java application |
| `System.out.println()` | Prints output |
| `{ }` | Defines a block of code |
| `;` | Terminates a statement |

**Important Rules:**
- Java is case-sensitive.
- Statements generally end with a semicolon.
- Class names conventionally use PascalCase.
- Methods and variables use camelCase.
- The filename must match the public class name.

**Interview Question: Why is Java platform-independent?**

Java source code is compiled into bytecode, which can run on any platform with a compatible JVM.

---

## 2. Main Method

The `main()` method is the entry point from which a standard Java application starts execution.

```java
public static void main(String[] args) {
    System.out.println("Java");
}
```

### Breakdown

| Keyword | Meaning |
|---|---|
| `public` | Accessible to the JVM |
| `static` | Can be called without creating an object |
| `void` | Does not return a value |
| `main` | Recognized entry-point method name |
| `String[] args` | Accepts command-line arguments |

**Interview Question: Why is main() static?**

Because the JVM can invoke it without creating an object of the class.

---

## 3. Variables and Constants

A variable is a named storage location used to hold data.

```java
int age = 22;
String name = "Sudhanshu";
double salary = 150000.50;
```

### Types of Variables

| Type | Declaration | Scope |
|---|---|---|
| Local | Inside a method or block | Within that block |
| Instance | Inside class, outside methods | Object level |
| Static | Declared using `static` | Class level |

```java
class Employee {

    static String company = "Google"; // Static variable
    String name = "Rahul";            // Instance variable

    void display() {
        int age = 25;                 // Local variable
    }
}
```

### Constants

Use `final` to prevent reassignment.

```java
final double PI = 3.14159;
```

- `final`: Prevents reassignment.
- `static final`: Commonly used for class-level constants.

**Interview Question: Difference between variable and constant?**

A variable can be reassigned, whereas a variable declared with `final` cannot be reassigned after initialization.

---

## 4. Primitive Data Types

Java has 8 primitive data types.

| Data Type | Size | Example |
|---|---:|---|
| `byte` | 8 bits | `byte a = 10;` |
| `short` | 16 bits | `short a = 100;` |
| `int` | 32 bits | `int a = 1000;` |
| `long` | 64 bits | `long a = 100000L;` |
| `float` | 32 bits | `float a = 10.5f;` |
| `double` | 64 bits | `double a = 10.5;` |
| `char` | 16 bits | `char a = 'A';` |
| `boolean` | JVM-dependent | `boolean a = true;` |

### Important Points

- `int` is the default integer type.
- `double` is the default floating-point type.
- `float` requires the `f` suffix.
- `long` commonly uses the `L` suffix.
- `char` stores a single UTF-16 code unit.
- `boolean` stores either `true` or `false`.

**Interview Question: How many primitive data types exist in Java?**

Eight: byte, short, int, long, float, double, char, and boolean.

---

## 5. Non-Primitive Data Types

Non-primitive types are reference types that refer to objects or arrays.

```java
String name = "Java";

int[] numbers = {10, 20, 30};

class Student {
    int age;
}

Student s = new Student();
```

### Common Reference Types

- String
- Arrays
- Classes
- Interfaces
- Enums
- Records

| Primitive | Non-Primitive |
|---|---|
| Stores a value | Holds a reference to an object or array |
| Fixed set of types | Can be user-defined |
| Cannot be null | Can be null |
| No methods | Objects can have methods |

**Interview Question: Is String primitive or non-primitive?**

String is a non-primitive reference type and an immutable class in Java.

---

## 6. Type Casting

Type casting means converting a value from one compatible data type to another.

### 1. Widening Casting (Automatic)

Converting a smaller numeric type into a larger compatible numeric type.

```java
int num = 100;
double value = num;

System.out.println(value); // 100.0
```

### 2. Narrowing Casting (Explicit)

Converting a larger numeric type into a smaller numeric type.

```java
double num = 10.75;
int value = (int) num;

System.out.println(value); // 10
```

| Widening | Narrowing |
|---|---|
| Automatic | Explicit |
| Generally preserves numeric value | May lose information |
| Smaller to larger | Larger to smaller |

**Interview Question: What happens when double is converted to int?**

The fractional part is discarded. The value is truncated towards zero.

---

## 7. Type Conversion

Type conversion is the general process of converting one data type into another.

It can happen automatically or explicitly.

```java
// Automatic conversion
int a = 10;
double b = a;

// Explicit conversion
double x = 10.5;
int y = (int) x;

// String parsing
String s = "100";
int number = Integer.parseInt(s);
```

### Important Distinction

- Type conversion is the broader concept.
- Type casting generally refers to converting compatible types using casting syntax.
- Parsing converts a textual representation into a value.

**Example:**

```java
String value = "123";
int number = Integer.parseInt(value);
```

---

## 8. Wrapper Classes

Wrapper classes represent primitive values as objects.

| Primitive | Wrapper |
|---|---|
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |

```java
int num = 10;

Integer obj = Integer.valueOf(num);

System.out.println(obj);
```

### Why Do We Need Wrapper Classes?

- Collections such as `ArrayList` work with objects, not primitive types.
- Provide utility methods for conversion and parsing.
- Allow primitive values to be represented as objects.
- Can represent `null`.

**Interview Question: Why can't ArrayList store int directly?**

Java generics require reference types, so we use `Integer` instead of `int`.

---

## 9. Autoboxing and Unboxing

### Autoboxing

Automatic conversion of a primitive into its corresponding wrapper object.

```java
int num = 10;

Integer obj = num;
```

### Unboxing

Automatic conversion of a wrapper object into its corresponding primitive.

```java
Integer obj = 20;

int num = obj;
```

| Autoboxing | Unboxing |
|---|---|
| Primitive → Wrapper | Wrapper → Primitive |
| `int` → `Integer` | `Integer` → `int` |
| Automatic | Automatic |

**Important:** Unboxing a null wrapper reference throws `NullPointerException`.

---

## 10. Operators

Operators perform operations on variables and values.

### Types of Operators

| Type | Operators | Purpose |
|---|---|---|
| Arithmetic | `+ - * / %` | Mathematical operations |
| Relational | `== != > < >= <=` | Comparison |
| Logical | `&& || !` | Logical conditions |
| Assignment | `= += -= *= /=` | Assignment |
| Unary | `++ -- + - ! ~` | Single operand operations |
| Bitwise | `& \| ^ ~` | Bit-level operations |
| Shift | `<< >> >>>` | Bit shifting |
| Ternary | `?:` | Conditional expression |
| Type comparison | `instanceof` | Checks object type |

### Example

```java
int a = 10;
int b = 3;

System.out.println(a + b); // 13
System.out.println(a / b); // 3
System.out.println(a % b); // 1
System.out.println(a > b); // true
```

### Important Interview Points

- `==` compares primitive values but compares object references for objects.
- `.equals()` checks logical equality when appropriately implemented.
- `&&` and `||` support short-circuit evaluation.
- `%` returns the remainder.

---

## 11. Operator Precedence

Operator precedence determines the order in which operators are evaluated.

```java
int result = 10 + 5 * 2;

System.out.println(result); // 20
```

Multiplication is evaluated before addition.

### Common Precedence Order (Highest to Lowest)

| Priority | Operators |
|---|---|
| 1 | `()`, `[]`, `.`, postfix `++ --` |
| 2 | Unary `++ -- ! ~ + -` |
| 3 | `* / %` |
| 4 | `+ -` |
| 5 | `<< >> >>>` |
| 6 | `< <= > >= instanceof` |
| 7 | `== !=` |
| 8 | `&` |
| 9 | `^` |
| 10 | `\|` |
| 11 | `&&` |
| 12 | `\|\|` |
| 13 | `?:` |
| 14 | Assignment operators |

**Interview Tip:** Use parentheses to make complex expressions easier to understand and prevent precedence mistakes.

---

## 12. Conditional Statements

Conditional statements execute code based on conditions.

### 1. if

```java
int age = 22;

if (age >= 18) {
    System.out.println("Eligible");
}
```

### 2. if-else

```java
if (age >= 18) {
    System.out.println("Adult");
} else {
    System.out.println("Minor");
}
```

### 3. else-if Ladder

```java
int marks = 85;

if (marks >= 90) {
    System.out.println("A");
} else if (marks >= 75) {
    System.out.println("B");
} else {
    System.out.println("C");
}
```

### 4. Nested if

```java
if (age >= 18) {
    if (age <= 60) {
        System.out.println("Eligible");
    }
}
```

### 5. switch

```java
int day = 2;

switch (day) {
    case 1:
        System.out.println("Monday");
        break;

    case 2:
        System.out.println("Tuesday");
        break;

    default:
        System.out.println("Invalid day");
}
```

### 6. Ternary Operator

```java
int age = 20;

String result = age >= 18 ? "Adult" : "Minor";
```

**Interview Question: Difference between if-else and switch?**

`if-else` supports complex boolean conditions and ranges. `switch` is useful for selecting among multiple cases based on a single expression.

---

## 13. Loops

Loops execute a block of code repeatedly.

### 1. for Loop

Used when the number of iterations is generally known.

```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

### 2. while Loop

Checks the condition before execution.

```java
int i = 1;

while (i <= 5) {
    System.out.println(i);
    i++;
}
```

### 3. do-while Loop

Executes at least once before checking the condition.

```java
int i = 1;

do {
    System.out.println(i);
    i++;
} while (i <= 5);
```

### 4. Enhanced for Loop (for-each)

Used to iterate over arrays and Iterable collections.

```java
int[] numbers = {10, 20, 30};

for (int num : numbers) {
    System.out.println(num);
}
```

### Loop Comparison

| Loop | Condition Check | Minimum Executions |
|---|---|---|
| for | Before | 0 |
| while | Before | 0 |
| do-while | After | 1 |
| for-each | Iteration-based | 0 |

**Interview Question: Which loop executes at least once?**

The `do-while` loop.

---

## 14. Break and Continue

### break

Terminates the nearest enclosing loop or switch.

```java
for (int i = 1; i <= 5; i++) {
    if (i == 3) {
        break;
    }

    System.out.println(i);
}

// Output: 1 2
```

### continue

Skips the current iteration and proceeds to the next iteration.

```java
for (int i = 1; i <= 5; i++) {
    if (i == 3) {
        continue;
    }

    System.out.println(i);
}

// Output: 1 2 4 5
```

| break | continue |
|---|---|
| Terminates the loop | Skips current iteration |
| Exits the loop | Continues with next iteration |

**Interview Question: Can break and continue be used in nested loops?**

Yes. They affect the nearest enclosing loop unless used with labels.

---

## 15. User Input Using Scanner

`Scanner` is a Java class used to read input from different sources, commonly keyboard input.

```java
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter your name: ");
        String name = sc.nextLine();

        System.out.print("Enter your age: ");
        int age = sc.nextInt();

        System.out.println(name + " is " + age + " years old.");

        sc.close();
    }
}
```

### Common Scanner Methods

| Method | Purpose |
|---|---|
| `next()` | Reads one token |
| `nextLine()` | Reads an entire line |
| `nextInt()` | Reads an integer |
| `nextLong()` | Reads a long |
| `nextFloat()` | Reads a float |
| `nextDouble()` | Reads a double |
| `nextBoolean()` | Reads a boolean |

### Important Interview Concept

`nextInt()` does not consume the newline character. Calling `nextLine()` immediately afterwards may read the remaining newline instead of the expected input.

**Solution:**

```java
int age = sc.nextInt();
sc.nextLine(); // Consume leftover newline

String name = sc.nextLine();
```

---

## 16. Command-Line Arguments

Command-line arguments allow users to pass values to a Java program when executing it.

They are received through `String[] args` in the main method.

```java
public class Main {

    public static void main(String[] args) {

        System.out.println("Name: " + args[0]);
        System.out.println("Age: " + args[1]);
    }
}
```

### Execution

```bash
javac Main.java
java Main Sudhanshu 22
```

### Output

```text
Name: Sudhanshu
Age: 22
```

### Convert Arguments into Other Data Types

```java
int age = Integer.parseInt(args[1]);
```

### Important Points

- Arguments are always received as strings.
- `args[0]` represents the first argument.
- Check `args.length` before accessing an index.
- Invalid numeric input can throw `NumberFormatException`.

**Interview Question: Difference between Scanner and command-line arguments?**

Scanner reads input during program execution, whereas command-line arguments are supplied when launching the program.

---

## 17. Interview Questions

| Question | Short Answer |
|---|---|
| How many primitive types exist in Java? | 8 |
| Is String primitive? | No, it is a reference type. |
| What is the default integer type? | `int` |
| What is the default decimal type? | `double` |
| What does `final` do? | Prevents reassignment of a variable. |
| What is widening? | Automatic conversion to a wider compatible type. |
| What is narrowing? | Explicit conversion that may lose information. |
| What is autoboxing? | Primitive to wrapper conversion. |
| What is unboxing? | Wrapper to primitive conversion. |
| What is the entry point of Java? | `main()` method. |
| Which loop executes at least once? | `do-while`. |
| What does break do? | Terminates the nearest enclosing loop or switch. |
| What does continue do? | Skips the current iteration. |
| What is short-circuit evaluation? | Skips the second operand when the result is already determined. |
| Can a local variable have a default value? | No, it must be initialized before use. |
| Can instance variables have default values? | Yes. |
| Difference between `==` and `.equals()`? | Reference comparison versus logical equality, depending on implementation. |

---

## 18. Coding Assignments

Complete these programs independently.

### Easy

- [ ] Print your name, age, and degree using Java.
- [ ] Swap two numbers using a third variable.
- [ ] Swap two numbers without a third variable.
- [ ] Check whether a number is even or odd.
- [ ] Find the largest of three numbers.
- [ ] Build a simple calculator using switch.
- [ ] Convert Celsius to Fahrenheit.
- [ ] Check whether a year is a leap year.
- [ ] Print multiplication tables using loops.

### Intermediate

- [ ] Find factorial of a number.
- [ ] Check whether a number is prime.
- [ ] Reverse a number using a loop.
- [ ] Check whether a number is a palindrome.
- [ ] Find the sum of digits of a number.
- [ ] Print Fibonacci series.
- [ ] Find the largest digit in a number.
- [ ] Create a marks calculator using Scanner and conditional statements.
- [ ] Build a command-line calculator accepting two numbers and an operator.

---


---

## Key Takeaway

Java fundamentals are the foundation of everything that follows: OOP, Collections, Exception Handling, Multithreading, DSA, and Spring Boot.

**Learning Rule:** Understand the concept → Write the code → Predict the output → Execute → Debug → Explain it in an interview.


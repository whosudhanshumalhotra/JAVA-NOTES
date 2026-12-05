# Module 03: Methods and Memory Fundamentals


## 1. Methods in Java

A **method** is a block of code that performs a specific task. Methods improve code reusability, readability, and modularity.

### Method Declaration

```java
accessModifier static returnType methodName(parameters) {
    // method body
    return value;
}
```

### Example

```java
public static int add(int a, int b) {
    return a + b;
}

public static void main(String[] args) {
    int result = add(10, 20);
    System.out.println(result); // 30
}
```

**Key Components:**
- `public`: Access modifier.
- `static`: Belongs to the class.
- `int`: Return type.
- `add`: Method name.
- `int a, int b`: Parameters.
- `return`: Sends the result back to the caller.

## 2. Parameters vs Arguments

- **Parameters:** Variables declared in the method declaration.
- **Arguments:** Actual values passed during method invocation.

```java
static void greet(String name) { // Parameter
    System.out.println("Hello " + name);
}

greet("Rahul"); // Argument
```

## 3. Return Types

The return type specifies the type of value a method returns.

| Return Type | Description |
|---|---|
| `int` | Returns an integer |
| `double` | Returns a decimal value |
| `String` | Returns text |
| `boolean` | Returns true or false |
| `void` | Returns no value |

```java
static int square(int n) {
    return n * n;
}

static void display() {
    System.out.println("Java");
}
```

**Interview Points:**
- A non-void method must return a compatible value on every reachable normal completion path.
- A `void` method does not return a value.
- `return;` can be used to exit a void method early.

## 4. Method Overloading

Method overloading means defining multiple methods with the same name but different parameter lists.

### Ways to Overload
1. Different number of parameters.
2. Different parameter data types.
3. Different order of parameter types.

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }

    double add(double a, double b) {
        return a + b;
    }
}
```

**Interview Points:**
- Overloading is compile-time polymorphism.
- Return type alone cannot distinguish overloaded methods.
- Changing only parameter names does not create overloading.

## 5. Pass by Value in Java

Java is **always pass by value**.

It means a method receives a copy of the argument's value.

### Primitive Example

```java
static void change(int x) {
    x = 100;
}

public static void main(String[] args) {
    int a = 10;
    change(a);

    System.out.println(a); // 10
}
```

The original variable remains unchanged because only its value was copied.

### Object Example

```java
class Student {
    int age = 20;
}

static void changeAge(Student s) {
    s.age = 25;
}

public static void main(String[] args) {
    Student obj = new Student();

    changeAge(obj);

    System.out.println(obj.age); // 25
}
```

The copied reference points to the same object, so its state can be modified.

**Important:** Java does not support pass by reference. Object references are also passed by value.

## 6. Variable Scope

Scope defines where a variable can be accessed in a program.

| Variable Type | Scope |
|---|---|
| Local | Inside its method or block |
| Instance | Associated with an object; accessible within its class according to access rules |
| Static | Associated with the class |

```java
class Demo {

    int instanceVar = 10;
    static int staticVar = 20;

    void show() {
        int localVar = 30;

        System.out.println(instanceVar);
        System.out.println(staticVar);
        System.out.println(localVar);
    }
}
```

## 7. Static Variables and Methods

### Static Variables
- Belong to the class rather than individual objects.
- A single class-level variable is shared across instances.
- Have a lifetime associated with the class being loaded.

### Static Methods
- Can be called using the class name.
- Do not require an object.
- Cannot directly access instance variables or instance methods.
- Cannot directly use `this` or `super`.

```java
class Employee {

    static String company = "Google";
    int id;

    static void displayCompany() {
        System.out.println(company);
    }
}

public class Main {
    public static void main(String[] args) {
        Employee.displayCompany();
    }
}
```

**Interview Question: Why is the main method static?**

Because the JVM can invoke the main method without creating an object of the class.

## 8. Instance Variables

Instance variables are declared inside a class but outside methods, constructors, and blocks.

**Characteristics:**
- Each object gets its own copy.
- Stored as part of the object's state.
- Automatically receive default values.

```java
class Student {
    String name;
    int age;
}

Student s1 = new Student();
Student s2 = new Student();

s1.age = 21;
s2.age = 22;
```

Each object maintains its own `age`.

## 9. Local Variables

Local variables are declared inside methods, constructors, or blocks.

**Characteristics:**
- Accessible only within their declared scope.
- Must be initialized before use.
- Do not receive automatic default values.
- Their lifetime is associated with execution of the relevant scope.

```java
void calculate() {
    int a = 10;
    int b = 20;

    System.out.println(a + b);
}
```

**Remember:** Local variables are not automatically initialized to zero or null.

## 10. Recursion

Recursion occurs when a method calls itself to solve a problem.

Every recursive method should have:

1. **Base Condition:** Stops recursion.
2. **Recursive Call:** Breaks the problem into smaller subproblems.

### Example: Factorial

```java
static int factorial(int n) {
    if (n <= 1) {
        return 1; // Base condition
    }

    return n * factorial(n - 1);
}

public static void main(String[] args) {
    System.out.println(factorial(5)); // 120
}
```

**How it works:**

`5! = 5 × 4 × 3 × 2 × 1 = 120`

**Interview Points:**
- Each recursive call creates a new stack frame.
- Missing or incorrect base conditions can cause infinite recursion.
- Excessive recursion can cause `StackOverflowError`.
- Recursion can simplify problems but may consume more memory than iteration.

## 11. Stack Memory vs Heap Memory

Java runtime memory contains different areas. Stack and heap are two important areas.

| Stack Memory | Heap Memory |
|---|---|
| Stores method frames and local execution data | Stores objects and arrays |
| Each thread has its own JVM stack | Shared across threads |
| Frames are pushed and popped during method execution | Memory is managed by garbage collection |
| Holds local primitive values and reference variables in method frames | Holds object instance data |
| Excessive calls can cause `StackOverflowError` | Heap exhaustion can cause `OutOfMemoryError` |

### Example

```java
class Student {
    int age = 21;
}

public class Main {
    public static void main(String[] args) {
        int number = 10;
        Student s = new Student();
    }
}
```

**Conceptually:**
- `number`: Local primitive variable in the method frame.
- `s`: Local reference variable in the method frame.
- `new Student()`: Object allocated on the heap.

**Important:** Stack and heap are runtime memory areas. Actual JVM implementation details can vary.

## 12. Garbage Collection (GC)

Garbage Collection is Java's automatic memory management mechanism.

It identifies and reclaims heap memory occupied by objects that are no longer reachable.

### Example

```java
Student s = new Student();

s = null;
```

If no other reachable reference points to the object, it becomes eligible for garbage collection.

### Key Points
- Garbage collection is managed by the JVM.
- It helps reclaim unused heap memory.
- Objects become eligible for GC when unreachable.
- GC execution timing is not guaranteed.
- `System.gc()` requests garbage collection but does not guarantee it.
- Developers cannot directly force an object to be destroyed.

**Interview Question: Eligible for GC vs Actually Garbage Collected**

- Eligible: The object is no longer reachable.
- Collected: The JVM has reclaimed its memory.

---

## 13. Important Interview Questions

| Question | Key Answer |
|---|---|
| Is Java pass by value or reference? | Always pass by value. |
| Can we overload the main method? | Yes, but JVM uses the standard entry-point signature. |
| Can static methods access instance variables directly? | No, an object reference is required. |
| Can we overload using only return type? | No. |
| What happens without a recursion base condition? | It may result in `StackOverflowError`. |
| Where are objects stored? | Heap in the conventional JVM memory model. |
| Local vs instance variables? | Method/block scoped vs object-associated. |
| What is a stack frame? | A unit of method execution data on a thread's JVM stack. |
| Is garbage collection deterministic? | No. |
| Does `System.gc()` guarantee collection? | No, it is only a request. |

---



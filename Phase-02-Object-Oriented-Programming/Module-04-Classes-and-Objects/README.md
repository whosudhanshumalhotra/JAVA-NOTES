# Module 04: Classes and Objects

## 1. What is OOP?

**Object-Oriented Programming (OOP)** organizes programs around objects rather than only functions.

An object has:
- **State:** Data represented by fields.
- **Behaviour:** Actions represented by methods.

**Benefits:** Reusability, modularity, maintainability, flexibility and controlled access to data.

Java is primarily object-oriented, but it is not purely object-oriented because it also supports primitive types and static members.

## 2. Classes and Objects

- **Class:** A blueprint that defines fields and methods.
- **Object:** An instance of a class with its own state.

```java
class Student {
    String name;
    int age;

    void study() {
        System.out.println(name + " is studying");
    }
}

public class Main {
    public static void main(String[] args) {
        Student student = new Student();
        student.name = "Rahul";
        student.age = 21;
        student.study();
    }
}
```

- `new` creates an object.
- Multiple objects can be created from one class.
- Each object has its own instance fields.

## 3. Fields and Methods

**Fields** are variables declared in a class, outside methods, constructors and initializer blocks.

**Methods** define behaviour.

```java
class Calculator {
    int number = 10; // Instance field

    int add(int a, int b) {
        return a + b;
    }
}
```

| Field type | Meaning |
|---|---|
| Instance field | Separate value for each object |
| Static field | One class-level value shared by instances |
| Local variable | Declared inside a method, constructor or block |

## 4. Constructors

A constructor initializes a new object.

- Its name matches the class name.
- It has no return type, not even `void`.
- It runs during object creation.
- Constructors can be overloaded.
- Constructors are not inherited or overridden.

```java
class Student {
    String name;

    Student() {
        name = "Unknown";
    }
}
```

## 5. Default Constructor

If a class declares **no constructor**, the compiler provides a no-argument default constructor.

```java
class Student {
    int age;
}
```

If you declare any constructor yourself, the compiler does not provide this default constructor.

## 6. Parameterized Constructor

A constructor that accepts arguments to initialize an object.

```java
class Student {
    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

## 7. Constructor Overloading

Defining multiple constructors with different parameter lists.

```java
class Student {
    String name;
    int age;

    Student() {
        this("Unknown", 0);
    }

    Student(String name) {
        this(name, 0);
    }

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

Constructor overloading provides different ways to initialize objects.

## 8. `this` Keyword

`this` refers to the current object.

Uses:
1. Distinguish instance fields from parameters or local variables.
2. Call another constructor using `this()`.
3. Pass the current object as an argument.
4. Return the current object from a method.

```java
class Student {
    String name;

    Student(String name) {
        this.name = name;
    }
}
```

`this()` must be the first constructor statement when used for constructor chaining, subject to Java's flexible constructor-body rules.

## 9. `static` Keyword

A static member belongs to the class rather than to an individual object.

Static can be used with fields, methods, initializer blocks and nested classes.

```java
class Student {
    static String college = "CU";
    String name;

    static void displayCollege() {
        System.out.println(college);
    }
}
```

Key points:
- A static field is shared by instances of the class.
- A static method can be called using the class name.
- A static method cannot directly access instance members.
- `this` and `super` cannot be used in a static context.
- `main()` is static so the JVM can invoke it without first creating an instance of the class.

## 10. Instance Initialization Block (IIB)

An instance initialization block runs whenever an object is initialized. Instance field initializers and instance blocks execute in textual order before the constructor body.

```java
class Student {
    {
        System.out.println("Instance block");
    }

    Student() {
        System.out.println("Constructor");
    }
}
```

Output:
```text
Instance block
Constructor
```

## 11. Constructor Chaining

Constructor chaining means calling one constructor from another.

- `this()` calls another constructor in the same class.
- `super()` calls a constructor in the direct parent class.

```java
class Student {
    Student() {
        this("Unknown");
    }

    Student(String name) {
        System.out.println(name);
    }
}
```

A constructor invocation must appear first in a traditional constructor body. Java 21 also supports restricted statements before an explicit constructor invocation through flexible constructor bodies.

## 12. Object Lifecycle

Typical stages:

1. **Declaration:** A reference variable is declared.
2. **Instantiation:** An object is created, commonly using `new`.
3. **Initialization:** Fields, initializer blocks and constructors initialize it.
4. **Usage:** The object is accessed through references.
5. **Unreachability:** No live reference can reach the object.
6. **Garbage collection:** The JVM may reclaim its memory.

```java
Student student = new Student();
student = null;
```

The object may become eligible for garbage collection if no other reachable reference points to it.

**Remember:**
- Garbage collection is automatic.
- `System.gc()` is only a request.
- Collection is not guaranteed to happen immediately.
- Java does not provide deterministic destructors like C++.

## Quick Interview Revision

1. What is the difference between a class and an object?
2. What happens if no constructor is declared?
3. Can constructors be inherited or overridden?
4. What is constructor overloading?
5. What is the difference between `this` and `super`?
6. Why is `main()` static?
7. Can a static method access instance variables directly?
8. In what order do instance initializers and constructors execute?
9. What is constructor chaining?
10. When does an object become eligible for garbage collection?

## Practice Tasks

- Create a `Student` class with fields, methods and two constructors.
- Demonstrate constructor overloading and chaining.
- Create a static counter that tracks the number of objects created.
- Demonstrate the order of field initialization, instance blocks and constructors.
- Explain object reachability with a small example.

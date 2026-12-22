# Module 06: Advanced OOP Concepts

## 1. `super` Keyword

`super` refers to the immediate parent-class part of the current object.

Uses:
1. Access a parent-class field.
2. Call a parent-class method.
3. Invoke a parent constructor using `super()`.

```java
class Animal {
    String name = "Animal";

    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    String name = "Dog";

    void display() {
        System.out.println(super.name);
        super.sound();
    }
}
```

`super()` invokes a parent constructor and must be used as a constructor invocation in the permitted position. If no explicit constructor invocation is written, Java normally inserts an implicit no-argument `super()` call when applicable.

## 2. `final` Keyword

`final` restricts reassignment, overriding or inheritance depending on where it is used.

### Final variable

Can be assigned only once.

```java
final int MAX = 100;
```

### Final method

Cannot be overridden by a subclass.

```java
class Animal {
    final void sound() {
        System.out.println("Animal sound");
    }
}
```

### Final class

Cannot be extended.

```java
final class Vehicle {
}
```

A final reference cannot point to a different object after assignment, but the referenced mutable object's state may still change.

## 3. Access Modifiers

Access modifiers control where classes and members can be accessed.

| Modifier | Same class | Same package | Subclass outside package | Unrelated class outside package |
|---|---:|---:|---:|---:|
| `public` | Yes | Yes | Yes | Yes |
| `protected` | Yes | Yes | Yes* | No |
| package-private (default) | Yes | Yes | No | No |
| `private` | Yes | No | No | No |

*Protected access outside the package is subject to subclass access rules; it is not unrestricted access through any parent-class reference.*

- **Public:** Accessible wherever the declaring type is accessible.
- **Private:** Accessible within the declaring top-level class and its nest.
- **Protected:** Accessible in the same package and under subclass rules outside the package.
- **Package-private:** No modifier is written; access is limited to the same package.

Top-level classes can be `public` or package-private. They cannot be `private` or `protected`.

## 4. Association

Association is a general relationship between independent classes.

Example: A teacher teaches students. A teacher and a student can exist independently.

## 5. Aggregation

Aggregation is a weak whole-part relationship. The contained object can exist independently of the container.

Example: A department has professors.

```java
class Professor {
    String name;
}

class Department {
    private final Professor professor;

    Department(Professor professor) {
        this.professor = professor;
    }
}
```

The professor is created outside the department and can exist independently.

## 6. Composition

Composition is a strong ownership relationship in which a containing object controls the lifecycle of its component as part of the design.

```java
class Room {
}

class House {
    private final Room room = new Room();
}
```

The `House` creates and owns its `Room` in this example.

Java does not enforce aggregation or composition through special keywords. They are object-design relationships.

### Association vs Aggregation vs Composition

| Relationship | Meaning | Example |
|---|---|---|
| Association | General relationship | Teacher and Student |
| Aggregation | Weak whole-part relationship | Department and Professor |
| Composition | Strong ownership relationship | House and Room |

## 7. IS-A vs HAS-A

**IS-A** represents an inheritance relationship.

```java
class Animal {
}

class Dog extends Animal {
}
```

A Dog IS-A Animal.

**HAS-A** represents a relationship through object references.

```java
class Engine {
}

class Car {
    private final Engine engine = new Engine();
}
```

A Car HAS-A Engine.

Prefer composition when an object needs to use another object's functionality without becoming a subtype of it.

## 8. Coupling and Cohesion

**Coupling** measures the degree of dependency between classes or modules.

- Low coupling: Fewer or weaker dependencies.
- High coupling: Strong dependencies.

**Cohesion** measures how closely the responsibilities within a class or module are related.

- High cohesion: A focused, well-defined responsibility.
- Low cohesion: Unrelated responsibilities grouped together.

**Good design goal:** Low coupling and high cohesion. This improves maintainability, flexibility and testability.

## 9. `Object` Class

`java.lang.Object` is the root superclass of Java's class hierarchy. Every class directly or indirectly extends it. Interfaces do not extend `Object`.

Important methods:

| Method | Purpose |
|---|---|
| `toString()` | Returns a string representation |
| `equals(Object obj)` | Tests logical equality when overridden |
| `hashCode()` | Returns an integer hash value |
| `getClass()` | Returns the object's runtime class |
| `clone()` | Performs a field-by-field copy |
| `wait()` | Causes the current thread to wait |
| `notify()` | Wakes one waiting thread |
| `notifyAll()` | Wakes all waiting threads |

## 10. `equals()` Method

`equals()` checks whether two objects are logically equal. The default implementation from `Object` compares object identity.

Override it when equality should be based on object data.

```java
class Student {
    private final int id;

    Student(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Student other)) return false;
        return id == other.id;
    }
}
```

```java
Student s1 = new Student(101);
Student s2 = new Student(101);

System.out.println(s1.equals(s2)); // true
```

For ordinary object references, `==` checks whether they refer to the same object. `equals()` checks logical equality according to its implementation.

## 11. `hashCode()` Method

`hashCode()` returns an integer used by hash-based collections such as `HashMap` and `HashSet`.

Contract:
1. If two objects are equal according to `equals()`, they must have the same hash code.
2. Objects with the same hash code are not necessarily equal.
3. Repeated calls should return a consistent value while equality-relevant information remains unchanged.

**Why override both?** Hash-based collections use the hash code to locate a bucket and `equals()` to identify an equal key within it. Inconsistent implementations can cause unexpected behaviour.

Example:

```java
import java.util.Objects;

class Student {
    private final int id;

    Student(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Student other)) return false;
        return id == other.id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}
```

## 12. `toString()` Method

`toString()` returns a string representation of an object. The default implementation generally includes the class name and a hexadecimal hash representation.

```java
class Student {
    private final String name;

    Student(String name) {
        this.name = name;
    }

    @Override
    public String toString() {
        return "Student{name='" + name + "'}";
    }
}
```

```java
Student student = new Student("Rahul");
System.out.println(student);
```

Use it for readable output, debugging and logging. Avoid exposing sensitive information in `toString()`.

## 13. `clone()` Method

`Object.clone()` performs a field-by-field copy and is declared `protected`.

The conventional cloning mechanism requires the class to implement `Cloneable` and expose an appropriate override.

```java
class Student implements Cloneable {
    int id;

    Student(int id) {
        this.id = id;
    }

    @Override
    public Student clone() throws CloneNotSupportedException {
        return (Student) super.clone();
    }
}
```

- `Cloneable` is a marker interface.
- It does not declare a `clone()` method.
- Calling `Object.clone()` without implementing `Cloneable` results in `CloneNotSupportedException`.
- The default clone is shallow.

In modern application code, copy constructors or factory methods are often easier to understand and maintain.

## 14. Shallow Copy vs Deep Copy

**Shallow copy:** Creates a new outer object but copies references to nested objects. Both copies may share mutable nested objects.

**Deep copy:** Creates a new outer object and independent copies of the relevant nested mutable objects.

| Shallow copy | Deep copy |
|---|---|
| Copies field values | Copies fields and nested mutable objects |
| Nested references may be shared | Nested objects are independently copied |
| Usually simpler and cheaper | Requires more work and memory |
| Mutating a shared nested object affects both copies | Mutations to copied nested objects remain independent |

`Object.clone()` is shallow by default. Deep copying must be implemented explicitly.

## 15. Nested Classes

A nested class is declared inside another class.

Java has four commonly discussed forms.

### A. Static Nested Class

```java
class Outer {
    static class Nested {
        void display() {
            System.out.println("Static nested class");
        }
    }
}
```

Usage:

```java
Outer.Nested obj = new Outer.Nested();
obj.display();
```

It does not require an instance of the enclosing class.

### B. Member Inner Class

A non-static nested class associated with an instance of the enclosing class.

```java
class Outer {
    class Inner {
        void display() {
            System.out.println("Member inner class");
        }
    }
}
```

Usage:

```java
Outer outer = new Outer();
Outer.Inner inner = outer.new Inner();
inner.display();
```

It can access members of its enclosing instance, including private members.

### C. Local Inner Class

Declared inside a method or block.

```java
class Outer {
    void display() {
        class Local {
            void show() {
                System.out.println("Local inner class");
            }
        }

        new Local().show();
    }
}
```

### D. Anonymous Inner Class

A class without a declared name, created as part of an expression.

```java
abstract class Animal {
    abstract void sound();
}

public class Main {
    public static void main(String[] args) {
        Animal animal = new Animal() {
            @Override
            void sound() {
                System.out.println("Barking");
            }
        };

        animal.sound();
    }
}
```

Useful for one-off implementations of an interface or abstract class. For a functional interface, a lambda is often more concise.

## 16. Enum Types

An enum represents a fixed set of constants.

```java
enum Status {
    PENDING,
    APPROVED,
    REJECTED
}
```

Usage:

```java
Status status = Status.PENDING;
System.out.println(status);
```

Enums can also contain fields, constructors and methods, and can implement interfaces.

Common uses:
- Order status
- Payment status
- User roles
- Application states

## 17. Records (Java 16+)

A record is a concise class form intended for modelling data.

```java
record Student(int id, String name) {
}
```

Usage:

```java
Student student = new Student(101, "Rahul");

System.out.println(student.id());
System.out.println(student.name());
```

Java automatically provides:
- A canonical constructor (unless explicitly declared).
- Component accessor methods.
- `equals()`.
- `hashCode()`.
- `toString()`.

Important points:
- Records are implicitly final.
- Record components are private and final.
- Accessors use component names, not `get` prefixes.
- Records can implement interfaces.
- Records cannot extend another class.
- Records are shallowly immutable; a mutable object held in a component can still change.

Common use: DTOs and data-carrying values.

## 18. Sealed Classes (Java 17+)

Sealed classes restrict which classes can directly extend them or which interfaces can directly implement them.

```java
sealed class Shape permits Circle, Rectangle {
}

final class Circle extends Shape {
}

final class Rectangle extends Shape {
}
```

Each permitted direct subclass must declare itself as `final`, `sealed` or `non-sealed`.

```java
sealed class Shape permits Circle {
}

non-sealed class Circle extends Shape {
}
```

Benefits:
- Controlled inheritance.
- More predictable class hierarchies.
- Better domain modelling.
- Useful with pattern matching and exhaustive switch expressions.

## Quick Interview Revision

1. What does `super` refer to?
2. What is the difference between `final`, `finally` and `finalize()`?
3. Explain all four access levels.
4. What is the difference between association, aggregation and composition?
5. Explain IS-A and HAS-A.
6. What are coupling and cohesion?
7. Why is `Object` important?
8. Why should `equals()` and `hashCode()` be overridden together?
9. What does `toString()` return by default?
10. What is the purpose of `Cloneable`?
11. Differentiate shallow and deep copies.
12. Differentiate static nested and member inner classes.
13. What is an anonymous inner class?
14. What are enum types?
15. What are records?
16. What are sealed classes?

## Practice Tasks

- Demonstrate `super` and `final`.
- Create examples for all four access modifiers using packages.
- Model a `Car` and `Engine` relationship using composition.
- Override `equals()`, `hashCode()` and `toString()` in a class.
- Demonstrate shallow and deep copying with a nested mutable object.
- Create static nested, member inner, local and anonymous classes.
- Create an enum with fields and methods.
- Create a record for an API response.
- Create a sealed class hierarchy.

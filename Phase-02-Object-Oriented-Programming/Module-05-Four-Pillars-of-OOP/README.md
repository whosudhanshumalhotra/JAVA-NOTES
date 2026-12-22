# Module 05: Four Pillars of OOP

The four pillars of Object-Oriented Programming are **Encapsulation, Inheritance, Polymorphism and Abstraction**.

## 1. Encapsulation

Encapsulation bundles data and the methods that operate on it inside a class. It commonly uses private fields and controlled public methods.

```java
class BankAccount {
    private double balance;

    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    public double getBalance() {
        return balance;
    }
}
```

**Benefits:** Controlled access, validation, maintainability and data protection.

**Encapsulation vs data hiding**
- Encapsulation combines data and behaviour in one unit.
- Data hiding restricts direct access to internal implementation details.
- Private fields are commonly used to achieve data hiding.

## 2. Inheritance

Inheritance allows a class to acquire accessible members from another class. Java uses `extends` for class inheritance.

```java
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Barking");
    }
}
```

```java
Dog dog = new Dog();
dog.eat();
dog.bark();
```

### Types of Class Inheritance

**Single:** One child class extends one parent class.

```java
class Animal {}
class Dog extends Animal {}
```

**Multilevel:** A class extends a class that itself extends another class.

```java
class Animal {}
class Dog extends Animal {}
class Puppy extends Dog {}
```

**Hierarchical:** Multiple child classes extend the same parent.

```java
class Animal {}
class Dog extends Animal {}
class Cat extends Animal {}
```

### Multiple Inheritance and the Diamond Problem

Java does not allow a class to extend multiple classes.

```java
class A {}
class B {}

// Not valid Java:
// class C extends A, B {}
```

This avoids ambiguity when multiple parent classes provide competing implementations of the same method. This ambiguity is commonly explained using the **Diamond Problem**.

Java does support implementing multiple interfaces:

```java
interface A {
    void display();
}

interface B {
    void display();
}

class C implements A, B {
    @Override
    public void display() {
        System.out.println("Implemented");
    }
}
```

## 3. Polymorphism

Polymorphism means that the same operation or reference can work with different forms of objects.

Java commonly demonstrates two forms.

### Compile-Time Polymorphism: Method Overloading

Methods have the same name but different parameter lists. The compiler selects the applicable overload.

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

Changing only the return type does not create a valid overload.

### Runtime Polymorphism: Method Overriding

A subclass provides a compatible implementation of an inherited instance method.

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Bark");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal animal = new Dog();
        animal.sound(); // Bark
    }
}
```

The actual object type determines which overridden instance method executes.

### Overloading vs Overriding

| Overloading | Overriding |
|---|---|
| Same name, different parameter lists | Compatible method signature in a subtype |
| Usually in the same class | Involves inheritance or a subtype |
| Resolved at compile time | Instance method implementation selected at runtime |
| Return type alone cannot distinguish overloads | Return type must be compatible |
| Static methods can be overloaded | Static methods are hidden, not overridden |

### Dynamic Method Dispatch

Dynamic method dispatch is the runtime selection of an overridden instance method.

```java
Animal animal = new Dog();
animal.sound();
```

- Reference type: `Animal`
- Runtime object type: `Dog`
- Executed implementation: `Dog.sound()`

The reference type controls which members are accessible at compile time. The runtime object type controls the overridden instance method implementation.

## 4. Abstraction

Abstraction exposes essential operations while hiding implementation details.

Java provides abstraction through abstract classes and interfaces.

### Abstract Classes

An abstract class is declared using `abstract` and cannot be instantiated directly.

```java
abstract class Animal {
    abstract void sound();

    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Barking");
    }
}
```

Key points:
- Can contain abstract and concrete methods.
- Can have constructors.
- Can have instance and static fields.
- A concrete subclass must implement inherited abstract methods.

### Interfaces

An interface defines a contract that classes can implement.

```java
interface Vehicle {
    void start();
}

class Car implements Vehicle {
    @Override
    public void start() {
        System.out.println("Car started");
    }
}
```

Key points:
- A class uses `implements`.
- A class can implement multiple interfaces.
- Interface fields are implicitly `public static final`.
- Ordinary abstract interface methods are implicitly `public abstract`.
- Interfaces cannot be instantiated.
- Interfaces can also declare default, static and private methods.

### Abstract Class vs Interface

| Abstract class | Interface |
|---|---|
| Declared with `abstract class` | Declared with `interface` |
| Class extends it | Class implements it |
| Can have constructors | Cannot have constructors |
| Can have instance state | Fields are implicitly `public static final` |
| Can have abstract and concrete methods | Can have abstract, default, static and private methods |
| A class can extend only one class | A class can implement multiple interfaces |

**Choose an abstract class** when related classes need shared state or common implementation.

**Choose an interface** when defining a contract that may be implemented by unrelated classes.

## 5. Default and Static Interface Methods

A **default method** has an implementation and is inherited by implementing classes. It can be overridden.

```java
interface Vehicle {
    default void start() {
        System.out.println("Vehicle started");
    }
}
```

A **static interface method** belongs to the interface and is called using its name.

```java
interface Calculator {
    static int add(int a, int b) {
        return a + b;
    }
}

int result = Calculator.add(10, 20);
```

| Default method | Static method |
|---|---|
| Inherited as an instance method | Not inherited as an instance method |
| Can be overridden | Cannot be overridden |
| Invoked through an implementing object | Invoked through the interface name |

## 6. Functional Interfaces

A functional interface has exactly one abstract method. It may also contain default and static methods.

```java
@FunctionalInterface
interface Calculator {
    int add(int a, int b);
}
```

A lambda expression can provide its implementation:

```java
Calculator calculator = (a, b) -> a + b;
System.out.println(calculator.add(10, 20));
```

Output:
```text
30
```

Common functional interfaces from `java.util.function`:

| Interface | Purpose |
|---|---|
| `Predicate<T>` | Tests a condition and returns `boolean` |
| `Function<T, R>` | Accepts input and returns a result |
| `Consumer<T>` | Accepts input and returns no result |
| `Supplier<T>` | Supplies a value without input |

## Quick Interview Revision

1. Explain the four pillars of OOP.
2. How does encapsulation differ from data hiding?
3. Explain single, multilevel and hierarchical inheritance.
4. Why does Java not support multiple class inheritance?
5. What is the Diamond Problem?
6. Differentiate method overloading and overriding.
7. Explain compile-time and runtime polymorphism.
8. What is dynamic method dispatch?
9. Can an abstract class have a constructor?
10. Can an interface have implemented methods?
11. Differentiate abstract classes and interfaces.
12. What is a functional interface?
13. What are `Predicate`, `Function`, `Consumer` and `Supplier`?

## Practice Tasks

- Build a bank account class demonstrating encapsulation.
- Create an `Animal` inheritance hierarchy.
- Demonstrate method overloading and overriding.
- Demonstrate runtime polymorphism using a parent reference.
- Create an interface with default and static methods.
- Write a functional interface and implement it using a lambda.

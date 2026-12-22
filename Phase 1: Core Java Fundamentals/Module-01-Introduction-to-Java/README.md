# Module 01: Introduction to Java

---

# 1. What is Java?

Java is a high-level, class-based, general-purpose, object-oriented programming language designed to be platform-independent, secure, robust and portable.

It was developed by James Gosling and his team at Sun Microsystems and officially released in 1995.

### Why was Java developed?

Java was designed to make software development more portable, reliable and secure.

Its major objectives were:

- Platform independence.
- Object-oriented programming.
- Automatic memory management.
- Improved security.
- Portability across different operating systems.
- Support for network-based applications.

### Interview Questions

**Q1. What is Java?**

Java is a high-level, class-based, object-oriented programming language that uses bytecode and the JVM to achieve platform independence. It is widely used for enterprise applications, backend systems and distributed applications.

**Q2. Who developed Java?**

Java was developed by James Gosling and his team at Sun Microsystems. It was officially released in 1995.

**Q3. Why was Java developed?**

Java was developed to create portable, secure and reliable applications that could run on different platforms without requiring developers to rewrite the source code for each operating system.

**Q4. Is Java a purely object-oriented programming language?**

No. Java is not purely object-oriented because it supports primitive data types such as `int`, `char`, `boolean`, `float` and `double`, which are not objects.

**Q5. Is Java a compiled or interpreted language?**

Java uses both compilation and runtime execution techniques.

1. The Java compiler (`javac`) converts source code into bytecode.
2. The JVM loads and verifies the bytecode.
3. The execution engine interprets bytecode and uses JIT compilation to compile frequently executed code into native machine code.

Therefore, Java is commonly described as both compiled and interpreted.

---

# 2. Features of Java

Java provides several features that make it suitable for developing reliable and scalable applications.

| Feature | Explanation |
|---|---|
| Simple | Cleaner syntax than languages like C++ |
| Object-Oriented | Supports classes, objects, inheritance and polymorphism |
| Platform Independent | Bytecode runs on compatible JVMs |
| Secure | Provides bytecode verification and runtime security mechanisms |
| Robust | Strong type checking and exception handling |
| Multithreaded | Supports concurrent execution |
| Portable | Consistent behavior across platforms |
| High Performance | Uses JIT compilation and runtime optimizations |
| Distributed | Supports network-based applications |
| Dynamic | Supports runtime class loading |

### Interview Questions

**Q1. What are the main features of Java?**

Java's major features include platform independence, object-oriented programming, security, robustness, portability, multithreading, automatic memory management and high performance through JIT compilation.

**Q2. Why is Java called a simple language?**

Java is considered simpler than C++ because it removes or restricts several complex features, such as explicit pointer manipulation, operator overloading by users and manual memory deallocation.

**Q3. Why is Java called a robust language?**

Java is considered robust because it provides strong type checking, exception handling, automatic garbage collection and runtime checks that help reduce programming errors.

**Q4. Why is Java considered secure?**

Java provides security mechanisms such as bytecode verification, class loading controls, type safety and runtime access checks. These mechanisms help prevent unsafe operations.

**Q5. Does Java support multiple inheritance?**

Java does not support multiple inheritance through classes because it can create ambiguity, such as the Diamond Problem.

However, Java supports multiple inheritance of type through interfaces.

Example:

```java
interface A {
    void show();
}

interface B {
    void display();
}

class Demo implements A, B {

    public void show() {
        System.out.println("A");
    }

    public void display() {
        System.out.println("B");
    }
}
```

**Q6. Why is Java platform-independent but JVM platform-dependent?**

Java source code is compiled into platform-independent bytecode. However, each operating system requires a compatible JVM implementation to execute that bytecode.

The JVM interacts with the underlying operating system and hardware, making its implementation platform-specific.

---

# 3. Applications of Java

Java is widely used in:

| Domain | Applications |
|---|---|
| Backend Development | REST APIs, Spring Boot, Microservices |
| Banking | Transaction processing, banking systems |
| Enterprise Applications | ERP, CRM and business software |
| E-commerce | Payment and order management |
| Cloud Computing | Distributed services |
| Big Data | Hadoop ecosystem |
| Android | Android applications and libraries |

### Interview Questions

**Q1. Why is Java popular in backend development?**

Java is popular in backend development because it provides:

- Spring Boot ecosystem.
- Strong multithreading support.
- Database connectivity through JDBC and ORM frameworks.
- Mature security libraries.
- Scalability and maintainability.
- Microservices support.
- Strong enterprise adoption.

**Q2. Why do banks use Java?**

Banks use Java because it offers mature enterprise frameworks, strong type checking, extensive security libraries, transaction management, concurrency support and long-term maintainability.

**Q3. What is Spring Boot?**

Spring Boot is a Java-based framework built on top of the Spring Framework that simplifies the development of standalone, production-ready applications.

It reduces configuration requirements through auto-configuration, starter dependencies and embedded servers.

**Q4. Can Java be used for frontend development?**

Java is primarily used for backend and application development rather than browser-based frontend development.

Modern browser interfaces generally use HTML, CSS and JavaScript. Java can, however, be used for desktop interfaces and other client-side applications.

---

# 4. Java vs C vs C++ vs Python

| Parameter | Java | C | C++ | Python |
|---|---|---|---|---|
| Programming style | Primarily OOP | Procedural | Multi-paradigm | Multi-paradigm |
| Compilation | Bytecode | Native code | Native code | Usually bytecode through an interpreter |
| Platform | JVM-based | Target-dependent | Target-dependent | Runtime-dependent |
| Memory management | Garbage Collection | Manual | Manual/RAII | Automatic |
| Pointer manipulation | No direct pointers | Supported | Supported | No direct pointers |
| Multiple inheritance | Through interfaces | Not applicable | Supported | Supported |
| Typical usage | Backend, enterprise | Systems programming | Systems, games | AI, automation, web |

### Interview Questions

**Q1. What is the difference between Java and C?**

C is primarily a procedural programming language, whereas Java is primarily object-oriented.

C generally compiles into native machine code for a target platform, while Java compiles into bytecode executed by a JVM.

Java also provides automatic garbage collection, whereas C generally requires manual memory management.

**Q2. What is the difference between Java and C++?**

Java runs through the JVM and supports automatic garbage collection. C++ generally compiles into native machine code and provides more direct memory and hardware control.

Java does not support multiple inheritance through classes, whereas C++ does.

**Q3. What is the difference between Java and Python?**

Java is statically typed and generally requires explicit type declarations. Python is dynamically typed and has simpler syntax.

Java is commonly used in enterprise backend systems, while Python is widely used in automation, AI, data science and backend development.

---

# 5. Platform Independence and WORA

WORA stands for **Write Once, Run Anywhere**.

Java achieves platform independence through bytecode and the JVM.

### How does it work?

1. Write Java source code.
2. Compile it using `javac`.
3. Generate platform-independent bytecode.
4. Execute that bytecode using a compatible JVM.

Example:

The same compiled Java program can run on Windows, Linux and macOS without recompiling its source code, provided the required Java runtime environment and dependencies are available.

### Interview Questions

**Q1. What is platform independence?**

Platform independence means that compiled Java bytecode can run on different operating systems without requiring recompilation for each operating system, provided a compatible JVM exists.

**Q2. How does Java achieve platform independence?**

Java achieves platform independence by compiling source code into bytecode instead of directly generating operating-system-specific machine code. The JVM on each platform executes that bytecode.

**Q3. What is WORA?**

WORA means Write Once, Run Anywhere. It describes Java's ability to execute the same compiled bytecode on different platforms using compatible JVM implementations.

**Q4. Can a Java program run without JVM?**

A traditional Java bytecode application requires a JVM to execute. However, Java applications can also be compiled ahead of time into native executables using technologies such as GraalVM Native Image.

---

# 6. JDK, JRE and JVM

These three components are fundamental to understanding the Java ecosystem.

## JVM (Java Virtual Machine)

JVM is the virtual machine responsible for loading, verifying and executing Java bytecode.

Responsibilities:

- Class loading.
- Bytecode verification.
- Runtime memory management.
- Garbage collection.
- Bytecode execution.
- JIT compilation.

## JRE (Java Runtime Environment)

Traditionally, JRE refers to the environment containing the JVM and libraries required to run Java applications.

## JDK (Java Development Kit)

JDK provides the tools required to develop, compile, debug and run Java applications.

It includes:

- Java compiler (`javac`).
- Java launcher (`java`).
- JVM.
- Java standard libraries.
- Development and debugging tools.

### Difference Between JDK, JRE and JVM

| Component | Purpose |
|---|---|
| JVM | Executes bytecode |
| JRE | Provides the runtime environment |
| JDK | Provides development tools and runtime components |

**Remember:**

JDK = Development tools + Runtime components.

Modern Java distributions commonly provide a JDK without a separately packaged JRE.

### Interview Questions

**Q1. What is JVM?**

JVM stands for Java Virtual Machine. It is the runtime environment responsible for loading, verifying and executing Java bytecode.

**Q2. What is JDK?**

JDK stands for Java Development Kit. It provides the compiler, launcher, debugging tools and runtime components required to develop and execute Java applications.

**Q3. What is JRE?**

JRE traditionally stands for Java Runtime Environment. It provides the JVM and supporting libraries required to execute Java applications.

**Q4. What is the difference between JDK, JRE and JVM?**

JDK is used to develop Java applications, JRE provides the traditional runtime environment, and JVM executes Java bytecode.

**Q5. Can we compile Java code without JDK?**

No, the standard Java compiler `javac` is included in the JDK. A runtime-only installation does not normally include the compiler.

**Q6. Can we run Java code without JDK?**

Yes. A compatible Java runtime can execute compiled Java applications without requiring the full development kit.

---

# 7. How Java Works Internally

Java execution involves compilation followed by runtime execution.

## Stage 1: Compilation

The Java compiler converts source code (`.java`) into bytecode (`.class`).

```bash
javac HelloJava.java
```

## Stage 2: Execution

The JVM loads, verifies and executes the generated bytecode.

```bash
java HelloJava
```

### Java Execution Flow

```text
Java Source Code
       |
       v
HelloJava.java
       |
       v
Java Compiler (javac)
       |
       v
Bytecode
       |
       v
HelloJava.class
       |
       v
Class Loader
       |
       v
Bytecode Verification
       |
       v
JVM Runtime
       |
       v
Execution Engine
       |
       v
Interpreter / JIT Compiler
       |
       v
Machine Code
       |
       v
Execution
```

### Interview Questions

**Q1. What happens when we compile a Java program?**

The Java compiler checks the source code for compilation errors and converts valid code into JVM bytecode, which is stored in `.class` files.

**Q2. What is bytecode?**

Bytecode is an intermediate instruction set generated by the Java compiler. It is designed to be executed by a compatible JVM rather than directly by a physical processor.

**Q3. What is the role of the Java compiler?**

The Java compiler, `javac`, converts Java source code into bytecode and reports compilation errors.

**Q4. What is the role of JVM?**

The JVM loads classes, verifies bytecode, manages runtime memory and executes bytecode using interpretation and JIT compilation.

**Q5. What is JIT compilation?**

JIT stands for Just-In-Time compilation. It is a JVM optimization technique that compiles frequently executed bytecode into native machine code during runtime to improve performance.

**Q6. What is the difference between compiler and interpreter?**

A compiler translates source code or intermediate code into another representation before execution. An interpreter executes instructions at runtime.

Java uses a compiler to generate bytecode and a JVM execution engine that combines interpretation and JIT compilation.

---

# 8. Structure of a Java Program

Consider the following program:

```java
public class HelloJava {

    public static void main(String[] args) {

        System.out.println("Hello, Java!");

    }

}
```

### Explanation

| Component | Explanation |
|---|---|
| `public` | Access modifier |
| `class` | Declares a class |
| `HelloJava` | Class name |
| `static` | Allows invocation without creating an instance |
| `void` | Method returns no value |
| `main()` | Conventional application entry point |
| `String[] args` | Command-line arguments |
| `System` | Predefined class in `java.lang` |
| `out` | Static field representing standard output |
| `println()` | Prints text followed by a newline |

### Interview Questions

**Q1. Why is the main method static?**

The main method is static so that the JVM can invoke it without creating an object of the class.

**Q2. Why is the main method public?**

It is public so that the Java launcher can access the entry point from outside the class.

**Q3. Why does the main method return void?**

The conventional main method does not return a value to the Java launcher.

**Q4. What is String[] args?**

It is an array of strings used to receive command-line arguments passed when launching the application.

Example:

```java
public class Demo {

    public static void main(String[] args) {

        System.out.println(args[0]);

    }

}
```

Run:

```bash
java Demo Java
```

Output:

```text
Java
```

**Q5. Can we overload the main method?**

Yes. Java allows method overloading, including the main method. However, the Java launcher uses a recognized entry-point signature.

Example:

```java
public class Demo {

    public static void main(String[] args) {
        System.out.println("Original main");
    }

    public static void main(int number) {
        System.out.println(number);
    }
}
```

The launcher invokes the `String[]` version.

**Q6. Can we write a Java program without a main method?**

Yes. Java supports libraries, frameworks and other program structures that do not define their own main method. Some specialized launch mechanisms can also execute programs without a conventional main method.

However, a traditional standalone Java application generally uses the main entry point.

---

# 9. Java Compilation and Execution Commands

### Check Java version

```bash
java -version
```

### Check compiler version

```bash
javac -version
```

### Compile a Java program

```bash
javac HelloJava.java
```

### Execute a Java program

```bash
java HelloJava
```

### Compile into a separate directory

```bash
javac -d out HelloJava.java
```

### Execute using classpath

```bash
java -cp out HelloJava
```

### Interview Questions

**Q1. What is javac?**

`javac` is the Java compiler that converts Java source files into bytecode.

**Q2. What is java?**

`java` is the Java application launcher that starts the JVM and launches Java applications.

**Q3. What is a .class file?**

A `.class` file contains the bytecode generated by the Java compiler.

**Q4. Can we execute a .java file directly?**

Yes. Modern Java versions support source-file launch mode.

Example:

```bash
java HelloJava.java
```

The launcher compiles and executes the source file without requiring a separate manual compilation command.

---

# 10. Java Editions

## Java SE (Standard Edition)

Provides the core Java programming language and standard libraries.

Used for:

- Core Java applications.
- Desktop applications.
- General-purpose development.
- Backend application foundations.

## Jakarta EE (formerly Java EE)

Provides enterprise specifications and APIs for building large-scale enterprise applications.

Used for:

- Enterprise applications.
- Web applications.
- Distributed systems.
- Enterprise services.

### Interview Question

**Q. What is the difference between Java SE and Jakarta EE?**

Java SE provides the core Java language and standard APIs, whereas Jakarta EE provides additional enterprise specifications for developing large-scale web and enterprise applications.

---

# 11. Important Java Versions

| Version | Release Year | Important Features |
|---|---:|---|
| Java 8 | 2014 | Lambda expressions, Stream API, Optional |
| Java 11 | 2018 | Standard HTTP Client |
| Java 17 | 2021 | Sealed classes, pattern matching improvements |
| Java 21 | 2023 | Virtual threads, record patterns, pattern matching for switch |
| Java 25 | 2025 | Scoped Values, finalization of several modern language and runtime features |

### Interview Question

**Q. Which Java version should a developer learn?**

A developer should understand Java fundamentals and modern language features. Java 17 and Java 21 are particularly important in enterprise development, while Java 25 is the latest LTS release.

---

**Q. What is an IDE?**

IDE stands for Integrated Development Environment. It is software that provides tools such as a code editor, compiler integration, debugger and project management features to simplify software development.

---

# 12. Key Takeaways

1. Java is a high-level, class-based, object-oriented programming language.
2. Java was developed by James Gosling and his team at Sun Microsystems.
3. Java source code is compiled into bytecode.
4. JVM is responsible for executing Java bytecode.
5. JDK provides development tools and runtime components.
6. Java achieves platform independence through compatible JVM implementations.
7. JIT compilation improves runtime performance.
8. Java is widely used in backend and enterprise development.
9. Spring Boot is a major framework for building Java backend applications.

---

> Learning Rule: Understand the concept, explain it in your own words, write code, and then attempt the interview questions without looking at the answers.

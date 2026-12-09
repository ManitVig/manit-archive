---
title: Introduction to Java
parent: Object Oriented Programming System (OOPS)
nav_order: 11
---

# Introduction to Java

## Motivation

Before studying Java syntax, it helps to understand why the language and its platform are designed the way they are. The JVM/bytecode model targets portability, while Java's type system and standard libraries provide a consistent foundation for building applications. These ideas explain later topics such as compilation, object references, inheritance, and runtime behavior.

## 1. Definition and Nature of Java

**Java** is a high-level, general-purpose, class-based programming language and software platform. Java source code is compiled into **bytecode**, an intermediate instruction format, and executed by a **Java Virtual Machine (JVM)**. A compatible JVM allows the same class files to run on different operating systems and processor architectures, subject to runtime and library compatibility.

Java is statically typed: types are checked by the compiler, although some checks also occur at runtime. Java supports object-oriented programming, but it is not purely object-oriented: primitive values such as `int` and `boolean` are not objects. Java automatically manages ordinary heap-object memory; this does not remove the need to close files, sockets, and other external resources.

## 2. Features of Java

- **Platform independence:** Java compiles to JVM bytecode rather than directly to one processor's instruction set. Portability requires a compatible runtime and libraries.
- **Object-oriented support:** classes, objects, encapsulation, inheritance, interfaces, and polymorphism are language features.
- **Static type checking:** incompatible operations are caught at compile time where possible; casts, null use, and array indexing can still fail at runtime.
- **Automatic memory management:** garbage collection can reclaim unreachable objects; its timing is not guaranteed.
- **Robustness facilities:** exceptions, runtime type checks, and array-bound checks help detect errors.
- **Concurrency support:** threads, synchronization, and higher-level concurrency APIs are available.
- **Rich standard library:** collections, I/O, networking, utilities, and other common facilities are supplied.
- **Security mechanisms:** bytecode verification and runtime access controls contribute to security but do not make unsafe application design secure.
- **No general pointer arithmetic:** references provide access to objects without ordinary direct manipulation of memory addresses.

## 3. Java Platform Architecture

### Java Virtual Machine (JVM)
The JVM is an abstract machine defined by the Java platform. It loads class files, verifies bytecode, links classes, and executes instructions. Implementations may interpret bytecode, compile frequently used code to native instructions with just-in-time compilation, or combine strategies. The runtime also provides services such as memory management and exception support.

### Java Runtime Environment (JRE)
The JRE is the conceptual runtime combination of a JVM and libraries needed to execute Java applications. Packaging varies by distribution and release; a separate JRE installer is not necessarily available.

### Java Development Kit (JDK)
The JDK supplies development tools as well as runtime components. Common tools include `javac` (compiler), `java` (launcher), and diagnostic/documentation tools. Install a JDK to compile course programs.

### Bytecode and Class Files
The compiler translates `.java` source into bytecode stored in `.class` files. Bytecode is neither source code nor native machine code. A class loader locates classes as needed, and bytecode verification checks format and type-safety constraints before execution.

### Program Translation and Execution

```text
Hello.java --javac--> Hello.class (bytecode) --JVM--> execution on host
```

## 4. Structure of a Java Program

```java
package course.demo;

import java.util.Scanner;

public class Hello {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.println("Hello, Java!");
        System.out.println("Arguments: " + args.length);
    }
}
```

- A `package` declaration, if used, precedes imports and type declarations.
- `import` makes a type conveniently accessible by simple name; it does not copy source code.
- Conventionally, a public top-level type is stored in a file with the same name (`Hello.java`).
- `main` is the conventional application entry point. `public` allows launcher access, `static` means it can be called without an instance, `void` means it returns no value, and `String[] args` receives command-line arguments.
- Java is case-sensitive. Statements usually end in semicolons and braces delimit blocks. Comments include `//`, `/* ... */`, and `/** ... */` documentation comments.

## 5. Compile and Run

```sh
javac course/demo/Hello.java
java course.demo.Hello one two
```

Run from the classpath root corresponding to the package structure. Some newer Java releases support launching a single source file directly, but separate compilation makes the bytecode stage explicit.

## 6. Types, Variables, and Basic Syntax

Java types fall into two broad categories:

| Type family | Examples | Variable represents |
|---|---|---|
| Primitive | `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean` | A primitive value |
| Reference | Classes, interfaces, arrays, `String` | A reference to an object or `null` |

A declaration gives a variable a type. Local variables must be definitely assigned before they are read. Fields receive default values on object creation: numeric fields are zero, `boolean` fields are false, and reference fields are `null`. Widening numeric conversions are allowed in defined cases; narrowing conversions require explicit casts and may lose information.

```java
int count = 3;
double preciseCount = count;
String label = "OOP";

if (count > 0) {
    System.out.println(label + " " + preciseCount);
}
```

## 7. Object-Oriented Vocabulary

A **class** declares fields, constructors, and methods. An **object** is an instance created at runtime. A **reference variable** can refer to an object; multiple references may designate the same object. `new` creates an object and invokes a constructor. A **method** defines an operation. `this` refers to the current object. Java-specific inheritance and dispatch are covered in the Java Inheritance note; the existing Classes and Objects note remains the main treatment of the shared fundamentals.

## 8. Java Compared with C++

| Concern | Java | C++ |
|---|---|---|
| Compilation target | JVM bytecode | Usually target-specific object code/executable |
| Object access | References; no pointer arithmetic | Objects, pointers, and references |
| Lifetime | Garbage-collected objects; close external resources explicitly | Deterministic object lifetime; destructors and RAII are central |
| Class inheritance | One direct superclass; multiple interfaces | Multiple base classes supported |
| Dynamic dispatch | Overridable instance methods dispatch dynamically by default | Runtime dispatch requires virtual functions |
| User-defined operators | Not supported | Many operators may be overloaded |
| Generic programming | Generics | Templates, with different type-system and compilation behavior |

## 9. Key Terms

- **Compiler:** translates Java source to bytecode and reports compile-time errors.
- **Bytecode:** JVM instruction format stored in class files.
- **JVM:** loads, verifies, and executes bytecode.
- **JDK:** runtime components plus developer tools.
- **Portability:** running on compatible platforms; library and runtime requirements still apply.

## References

- E. Balagurusamy, *Object-Oriented Programming with C++*, 7th ed. (course textbook; supplement for Java topics).
- W3Schools, Java Introduction and Get Started: https://www.w3schools.com/java/java_intro.asp and https://www.w3schools.com/java/java_getstarted.asp
- Oracle Java documentation: https://docs.oracle.com/en/java/

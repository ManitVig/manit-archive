---
title: Polymorphism
parent: Object Oriented Programming System (OOPS)
nav_order: 7
---

# Polymorphism

## 1. Meaning and Motivation

### Motivation

Without a common polymorphic interface, a program that handles several related types often needs repeated type checks and separate branches for each type. Every new type then forces changes to client code. Polymorphism addresses this by letting clients invoke a common operation while the appropriate implementation is selected according to the relevant type information.

**Polymorphism** means “many forms.” In object-oriented programming, one interface or common operation can represent different behaviors, depending on the operation's compile-time form or the runtime object's type. Polymorphism helps client code depend on stable abstractions rather than concrete implementation details.

The word describes multiple mechanisms, not one feature. The principal distinction in C++ is **compile-time (static) polymorphism** versus **runtime (dynamic) polymorphism**.

## 2. Binding: When Is a Call Connected to Its Function?

### Motivation

To understand why one call can select different implementations, first ask when the program decides which function body a call refers to. This connection between a call and the function implementation it executes is called **binding**. The binding time distinguishes compile-time behavior from runtime behavior.

### Static Binding (Early Binding)

**Static binding**, also called **early binding** or **static dispatch**, connects a call to a specific function implementation during compilation. The compiler uses the declared types, expression form, and overload-resolution rules; the selected target does not change merely because an object referenced by a base pointer has a different derived type at runtime. Ordinary non-virtual member functions, overloaded functions, and operators use static binding. In C++, a call to a non-virtual base member through a base pointer is bound to the base member, even if the pointer refers to a derived object. Overload resolution is static even when the selected function is virtual: binding then selects the virtual function's signature, while runtime dispatch selects its final override.

### Dynamic Binding (Late Binding)

**Dynamic binding**, also called **late binding** or **dynamic dispatch**, postpones selection of the overriding function body until runtime. In C++, this occurs for a virtual function called through a base-class pointer or reference; the object's **dynamic type** determines the final overrider. In Java, eligible instance methods are dynamically dispatched by default. Static methods, fields, and non-overridable methods do not use this form of runtime method dispatch.

| Point of comparison | Static binding | Dynamic binding |
|---|---|---|
| Binding time | Compile time | Runtime |
| Main selection basis | Static/declared types and overload rules | Runtime object's dynamic type for a virtual/overridden method |
| Typical C++ cases | Non-virtual calls, overload resolution, templates | Virtual call through base pointer/reference |
| Typical Java cases | Overload resolution, static/private/final selection | Overridable instance-method call |
| Characteristic | Target fixed by compile-time selection | Override can vary with actual object |

Do not confuse **static binding** with the phrase **static polymorphism**: static binding describes when a call target is selected; static/compile-time polymorphism is a broad pedagogical category that often includes overloading, operator overloading, and templates. Likewise, dynamic binding is the mechanism commonly used to implement runtime polymorphism, not a synonym for every meaning of polymorphism.

## 3. Compile-Time Polymorphism

### Motivation

When several operations share a meaningful purpose but require different parameter types or compile-time type-specific implementations, separate names or manually duplicated code make interfaces harder to use and maintain. Compile-time polymorphism provides a uniform notation while letting the compiler select or generate the appropriate form before execution.

The compiler determines which function or operation is selected from declarations and argument types before execution.

### Function Overloading

**Motivation:** If similar operations need to accept different kinds or numbers of inputs, distinct function names make the interface cumbersome. Overloading lets one meaningful name serve several parameter signatures, while compile-time resolution preserves type checking.

Functions share a name but differ in parameter lists. The return type alone cannot distinguish overloads. The compiler uses argument count, types, conversions, and overload resolution rules to select a viable function.

```cpp
#include <iostream>
#include <string>

void display(int value) {
    std::cout << "integer: " << value << '\n';
}

void display(const std::string& value) {
    std::cout << "text: " << value << '\n';
}
```

Overloading is resolved at compile time; it is not runtime dispatch. A call may be ambiguous if multiple candidates are equally good.

### Operator Overloading

**Motivation:** Mathematical or domain operations on user-defined values are easier to read when they use familiar operator notation, provided the meaning remains natural and unsurprising.

C++ allows selected operators to be given meaning for user-defined types. The syntax of the operation remains fixed, and at least one operand must be a user-defined or enumeration type. Operator overloading does not alter precedence, associativity, or operand count. The full rules and examples belong in the existing Operator Overloading note.

### Templates

**Motivation:** Duplicating an algorithm for every data type creates maintenance work and risks inconsistent fixes. Templates let the compiler instantiate type-specific code from one generic definition.

A function or class template describes a family of functions/classes parameterized by types or values. The compiler instantiates a suitable form for concrete arguments. See the Templates note for deduction, specialization, and inheritance details.

## 4. Runtime Polymorphism in C++

### Motivation

When the exact subtype is known only while the program is running, compile-time selection cannot choose among subtype-specific behaviors. Runtime polymorphism lets code operate through a base-class contract and defer the choice of implementation until the actual object is known.

Runtime polymorphism uses a **virtual function** and a base-class pointer or reference. A derived class overrides the virtual function, and a call through the base interface selects the final overrider belonging to the object's dynamic type.

```cpp
#include <iostream>

class Shape {
public:
    virtual double area() const = 0;
    virtual ~Shape() = default;
};

class Circle : public Shape {
    double radius;
public:
    explicit Circle(double r) : radius(r) {}
    double area() const override {
        return 3.14159 * radius * radius;
    }
};

class Rectangle : public Shape {
    double width;
    double height;
public:
    Rectangle(double w, double h) : width(w), height(h) {}
    double area() const override {
        return width * height;
    }
};

void printArea(const Shape& shape) {
    std::cout << shape.area() << '\n';
}
```

`printArea` need not know whether its argument is a `Circle` or `Rectangle`; virtual dispatch selects the corresponding implementation. The reference is non-owning and must not outlive its referred object.

### Static Type and Dynamic Type

The **static type** is the type known to the compiler from a declaration or expression. The **dynamic type** is the actual most-derived object's type at runtime (for a polymorphic object). The static type controls which members are accessible and many compile-time checks; the dynamic type selects an overridden virtual function when called through a base reference/pointer.

### Override Rules and `override`

A derived function overrides a base virtual function only when its signature and relevant qualifiers match the virtual function's requirements. `override` asks the compiler to verify that an override actually occurs, catching misspellings or mismatched parameter/`const` qualifiers. A virtual function remains virtual in derived classes even if the `virtual` keyword is omitted there, but writing `override` is clearer.

## 5. Abstract Classes and Interfaces

### Motivation

Related types often share a contract even when some operations have no meaningful common implementation. Abstract classes and interface-like types express that contract, prevent incomplete base objects from being instantiated, and allow clients to program against a common type.

A class containing a pure virtual function (`= 0`) is abstract and cannot be instantiated directly. It can define common state and behavior while requiring derived concrete classes to supply selected operations. An abstract class may still have constructors, data members, and implemented methods.

A C++ interface is a design convention, often represented by a class with public pure virtual functions and a public virtual destructor. It is not a distinct language keyword. Java has a dedicated `interface` construct; see Java Inheritance and Polymorphism.

## 6. Virtual Destructors

### Motivation

If a derived object is destroyed through a base pointer, cleanup must reach the derived portion as well as the base portion. A virtual destructor makes destruction follow the same dynamic-type-aware behavior expected from other virtual operations.

When an object is deleted through a base pointer, the base destructor must be virtual for the derived destructor and full object cleanup to be reliably invoked through that base interface. A base class intended for polymorphic deletion should generally declare a public virtual destructor. If deletion through base pointers is intentionally forbidden, a protected non-virtual destructor can express that design.

Prefer automatic lifetime management and smart pointers such as `std::unique_ptr` when ownership is involved; a raw reference or pointer used for dispatch does not itself state ownership.

## 7. Object Slicing

### Motivation

Polymorphism is often lost accidentally when a derived object is copied into a base object by value. Understanding slicing explains why polymorphic objects are normally passed by reference or pointer instead.

Assigning or passing a derived object **by value** as a base object copies only the base subobject; derived-specific state is sliced away. To preserve runtime polymorphism, pass or store an object through a base reference/pointer (often a smart pointer for ownership), not a base value.

## 8. Hiding, Overriding, and Overloading

### Motivation

These terms describe different language rules but are frequently conflated. Separating them helps predict which candidate is visible, which overload is selected, and whether runtime dispatch will occur.

- **Overloading:** same name, distinct parameter lists; selection is compile-time.
- **Overriding:** derived implementation replaces a virtual base operation for dynamic dispatch.
- **Name hiding:** a derived declaration with a name may hide base overloads of that name during lookup; `using Base::name;` can reintroduce them where appropriate.

These are different mechanisms and are frequent exam and debugging distinctions.

## 9. Java Comparison

### Motivation

The same OOP idea appears in both course languages, but the dispatch rules differ. Comparing them prevents carrying C++ assumptions such as requiring an explicit `virtual` keyword into Java, or Java's default virtual dispatch into C++.

Java supports runtime polymorphism for overridable instance methods by default. A superclass or interface reference can hold a subtype object; the actual object's method implementation is selected at runtime. `static`, `private`, and `final` methods do not participate in ordinary overriding dispatch. Java overloading is still selected at compile time. Java fields are hidden, not dynamically overridden as methods are.

C++ requires virtual dispatch to be declared through `virtual` in the base interface. Java classes have one direct superclass but may implement multiple interfaces; C++ can inherit from multiple base classes. The languages share the conceptual idea of programming through an abstraction but differ in mechanics and lifetime rules.

## 10. Benefits and Trade-offs

**Benefits:** extensible implementations, replaceable components, reduced conditional logic in clients, and adherence to abstraction/open-closed design.

**Trade-offs:** extra indirection and design complexity, runtime dispatch costs, and potential ownership/lifetime hazards. Use polymorphism when types genuinely share a substitutable contract; do not introduce inheritance merely to reuse code when composition is more accurate.

## 11. Quick Comparison

| Mechanism | Decision time | Typical C++ example |
|---|---|---|
| Function overloading | Compile time | `print(int)` vs `print(string)` |
| Operator overloading | Compile time | `a + b` for a class |
| Templates | Compile/instantiation time | `std::vector<T>` |
| Virtual function override | Runtime | `Shape&` calling `area()` |

## 12. Common Misconceptions

- Overloading is not runtime polymorphism.
- A base pointer/reference does not by itself make a function virtual.
- A pure virtual function can have a definition, although the class remains abstract if it is pure.
- A virtual destructor is important for deletion through a base pointer, not a substitute for clear ownership.
- A base object passed by value cannot preserve the complete derived object.

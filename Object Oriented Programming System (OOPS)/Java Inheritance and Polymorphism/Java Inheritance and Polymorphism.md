---
title: Java Inheritance and Polymorphism
parent: Object Oriented Programming System (OOPS)
nav_order: 12
---

# Java Inheritance and Polymorphism

## Motivation

As programs grow, related classes often need to share a contract or common behavior while allowing specialized implementations. Inheritance and interfaces express these relationships; polymorphism lets client code use the common contract without knowing each concrete class. Studying Java's rules separately from C++ prevents assumptions about one language's dispatch or inheritance syntax from being applied to the other.

## 1. Meaning of Inheritance

**Inheritance** defines a new class (subclass/derived class) from an existing class (superclass/base class). The subclass inherits accessible behavior and may add state, add methods, or override eligible methods. Inheritance models a genuine **is-a** relationship and supports specialization and reuse. It also creates coupling: changes to a superclass can affect subclasses, so composition may be preferable when the relationship is not substitutability.

Java classes have one direct superclass. Every class other than `Object` ultimately derives from `java.lang.Object`. A class can implement multiple interfaces, providing multiple type contracts without multiple class inheritance.

## 2. `extends` and Access

```java
class Animal {
    private String name;

    Animal(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public void speak() {
        System.out.println("sound");
    }
}

class Dog extends Animal {
    Dog(String name) {
        super(name);
    }

    @Override
    public void speak() {
        System.out.println("bark");
    }
}
```

Private members are not directly accessible in a subclass, although inherited superclass methods can operate on private superclass state. `protected` permits access in subclasses and package context; public methods form the externally visible API. Java has no C++-style public/protected/private inheritance modes.

## 3. Constructors and `super`

Constructors are not inherited as ordinary methods. A subclass constructor must initialize its superclass portion. An explicit `super(arguments)` invokes a superclass constructor and must be the first constructor statement. If omitted, the compiler inserts a no-argument `super()` call; compilation fails if no accessible no-argument superclass constructor exists.

Construction proceeds from superclass state toward subclass state: superclass construction happens before subclass instance initialization/body. This ensures base invariants are established first. Calling overridable methods from constructors is hazardous because dynamic dispatch may reach subclass code before subclass initialization has completed.

`super.method()` explicitly invokes the superclass implementation. `super` is not a reference that can be stored like `this`.

## 4. Overriding and Dynamic Method Dispatch

An overriding method replaces an inherited instance-method implementation for subtype objects. Java dynamically dispatches eligible instance methods: the runtime object's class determines which override runs, even if the reference has a superclass type.

```java
Animal pet = new Dog("Milo");
pet.speak();              // prints bark
System.out.println(pet.getName());
```

The declared type `Animal` determines what operations are available at compile time; the runtime object `Dog` determines the override invoked. Use `@Override` so the compiler checks that the method really overrides an inherited method. The overriding method cannot reduce visibility and must satisfy the language's return and exception compatibility rules.

Overloading and overriding differ: overload selection uses compile-time argument types and signatures; override dispatch uses runtime object type for an instance method selected by the compiler.

## 5. What Is Not Dynamically Overridden

- **Fields:** fields are hidden, not overridden; field access is resolved from the reference's declared type.
- **Static methods:** a subclass may hide a static method, but calls are resolved by declared type rather than runtime dispatch.
- **Private methods:** are not inherited as overridable methods.
- **Final methods:** cannot be overridden.

Therefore, polymorphic behavior should be designed with instance methods in an appropriate superclass or interface, not fields or static methods.

## 6. Abstract Classes

An abstract class is declared with `abstract` and cannot be instantiated. It may hold state, constructors, concrete methods, and abstract methods without implementations. A concrete subclass must implement inherited abstract methods unless it too is abstract.

```java
abstract class Shape {
    abstract double area();

    void describe() {
        System.out.println("Area: " + area());
    }
}

class Circle extends Shape {
    private final double radius;

    Circle(double radius) {
        this.radius = radius;
    }

    @Override
    double area() {
        return Math.PI * radius * radius;
    }
}
```

Use an abstract class when related classes share state or substantial implementation. Use an interface when expressing a capability/contract that may apply across otherwise unrelated class hierarchies.

## 7. Interfaces

An **interface** declares a reference type and a contract. A class uses `implements` and must implement its abstract methods with public visibility. One class may implement multiple interfaces.

```java
interface Payable {
    double amountDue();
}

class Invoice implements Payable {
    @Override
    public double amountDue() {
        return 125.0;
    }
}

Payable bill = new Invoice();
System.out.println(bill.amountDue());
```

Interfaces can also define constants, default methods, static methods, and (in modern Java) private helper methods. Default methods provide behavior but can introduce conflict-resolution rules when multiple interfaces supply the same signature. Interface references let clients depend on a capability rather than a concrete class.

## 8. `final`

- A `final` variable can be assigned only once. A final reference cannot be redirected, but its referenced object can still be mutable.
- A `final` method cannot be overridden.
- A `final` class cannot be subclassed.

`final` is useful for invariants and preventing unintended extension; it does not by itself make an object immutable.

## 9. Upcasting, Downcasting, and Type Tests

Assigning a subtype reference to a compatible superclass/interface reference is an **upcast** and is safe:

```java
Animal animal = new Dog("Milo");
```

A downcast requests a more specific type and must be checked:

```java
if (animal instanceof Dog dog) {
    dog.speak();
}
```

An incompatible cast throws `ClassCastException`. Prefer designing a polymorphic method in the common contract rather than repeatedly testing subtypes and casting.

## 10. Substitutability and Design

A subtype should honor the behavioral promises of its supertype: callers using the base contract should not need special knowledge or face unexpected weakened guarantees. This is the practical substitutability principle behind useful inheritance. Favor composition when a type merely uses another object's behavior rather than being a valid specialized form of it.

## 11. Java and C++ Comparison

| Feature | Java | C++ |
|---|---|---|
| Class inheritance | One direct superclass | Multiple base classes allowed |
| Multiple contracts | Multiple interfaces | Multiple inheritance/interfaces by convention |
| Virtual dispatch | Eligible instance methods dynamic by default | Base function must be virtual |
| Override marker | `@Override` annotation | `override` keyword |
| Abstract operation | Abstract method/class | Pure virtual function/class |
| Constructor call | `super(...)` | Base initializer in member-initializer list |
| Virtual base inheritance | Not applicable | Supported to address repeated base subobjects in a diamond |

The detailed C++ inheritance rules remain in the existing user-authored Inheritance note. Runtime polymorphism concepts are further developed in the standalone Polymorphism note.

## 12. Summary

Inheritance expresses specialization; abstract classes and interfaces define reusable contracts; overriding supplies subtype-specific implementations; dynamic dispatch selects the implementation at runtime. Use inheritance only when the subtype is substitutable, keep fields encapsulated, and prefer interfaces/composition when they express the design more accurately.

---
title: Templates
parent: Object Oriented Programming System (OOPS)
nav_order: 8
---

# Templates

## 1. Motivation and Definition

A **template** is a compile-time pattern for defining functions or classes parameterized by types, values, or other templates. It supports generic programming: an algorithm or data structure is written once and instantiated for types that meet its requirements. Unlike Java generics' common type-erasure model, C++ templates generally produce type-specific specializations during compilation.

Templates are not dynamically typed. The compiler substitutes template arguments and checks whether the resulting operations are valid. A template may therefore compile successfully as a definition but fail when instantiated with a type that does not support the operations it uses.

## 2. Function Templates

```cpp
#include <iostream>

template <typename T>
T maximum(T first, T second) {
    return (first < second) ? second : first;
}

int main() {
    std::cout << maximum(4, 9) << '\n';
    std::cout << maximum<double>(2.5, 1.2) << '\n';
}
```

`typename T` declares a type parameter; `class T` is equivalent in this context. When possible, the compiler deduces `T` from function arguments. Explicit arguments such as `maximum<double>` can resolve ambiguity or request a particular specialization. The example requires `T` to support comparison with `<` and returning a compatible value.

### Multiple Parameters and Deduction

```cpp
template <typename T, typename U>
auto add(T left, U right) {
    return left + right;
}
```

With `auto` return type deduction, this form requires C++14 or later. Template argument deduction considers parameter types and argument expressions; it does not generally invent arbitrary conversions to force conflicting deductions. If an argument is an lvalue, reference parameters can preserve reference-ness; value parameters normally create a parameter object.

### Non-Type Template Parameters

A template parameter can be a compile-time value, such as an integer size:

```cpp
template <typename T, std::size_t Size>
struct Buffer {
    T elements[Size];
};

Buffer<int, 8> samples;
```

The exact permitted non-type template argument forms depend on the language standard. This technique is useful when a value affects a type's structure or compile-time behavior.

## 3. Overloading and Specialization

A function template may participate in overload resolution alongside ordinary functions and other templates. The compiler selects the best viable candidate according to matching and conversion rules; do not assume an ordinary function always wins.

**Specialization** supplies customized behavior for particular template arguments. Prefer overloading or factoring common behavior when it gives simpler, less surprising code. Full specialization of a class template is supported; function templates are typically customized through overloads rather than partial specialization.

## 4. Class Templates

A class template describes a family of classes. Each distinct set of template arguments identifies a specialization with concrete member types.

```cpp
#include <string>

template <typename T>
class Box {
private:
    T value;

public:
    explicit Box(T initialValue) : value(initialValue) {}

    const T& get() const {
        return value;
    }
};

int main() {
    Box<int> number{42};
    Box<std::string> word{"notes"};
}
```

Here `Box<int>` and `Box<std::string>` are distinct specializations. `explicit` prevents unintended implicit conversion from `T` to `Box<T>`. `const T&` avoids copying on access but is valid only while the `Box` object and its member remain alive.

### Multiple Type Parameters

```cpp
template <typename Key, typename Value>
struct Entry {
    Key key;
    Value value;
};

Entry<int, std::string> item{1, "one"};
```

## 5. Template Inheritance

A derived class may itself be a template and inherit from a specialization or from a dependent base.

```cpp
template <typename T>
class Base {
protected:
    T value;
};

template <typename T>
class Derived : public Base<T> {
public:
    explicit Derived(T initialValue) {
        this->value = initialValue;
    }
};
```

In a dependent base class, unqualified lookup may not find inherited names when the template is initially parsed. Use `this->value` or `Base<T>::value` to make dependent lookup explicit. Public inheritance should represent an is-a relationship; otherwise composition is often clearer.

## 6. Template Instantiation, Visibility, and Compilation

A specialization is generally instantiated when the compiler needs a concrete use. For this reason, template definitions are commonly placed in header files included by each translation unit that uses them. A declaration in a header with the definition hidden in one ordinary `.cpp` file may fail to link for unanticipated types unless explicit instantiation is used.

Template code can increase compilation time and executable size because many specializations may be generated. Diagnostics can be long because errors surface from deeply nested instantiations. Keep templates focused and errors understandable.

## 7. Constraints and Type Requirements

A template's body imposes requirements on its arguments: for instance, a sorting algorithm needs a way to compare elements. Modern C++ concepts can state such requirements explicitly and improve diagnostics. For introductory courses, the essential idea is that generic code is only valid for types supporting every operation it uses.

## 8. Standard Library Templates

The standard library uses templates extensively: `std::vector<T>` is a sequence container, `std::pair<A, B>` stores two values, and algorithms such as `std::sort` operate on iterator ranges. Prefer standard containers and algorithms when appropriate; they provide tested behavior and communicate intent.

## 9. C++ Templates and Java Generics

Both enable parameterized reusable code, but their semantics differ. C++ templates are instantiated by the compiler and can generate type-specific code; Java generics are primarily checked by the compiler and commonly implemented using type erasure, with restrictions on primitive type arguments and certain runtime operations. Do not transfer assumptions about one language's generic mechanism to the other.

## 10. Common Errors

- Forgetting to include the template definition where instantiation occurs.
- Using an argument type that lacks an operation the template body requires.
- Confusing type deduction with implicit conversion.
- Accessing dependent base members without `this->` or qualification.
- Overusing specialization rather than designing a clear common interface.
- Writing overly broad templates that accept types but fail with obscure diagnostics.

Compile with an explicit standard, for example `c++ -std=c++17 file.cpp` (or the standard required by the course/toolchain).

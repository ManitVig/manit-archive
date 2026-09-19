---
title: Inheritance
parent: Object Oriented Programming System (OOPS)
nav_order: 6
---

# Inheritance  
  
Inheritance is a feature of OOP that allows us to exercise reusability of code. It is a mechanism by which a class can reuse or acquire properties of another class known as the parent class or base class. The new class, borrowing the properties of the parent class is known as the child class or derived class or subclass.  
  
The derived class inherits some or all of the properties of the base class. A class can also inherit properties from more than one class or from more than one level. These different *hierarchal inheritance *processes are illustrated below.  
![(a) Single inheritance](Attachments/2201A7BE-CEDD-46A2-BF93-438D3C5CAC91.png)  
  
## Defining Derived Classes  
A derived class can be defined by specifying its relationship with the base class along with its own details. The general form of defining a base class is:  

```cpp
class derived_class_name: visibility-mode base_class_name {
    // class properties
}
```
  
The visibility-mode may either be *public* or *private*. The default visibility is *private*.  
  
When a base class is inherited privately, the public members of the base class become private members of the derived class.  
  
On the other hand, when the base class is publicly inherited, ‘public members’ of the base class become ‘public members’ of the derived class. In both cases, private members are not inherited and therefore, the private members of a base class will never become the members of its derived class.  
  
## Single Inheritance  
The following code samples illustrate single inheritance using both private and public visibility modes.  
  
```cpp
#include <iostream>
#include <string>

using namespace std;

class B {
    int a; // private, cannot be inherited

    public: 
        int b; //public, can be inherited

        void display(void) {
            cout << "a: " << a << "b: " << b;
        }

        void set_ab(int x, int y) {
            a = x; y = b;
        }

        int get_a() {
            return a;
        }

        void show_a() {
            cout << a << endl;
        }
};

class D: public B {
    int c;

    public:
        int mult() {
            c = b * get_a(); // public member function can be called.
        }

        void display(void) {
            cout << c << endl;
        }
};

class F: private B {
    int c;
    public:
        int mult() {
            c = b * get_a();
        }

        void display(void) {
            cout << c << endl;
        }
};

int main() {
    D d;
    F f;

    d.b = 20; // directly set public member of the base class
    d.set_ab(10, 20); // public member of the base class can be accessed

    d.show_a();
    d.mult();
    d.display();

    f.b = 20; // will error, b is inaccessible
    f.set_ab(1, 20), // set_ab is not accessible
    f.mult(); // accessible as public member of derived class
}
```
  
## Multilevel Inheritance  
It is not uncommon that a class is derived from another derived class. Some class A can serve as base class for B, which in turn can serve as base class  for C. This is known as multilevel inheritance.  
  
B is known as intermediate base class and ABC is called the inheritance path.  
  
![Base class](Attachments/24F941B9-324F-4E1E-AC9A-DA0C769D299F.png)  
  
## Making a Private Member Inheritable  
It is often required to keep data members secure from external manipulation hence they are given the visibility mode of private. Despite that we may require for child classes to access such members securely.  
  
C++ provides a third visibility mode for this use case called ***protected***. Protected members are accessible by member functions of a class but are not accessible from outside the class.   
  
When a protected member is inherited in public mode, it becomes protected in the derived class too and there is accessible by the member functions of the derived class. It is also ready for further inheritance.  
  
A protected member, when inherited privately, becomes private member of the derived class. Although it can be accessed by member functions of the derived class it cannot be inherited further.  
  
## Multiple Inheritance  
A class can inherit attributes of two or more classes, as shown in the figure below, this is known as *multiple inheritance*.  
  
![Fig. 8.8 Multiple inheritance](Attachments/119EC11F-0A0E-45C3-B295-1328FDE973AF.png)  
  
The syntax of a derived class with multiple base classes is as follows:  
  
```cpp
class D: visibility B-1, visibility B-2, visibility B-3, ... {
    // Body of D
}
```
  
Where visibility may either be public or private. The base classes are separated by commas.  
  
### Resolving Ambiguity  
When inheriting from multiple classes, it may occur that a function with the same name appears in more than one base class. In that case we specify which exact class’s function to be used using the scope-resolution operator (::).  
  
For example a derived class like so:  
  
```cpp
class P: public M, public N
```
  
Can call a function from either M or N using:  
  
```cpp
M :: display();

N :: display();
```
 
## Virtual Base Classes  
In complex inheritance relationships, it is possible for a derived class to derive properties of base class at some higher level from two or more different paths in the inheritance path. As shown here:  
![Grandparent](Attachments/C54F4B66-39CD-43C4-B70C-AFAF17580153.png)  
  
This results in ambiguity as the Child class inherits two copies of the properties of Grandparent class from both of its parent classes.  
  
Such duplication of inherited members due to multiple paths can be avoided by making the common base class (ancestor class) as a virtual base class while declaring intermediate base classes as shown below:  
  
```cpp
class A {...} //grandparent
class B: virtual public A {...} //parent 1
class C: virtual public A {...} //parent 2
class D: public B, public C {...} //child, only one copy of A will be inherited
```
  
When a base class is made **virtual**, C++ takes the necessary care to see that only one copy of the class is inherited, regardless of how many inheritance paths exist between virtual base class and a derived class.  
  
## Abstract Classes  
An abstract class is a class that is not used to create objects. An abstract class is designed only to act as a base class. A class can only be considered as an abstract class if it has at least one pure virtual function.  
  
The general form using abstract class is shown below:  
```cpp
class vehicle { //abstract base class
    private:
        data-type d1;
        data-type d2;
    public:
        virtual void spec() = 0; // pure virtual function
};

class LMV: public vehicle {
    public:
        void spec() {
            // LMV definition of spec function
        }
};

class HMV: public vehicle {
    public:
        void spec() {
            // HMV definition of the spec function
        }
}
```
  
## Derived Class Constructors  
If any base class does not have a parameterised constructor, then the derived classes need not have a constructor defined. However, if any base class does have parameterised constructor, the derived class must have a constructor and pass those arguments to the base class constructors.  
  
Constructors are executed in the order of inheritance. Base class constructors are executed first and then the derived class constructors are executed.  
  
![The general form of defining a derived constructor is](Attachments/BA8B0D79-10EB-4662-84AD-016EB6919FB8.png)  
  
Example:  
  
```cpp
D(int a1, int a2, int b1, float b2, int d1):
A(a1, a2), /* call to constructor A */
B(b1, b2) /* call to constructor B */
{
    d = d1; // executes its own body
}
```
  
## Member Classes: Nesting of Classes  
A class can also contain objects of other classes as its members directly by declaring them as member variables as shown below:  
  
```cpp
class alpha {...}
class beta {...}
class gamma {
    alpha a;
    beta b;
}
```
  
This approach takes a view that an object can be a collection of many other objects. This kind of relationship is called *containership* or *nesting.*  

---
title: Classes and Objects
parent: Object Oriented Programming System (OOPS)
nav_order: 2
---

# Classes and Objects  
  
## Classes as Extension of C Structures  
C language allows for related data of various datatypes to be packed together into a single compound user-defined data type through the use of structures. For Example -  
  
```c
struct complex {
    float real;
    float imaginary;
};
```
  
The structure defined above can be used to easily define complex numbers with both its components.  
  
While it is highly useful, the structures mechanism of C has its limitations. It can be used to define or re-define behaviour of operations based upon the data type it’s acting on. For example the following code is illegal in C:  
  
```c
complex a,b,c;

c = a + b;
```
  
Another important limitation is that C structures do not support data hiding. Structure members can be accessed and modified from anywhere in the code.  
  
C++ extends the functionality of C structures through *classes*, which allow for implementation of OOP concepts in C++ code.  
  
## Defining a Class  
A class defines the templates for creating objects. It encapsulates the data and functions associated with an object type together. Generally, a class declaration has two parts:  
1. Class members declaration  
2. Class function definitions  
  
Class members declaration describes the type and scope of its members. The class function definitions describe how the class functions are implemented. The general form of class distribution is:  
  
```cpp
class class_name {
    private:
        variable declarations;
        function declarations;
    public:
        variable declarations;
        function declarations;
};
```
  
The keywords *public* and *private* are known as visibility levels and allow us to implement data hiding. The members declared under the private label are known as private members and are only accessible from within the class. On the other hand, public members can be accessed by external code, outside the class.  
  
By default, all members are private.  
  
## Creation of Objects  
The declaration of a class itself doesn’t actually create object instance, i.e. memory for actually storing data associated with objects is not allocated just by declaring a class. Once a class has been declared, we can create variables of that type simply by using the class name like any other built-in data type variable:  
  
```cpp
class item {
    int number;
    float cost;
}; // class declaration for custom object data-type
```

```cpp
item x; // Object x created for type "item". Memory allocated for x
```
  
Any member (data and functions) associated with an object can be accessed using the “dot” operator. Only public members can be accessed from outside the class.  
  
When inside the class, we don’t need to use the “dot” operator and we can access private members directly by their identifier.  
  
## Defining Member Functions  
Member functions can be defined in two places:  
* Outside the class definition  
* Inside the class definition  
  
### Outside the Class Definition  
Member functions of class can be defined outside the class declaration using a function header with a ‘membership label’ that tells the compiler which class does the function belong to. The general form of a member function definition is:  
  
```cpp
return type class_name :: function_name(arguments) {
    Function body
}
```
  
The functions first need to declared inside the class before defining their behaviour outside.  
  
### Inside the Class Definition  
Member functions can also be defined directly inside the class declaration like so:  
  
```cpp
class item {
    int number;
    float cost;
    public:
        return function_name(arguments) {
            Function body
        }
}
```
  
A member function can be called only by an object of that class using the dot operator. However, a member function can call another member function of the same class using its name directly. This is called *nesting of member functions.*  
  
## Memory Allocation for Objects  
It is often stated that memory for objects is only allocated when they are declared and not when the class is declared. This statement is only partly true. Since, all objects belonging to the same class use the same member functions, memory for member functions are allocated only once when the class is declared. Only space for member variables is allocated separately for each object.  
  
## Static Data Members  
A data member of a class can be qualified as static and it will have the following properties:  
* It is initialised when the first object of a class is created.  
* Only one copy of that member is created for the entire class and is shared by all the objects of that class, no matter how many objects are created.  
* It is visible only within the class, but its lifetime is the entire program.  
  
Static variables are normally used to maintain values common to the entire class. Static member variables must be defined outside the class definition after they are declared inside the class. This is necessary because static data members are stored separately rather than as part of an object.  
  
## Static Member Functions  
Like static data members, member functions can also be declared as static. Static member functions have the following properties:  
* A static function can have access to only other static members (functions or variables) declared in the same class  
* A static member can be called using the class name, instead of objects, as follows:  

```cpp
class_name :: function_name;
```
  
## Classes as any other Data Type  
While classes have many specialised functionalities that is uncommon of built-in data types, classes are ultimately just another data type and can be used as any built-in data type:  
  
### To Declare Object Arrays  
```cpp
class_name object_array[size];
```
  
### As Function Arguments  
```cpp
return_type function_name(class_name object_name) {
    Function body
}
```
  
### As Function Return Types  
```cpp
class_name function_name(arguments) {
    Function body;
    return object;
}
```
  
## Friend Function  
While generally private members of a class are only accessible from inside the class, i.e. non-member functions cannot access private data of a class, there may possible exceptions where we would like two classes to share a particular function.  
  
To handle this case C++ provides a functionality known as* friendly functions*. Friendly functions are special functions defined outside a class, and can be shared by classes, but they have access to private data of these classes.  
  
A function can be declared friendly using the keyword **friend** in its declaration. The function should be defined elsewhere in the program like a normal C++ function. Friendly functions have the following properties:  
  
* It is not in the scope of the class to which it has been declared a friend.  
* Since it is not in the scope of the class, it cannot be called using the objects of that class.  
* It can be invoked like a normal function without the help of any object.  
* It cannot access the members names directly and has to use an object name and dot operator.  
* Usually, it has the same objects as arguments.  
  
Friend functions are often used in **operator overloading.**  
  
## Constant Member Functions  
If a member function does not alter any data in the class, then it can be declared as a constant member function using **const** keyword.  
  
## Local Classes  
Classes can be defined and used inside a function or a block. These are known as local classes. Local classes can use global variables and static variables declared inside the function but cannot use automatic local variables. They cannot have static members and member functions must be defined inside the local class.  
  
## Pointers to Objects & Members  
It is possible to take the address of a member of a class and assign to a pointer. A class member pointer can be declared using the operator (::*) which signifies that the pointer points to a class member. For example:  
  
```cpp
class A {
    private:
        int m;
    public:
        void show();
}
```

We can define a point to the member as follows:  
  
```cpp
int A::* ip = &A::m;
int *ip = &m; //won't work
```
The pointer **ip** can now be used to access the member m inside member functions.  
  
```cpp
cout << a.*ip; //display
cout << a.m; //same as above
```
  
We can also declare pointers to objects, and access its members using the object pointer dereferencing operator `->*`.  
  
```cpp
A a;
ap = &a; // pointer to object a
cout << ap -> *ip; // display m
cout << ap -> m; same as above
```

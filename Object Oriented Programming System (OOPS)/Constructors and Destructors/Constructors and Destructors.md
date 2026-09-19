---
title: Constructors and Destructors
parent: Object Oriented Programming System (OOPS)
nav_order: 3
---

# Constructors and Destructors  
  
## Constructors  
A constructor is a special member function which is used to initialise the objects of a class. It is special because it has the same name as the class name. The constructor is invoked whenever an object of the associated class is created.  
  
A constructor that accepts no parameters is called the *default constructor*. If no constructor is defined, the compiler supplies a default constructor.  
  
A constructor can be created follows:  
  
```cpp
class complex {
    float re;
    float im;
    public:
        complex(void); //constructor declared
};

//default constructor for class complex
complex :: complex(void) {
    re = 0;im = 0;
}
```
  
A constructor is invoked whenever an object of the class is created using the statement:  
  
```cpp
complex z1;
```
  
A constructor function have some special characteristics:  
* They should be declared in the public section.  
* They are invoked automatically when the objects are created.  
* They do not have return types.  
* They cannot be inherited, though a derived class can call the base class constructor.  
* Like any other C++ function, they can gave arguments.  
* Constructors cannot be virtual.  
* We cannot refer to their addresses.  
* An object with a constructor (or destructor) cannot be used as a member of a union.  
* They make implicit calls to the operators **new** and **delete** when memory allocation is required.  
  
### Need for constructors and destructors  
While objects of a class can be initialised with the desired values using standard member functions as follows:  
  
```cpp
class item {
    int x, y;
    
    public:
        void setvalues(void) {
            x = 0; y = 0;
        }
};

int main() {
    item a;
    a.setvalues();
}
```
  
We expect classes to behave like any other data-type. Using the above approach differentiates the behaviour of classes from the built-in data types for which variables can be initialised to the desired values in the same statement as they are declared. Hence, constructors allow us to do exactly that allowing for a standard pattern to be followed for creating and initialising variables no matter their type.  
  
## Parameterised Constructors  
In practice it is often needed to initialise different data members of an object to different desired values. For this, C++ allows constructors to accept in arguments.  
  
The constructors which can accept arguments are called *parameterised constructors.*  
  
```cpp
class complex {
    float re;
    float im;
    public:
        complex(float r, float i); //constructor declared
};

//parameterised constructor for class complex
complex :: complex(int r, int i) {
    re = r;im = i;
}
```
  
A parameterised constructor can be called in two ways: **explicitly** or **implicitly**  
  
```cpp
complex z1 = complex(1, 2); //explicit call

complex z1(1, 2); // implicit call
```
  
The parameters of constructor can be of any type except of the class to which it belongs. However, a constructor can accept a reference to its own class as a parameter.  
  
## Constructor Overloading  
It is allowed for a class to have multiple constructors defined of handling various cases of initialising an object. This is known as constructor overloading.  
  
## Constructors with Default Arguments  
Like any other function, it is possible to define constructors with default arguments.For example:  
  
```cpp
complex(float r, float i=0);
```
  
## Copy Constructor  
A copy constructor is used to declare and initialise an object from another object. For example, a copy constructor may be declared as:  
  
```cpp
class complex {
    float re;
    float im;
    public:
        complex(complex &c) {
            re = c.re; im = c.im;
        }; //copy constructor defined
};
```
  
Now the statement:  
  
```cpp
complex c2(c1);
```
  
Would define a  new object c2 and a the same time initialise it to the values of c1.  
  
## Dynamic Initialisation of Objects  
Dynamic memory allocations refers to the concept when memory for an entity of the program is allocated at runtime, rather than the compiler having determined the memory and scope of the entity automatically.  
  
Class objects can be initialised dynamically too. That is to say, the initial value of an object may be provided at run time.  
  
## Dynamic Constructors  
The constructors can also be used to allocate memory while creating objects. This enables us to allocate the right amount of memory for each object when the objects are not of the same size.  
  
Allocation of memory to objects at the time of their constructions is known as dynamic construction of objects. The memory is allocated using the **new **operator. Usage of dynamic construction is demonstrated with the code below.  
  
```cpp
#include<iostream>
#include<string>

using namespace std;

class String {
    char *name;
    int length;
    public:
        //default constructor
        String() {
            length = 0;
            name = new char[length + 1].;
        }

        // constructor 2
        String(char *s) {
            length = strlen(s);
            name = new char[length + 1];
            
            strcpy(name, s)
        }

        void display(void) {
            cout << name << "\n";
        }

        void join(String &a, String &b);
};

void String :: join(String &a, String &b) {
    length += b.length;
    delete name;
    name = new char[length+1] //dynamic allocation
    
    strcpy(name, a.name);
    strcat(name, b.name);
};

int main() {
    String name1("Joseph "), name2("Louis "), name3("Lagrange"), s1, s2;
    s1.join(name1, name2);
    s2.join(s1, name3);
    
    name1.display(); //prints Joseph 
    name2.display(); //prints Louis
    name3.display(); //prints Lagrange
    s1.display(); // print Joseph Louis
    s2.display(); // prints Joseph Louis Lagrange
    return 0;
}
```
  
The member function **join()**  concatenates the two string passed as arguments. It estimates the length of the new string and allocates memory for the combined string and then creates the same using the functions **strcpy()** and **strcat()**.  
  
## Constant Objects  
We may create constant objects using the **const** keyword before the object declaration. Any attempt to modify values of a constant object will result in a compile-time error. A constant object can only invoke constant member functions.  
  
## Destructors  
A destructor is a special function that is used to destroy the objects that have been created by a constructor. It is used to clear the memory that was allocated to the associated object.  
  
Like a constructor, a destructor is a member function with the same name as the class name preceded by the tilde(~) symbol.  
  
A destructor never takes any argument nor does it return any value. It will be invoked implicitly by the compiler upon exit from the program or when the object goes out of scope to clean up memory.   

---
title: Type Conversions
parent: Object Oriented Programming System (OOPS)
nav_order: 5
---

# Type Conversions  
  
When working with operations on basic types, C++ automatically performs type conversions based on the types of operands. The type of data to the right of the assignment in automatically converted to type on the left.  
  
Since the user-defined types are design by us to suit our requirements, the compiler does not support automatic type conversions for such data types. We must, therefore, design the conversion routes by ourselves.  
  
Three situations are possible in data conversion. Between incompatible types:  
1. Conversion from basic type to class type  
2. Conversion from class type to basic type  
3. Conversion from one class type to another class type  
  
## Basic to Class Type  
This can be achieved simply by the use of appropriate constructors:  
  
```cpp
class String {
    char* p;
    int length;

    public:
        String(char* c) {
            length = strlen(c);
            p = new char[length + 1];
            strcpy(p, c);
        }
};
```
      
```cpp
char* name1 = "Hello";
String s1 = String(name1);
```
  
The statements uses the constructor to convert from the basic type to user-defined type. This can also be done by calling the constructor implicitly using:  
  
```cpp
String s2 = name1;
```
  
## Class to Basic Type  
We cannot directly use constructors to convert from class types to basic types. For this, C++ provides the functionality to overload casting operators.  
  
For example we can allow conversion of our String type defined above using:  
  
```cpp
string :: operator char* () {
    return (p);
}
```
  
## Class to Another Class Type  
The conversion from one class to another class type can be achieved using both the constructor and casting operator overloading approaches. The difference between the approaches is where the conversion is routine is defined.  
  
Casting operator functions are defined for the source class and hence can directly access its private members.  
  
Constructors are defined on the destination class and this special class functions need to be used in order to access private members of the incoming source objects.  
  
These two approaches can be understood from the diagram below:  
![converted value of](Attachments/1F39D58E-E811-47EC-8A7E-9E4CE11DA11E.png)  

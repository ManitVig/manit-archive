---
title: Operator Overloading
parent: Object Oriented Programming System (OOPS)
nav_order: 4
---

# Operator Overloading  
  
It has been stated many times that C++ tries to make user-defined data types behave in much the same way as built-in data types. Operator overloading is another functionality provided by C++ that allows us to achieve that.  
  
Operator overloading allows to define new behaviour for built-in C++ operators for our user-defined types. We can overload all C++ operators except the following:  
* Class member access operators (., .*)  
* Scope resolution operator ( :: )  
* Size operator (sizeof)  
* Conditional Operator ( ?: )  
  
Although the semantics of an operator can be extended, we cannot change its syntax, the grammatical rules that govern its use such as number of operands, precedence, and associativity.  
  
## Defining an Operator Overloading  
To define additional task to an operator, we use a special function, called *operator function,* which describes the task. The general from of an operator function is:  
  
```cpp
return_type classname :: operator op(arglist) {
    Function body
}
```
  
**operator** *op* is the function name, where **operator** is a keyword.  
  
Operator functions must be either non-static member functions or friend functions. A basic difference between them is that a friend function will have one argument for unary operators and two for binary operators, while a member function will have no arguments for unary operators and one argument for a binary operator.  This is because the object used to invoke a member function has access to the calling object while that is not the case for friend functions.  
  
Arguments may be passed either by value or by reference.  
  
## Overloading Unary Operators  
We will demonstrate overloading of a unary operator using an example with the minus operator. The unary minus operator when applied to an object changes the sign of each of its data items.  
  
```cpp
#include <iostream>

using namespace std;

class space {
    int x;
    int y;
    int z;
    public:
        space(int a, int b, int c) {
            x = a;
            y = b;
            z = c;
        };
        void display(void);
        void operator- (); // overload unary minus operator
};

void space :: display(void) {
    cout << "x: " << x << " ";
    cout << "y: " << y << " ";
    cout << "z: " << z << endl;
}

void space :: operator- () {
    x = -x;
    y = -y;
    z = -z;
}

int main() {
    space S(10, -20, 30);
    cout << "S = "; //prints S = x: 10 y: -20 z: 30
    S.display();
    -S; // invokes the operator- () function
    cout << "S: \n";
    S.display(); //prints S = x: -10 y: 20 z: -30
    return 0;
}
```
  
## Overloading Binary Operators  
We will illustrate overloading of binary operators by defining the addition (+) operator for two complex numbers:  

```cpp
#include <iostream>

using namespace std;

class Complex {
    float re;
    float im;
    public:
        Complex() {
            re = 0; im = 0;
        };
        
        Complex(float r, float i) {
            re = r; im = i;
        };
        
        void display(void) {
            cout << "{" << re << ", " << im << "}" << endl; 
        };
        
        Complex operator+(Complex &c) {
            return Complex(re + c.re, im + c.im);
        };
};

int main() {
    Complex z1(1, 2), z2(-3, 4), z3;
    z3 = z1 + z2;
    cout << "z1 = "; z1.display(); //prints {1, 2}
    cout << "z2 = "; z2.display(); //prints {-3, 4}
    cout << "z3 = "; z3.display(); //prints {-2, 6}
    
    return 0;
}
```
  
## Overloading Binary Operators using Friend Functions  
We can overload operators by using friend function as well. In most cases, the result by either the use of friend function or a member function is the same. The added functionality of using friend function for operator overloading is that they can help us extend the functionality of an operator even when the operands are not of the same type or an operand is a built-in data type.  
  
The use of friend functions to overload an operator is demonstrated below: 

```cpp
#include <iostream>

using namespace std;

class Complex {
    float re;
    float im;

    public:
        Complex() {
            re = 0; im = 0;
        }

        Complex(float r, float i) {
            re = r; im = i;
        }

        friend istream & operator >> (istream &, Complex &);
        friend ostream & operator << (ostream &, Complex &);

        friend Complex operator + (float, Complex);
        friend Complex operator + (Complex, float);
        friend Complex operator + (Complex, Complex);
};

Complex operator + (float f, Complex z) {
    return Complex(f + z.re, z.im);
};

Complex operator + (Complex z, float f) {
    return Complex(f + z.re, z.im);
};

Complex operator + (Complex z1, Complex z2) {
    return Complex(z1.re + z2.re, z1.im + z2.im);
};

istream & operator >> (istream &din, Complex &z) {
    cout << "Enter real component: ";
    din >> z.re;
    cout << "Enter imaginary component: ";
    din >> z.im;
    return (din);
};

ostream & operator << (ostream &dout, Complex &z) {
    dout << "{" << z.re << ", " << z.im << "}" << endl;
    return (dout);
};

int main() {
    Complex z1, z2;
    float f;

    cout << "Enter a complex number:\n";
    cin >> z1;

    cout << "Enter another complex number:\n";
    cin >> z2;

    cout << "Enter a real number: ";
    cin >> f;

    Complex z3 = z1 + z2;
    cout << "Sum of two complex numbers: " << z3 << endl;

    Complex z4 = f + z1;
    cout << "Sum of real and complex number: " << z4 << endl;

    Complex z5 = z2 + f;
    cout << "Sum of complex and real number: " << z5 << endl;
}
```
  
## Rules for Overloading Operators  
1. Only existing operators can be overloaded. New operators cannot be created.  
2. Overloaded operator must have at least one argument of a user-defined type.  
3. Overloaded operators follow the syntax rules of the original operators. They cannot be overridden.  
4. There are some operators that cannot be overridden.  
5. We cannot use friend functions to overload some operators. However, member functions can be used to overload them.  
6. Unary operators, overloaded by member functions take no explicit arguments and return no explicit values, but, those overloaded by friend functions, take one reference argument.  
7. Binary operators, overloaded by member functions take one explicit argument and those which are overloaded by friend functions take two explicit arguments.  
8. When using binary operators overloaded through a member function, the left-hand operand must be an object of the relevant class.  
9. Binary arithmetic operators such as +, -, *, and / must explicitly return a value. They must not attempt to change their own arguments.  
![Table 7.1 Operators that cannot be overloaded](Attachments/60701093-04E5-4A12-A27C-189ED337ADCB.png)  

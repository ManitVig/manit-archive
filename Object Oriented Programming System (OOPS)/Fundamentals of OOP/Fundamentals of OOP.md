---
title: Fundamentals of OOP
parent: Object Oriented Programming System (OOPS)
nav_order: 1
---

# Fundamentals of OOP  
  
Software development is an ever evolving and dynamic paradigm. With the advancement of computing, more-and-more problems, with a very wide scope of requirements and complexities, have been tackled through software development. This has forced software engineers and the industry to continuously look for new approaches to software design and development.  
  
The primary goal of newer software design and development approaches to develop techniques that -  
* Better represent of real-world entities of problems into system design.  
* Create open, reusable, and extendible software modules.  
* Develop software modules that are tolerant to future changes.  
* Improve the quality of software and the quality of life of software developers.  
  
## Software Evolution  
Ernest Tello compared the evolution of software technology to the growth of a tree, Like a tree, the evolution of software has had distinct “phases” or  layers that have each built upon the last representing an improvement over the previous one.  
![Machine language](Attachments/F206BFB9-1B64-4BB6-96F2-0EBA768EAFC4.png)  
  
## Procedure-Oriented Programming  
Conventional programming, using high level programming languages such as C, Fortran, COBOL, is commonly known as procedure-oriented programming (POP).  
  
Procedure-oriented programming is a technique or pattern for designing software in which programs are constructed or written-as a list of tasks (i.e. procedurally) to be accomplished. These tasks are grouped using entities known as functions. Data is allowed to flow freely between the functions and is manipulated by the function.  
  
![Main Program](Attachments/AFBBF3C6-4FCA-4308-9A0A-AF675C03E100.png)  
  
This is a top-down approach to program design  
  
Data in a procedural may be **global** i.e. accessible by any function, or each function may have its **local** data. This creates the biggest drawback in procedural programming - that the flow of data is difficult to track. Global data is highly vulnerable and can be manipulated by any part of the program, hence modifying any external data structure requires modification in every part of the program that uses that data otherwise bugs will be encountered.  
  
## Object-Oriented Programming  
Object-oriented programming is a collection of methodologies and techniques to design software, where programs are structured into entities called *objects*. An object stores both data and functions that modify the data.  
  
Objects are created using templates defined in the program that layout the structure of the object. Multiple objects, or instances, with the same structure can be created using the one template.  
  
The data associated with an object may only be modified by functions associated with the same object. However, functions of one object can access the functions of other objects allowing for the flow of information and control through the program.  
  
![Object A](Attachments/49FEFBF4-AED9-41EC-BCED-994B65BD7843.png)  
  
## Key Concepts in OOP  
  
### Objects  
Objects are the basic run-time entities of an object-oriented system. Each object contains both data, and functions to manipulate the data. Objects take up space in memory and have associated addresses. Objects can interact with each other without having to know the details of each other’s data as long as the type of message accepted and type of response is known.  
  
### Classes  
Classes are templates for creating objects. Classes allow us to create user-defined types to create many instances of objects with similar properties. Classes layout the structure of data stored in an object along with their types, the functions associated with an object and the logical code of the functions.  
  
### Encapsulation  
The wrapping up of data and functions into a single unit (called class) is known as encapsulation. The data is not accessible to the outside world, and only to those functions which are wrapped in the class can access it. These functions provide the interface between the object’s data and the program. This insulation of data from direct access by the program is called *data hiding*.  
  
### Abstraction  
Abstraction refers to the act of representing essential features without including the background details or explanations. Classes use the concept of abstraction and are defined as a list of abstract attributes (data members), and expose functions (member functions or methods) to operate on these attributes.  
  
Since classes use the concept of data abstraction, they are known as *Abstract Data Types* (ADT).  
  
### Inheritance  
Inheritance is the process by which objects of one class acquire properties of objects of another class. The principle behind this is that each direct class shares common characteristics with its parent class.  
  
The concept of inheritance provides the idea of reusability and extensibility. Children classes share the properties of their parent classes, hence eliminating the need re-write code logic, and can extend over those properties by adding additional logic allowing for creation of additional features. This is one of the most powerful mechanisms of OOP.  
  
### Polymorphism  
Polymorphism, a greek term, that means the ability to take more than one form. In OOP, an operation may exhibit different behaviours in different instances depending upon the type of data used in the operation.  
  
For example, consider the addition operation. For two numbers, it will generate the sum. For strings, it will produce a new string by concatenation. Hence the operator exhibits different behaviour in different instances.   
  
This process of making an operator behave differently in different instances is known as operator overloading.  
  
### Dynamic Binding  
Binding refers to the linking of a procedure call to the code to be executed in response to the call. *Dynamic Binding* (also known as late binding) means the code associated with a given procedure call is not known until the time of call at run-time.  
  
It is associated with polymorphism and inheritance. The code to be run on a polymorphic function call depends on the dynamic type of that reference.  
  
### Message Passing  
An object-oriented program consists of a set of objects that communicate with each other. Objects communicate with one another by sending and receiving information much the same way as people pass messages to one another.  
  
A message for an object is a request for execution of a procedure, and therefore will invoke a function in the receiving object. Message passing involves the following structure -  
![employee.salary (name);](Attachments/4F6440F4-C140-4853-A701-7166EC866B02.png)  
  
## Benefits of OOP  
The principle benefits of OOP are -  
  
1. The object-oriented approach allows for a more natural modelling of real-word entities into software as many real-world entities follow a similar structure of self-contained properties (data) and  possible actions (functions) that they can perform. Inheritance of properties and abilities is also a common pattern in real-world entities.  
2. Through inheritance, we can eliminate redundant code and extend use of existing classes  
3. We can build programs from standard working modules that communicate with each other rather than having to start writing code from scratch. This leads to time-saving and increased productivity.  
4. The principle of data hiding helps the programmer build secure programs that cannot be Invaded by code in other parts of the program.  
5. It is possible to have multiple instances of an object to co-exist without any interference.  
6. It is easy to partition work in a project based on objects.  
7. The data-centred approach enables us to capture more details of a model in implementable form.  
8. Object-oriented systems can be easily upgraded from small to large systems.  
9. Message passing techniques for communication between objects makes interfacing with external systems much simpler.  
10. Software complexity can be easily managed.  
  
## Applications of OOP  
OOP is the current gold-standard of modern software system design. Countless programs written to solve complex real-world problems have been written using OOP techniques. Even languages or frameworks that aren’t fundamentally designed with OOP patterns, still borrow many concepts from it into their feature set.  
  
Real business systems are often complex and contain many objects with complicated attributes and methods. OOP is useful in these types of applications because it can simplify a complex problem.  
  
The most popular application of OOP has been in the area of user interface design such as windows. Hundreds of windowing systems have been built using OOP techniques. The promising areas of OOP include -  
* Real-time systems  
* Simulation and modelling  
* Object-oriented databases  
* Hypertext, Hypermedia and expert ext  
* AI and expert systems  
* Neural Networks and parallel programming  
* Decision support and office automation systems  
* CIM/CAM/CAD systems  

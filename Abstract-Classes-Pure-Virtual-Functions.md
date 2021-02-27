# Abstract Classes and Pure Virtual Functions

[Checkout the code here](https://github.com/JoanaMota/LearnCPP/blob/main/PassingFunctionsToFunctions/4_abstract_classes_pure_virtual_functions.cpp)

An **Abstract Class** is a class that contains methods which have no implementations, so pure virtual functions.

Pure virtual function:
```
virtual void speak() = 0;
```

Abstract classes cannot be instantiated. 
This because when we create a pure virtual function in an abstract class we reserve a slot for a function in the V table but it doesn't put any address in that slot hence the V table is basically incomplete. Since the V table for that abstract class is incomplete the compiler will not let you create an object for such class and it will display an error message whenever you try to do so.

The purpose of the Abstract Class is to force all the derived classes to implement their specific functionality of virtual functions.

You can, however, instantiate a pointer to an Abstract class and assigned it to the derived class.

A subclass of an abstract class needs to provide implementation for all pure virtual functions and if not that derived class is still an Abstract class. You have to define an implementation for all pure virtual functions in order to be able to instantiate it.

# Exercise Expected Output:
```
Woof
Labrador Running
New Labrador
New Labrador
New Labrador
New Labrador
New Labrador
Woof
Labrador Running
Labrador Running
```

# Pure Virtual Destructors

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/VirtualFunctions/11_pure_virtual_destructor.cpp)

Pure virtual destructors can be helpful when you have implementations for all the methods and still want the class to be Abstract so it cannot be instantiated.

One of the most important things to remember is that if a class contains a pure virtual destructor, it must provide a function body for the pure virtual destructor. 
This because destructors (unlike other functions) are not actually ‘overridden’, rather they are always called in the reverse order of the class derivation.

```cpp
class Base
{
public:
    virtual ~Base() = 0;
};
Base::~Base(){}
```

## Exercise Expected Output
```
Derived Class Destructor
Pure Virtual Base Class Destructor
```





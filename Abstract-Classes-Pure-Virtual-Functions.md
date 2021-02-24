# Abstract Classes and Pure Virtual Functions

[Checkout the code here](https://github.com/JoanaMota/LearnCPP/blob/main/PassingFunctionsToFunctions/4_abstract_classes_pure_virtual_functions.cpp)

An **Abstract Class** is a class that contains methods which have no implementations, so pure virtual functions.

Pure virtual function:
```
virtual void speak() = 0;
```

Abstract classes cannot be instantiated. The purpose of the Abstract Class is to force all the derived classes to implement their specific functionality of virtual functions.

You can, however, instantiate a pointer to an Abstract class an the assigned it to the derived class.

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





# Abstract Classes and Pure Virtual Functions

[Checkout the code here](https://github.com/JoanaMota/LearnCPP/blob/main/PassingFunctionsToFunctions/4_abstract_classes_pure_virtual_functions.cpp)

An **Abstract Class** is a class that contains at least one method which has no implementation, so pure a virtual function.

Pure virtual function:

```
virtual void speak() = 0;
```

Abstract classes cannot be instantiated.
This because when we create a pure virtual function in an abstract class we reserve a slot for a function in the V table but it doesn't put any address in that slot hence the V table is basically incomplete. Since the V table for that abstract class is incomplete the compiler will not let you create an object for such class and it will display an error message whenever you try to do so.

The purpose of the Abstract Class is to force all the derived classes to implement their specific functionality of virtual functions.

You can, however, instantiate a pointer to an Abstract class and assigned it to the derived class.

A subclass of an abstract class needs to provide implementation for all pure virtual functions and if not that derived class is still an Abstract class. You have to define an implementation for all pure virtual functions in order to be able to instantiate it.

## Exercise Expected Output:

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

## [Abstract Class VS Interface](https://github.com/JoanaMota/LearnCPP#abstract-class-vs-interface)

An Interface is implemented through an Abstract Class.

## Base class Parameterized Constructor in Derived class Constructor

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/parameterized_constructor_base_class.cpp)

```cpp
Derived(int j):Base(j)
{
    y = j;
    cout << "Derived Parameterized Constructor\n";
}
```

## The Diamond Problem

The diamond problem represents the inability of the programming language to support hybrid inheritance using multiple and hierarchical inheritance.
The issue occurs when a base class is inherited by two subclasses, and both subclasses are inherited by a fourth class. When this happens, we need to give the compiler a bit of guidance about the exact structure of inheritance we want.

```
        Person
      /        \
Student         Teacher
      \        /
          TA
```

The object created of type TA has two copies of all members of ‘Person’, this causes ambiguities.

```
Person(int)
Faculty(int)
Person(int)
Student(int)
TA(int)
TA Destructor
Student Destructor
Person Destructor
Faculty Destructor
Person Destructor
```

To avoid this we need to make the classes ‘Faculty’ and ‘Student’ as `virtual` base classes (Virtual Inheritance). When a base class is virtually inherited, the C++ compiler makes sure that this class is created only once. That means that all subclasses, like ‘Faculty’ and ‘Student’, will lead back to the same ‘Person’ base class, giving us the diamond structure we've wanted all along.

```
Person Default Constructor
Faculty(int)
Student(int)
TA(int)
TA Destructor
Student Destructor
Faculty Destructor
Person Destructor
```

Ok so now we only call the grandparent class (Person) once but it calls the Default Constructor not the desired Parameterized one. To fix this we need to call the Parameterized Constructor of the grandfather class (Person) in the grandson (TA) constructor.

```
Person(int)
Faculty(int)
Student(int)
TA(int)
TA Destructor
Student Destructor
Faculty Destructor
Person Destructor
```

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/diamond_problem.cpp)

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

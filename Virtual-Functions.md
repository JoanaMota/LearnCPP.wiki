# Virtual Functions and Runtime Polymorphism

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/VirtualFunctions/1_virtual_functions.cpp)

**Virtual Functions** are member functions of a base class that are redefined in a derived class.
A **Virtual Function** is a special type of function that, when called, resolves to the most-derived version of the function that exists between the base and derived class. This capability is known as **Polymorphism**. A derived function is considered a match if it has the same signature (name, parameter types, and whether it is const) and return type as the base version of the function. Such functions are called **overrides**.

`virtual` - used to tell the compiler to perform dynamic linkage

```cpp
class CName
{
public:
    virtual void func(void) {}
};
```

## What is Late Binding or Dynamic Linkage?
In Late Binding the function call is resolved during **Runtime** therefore the compiler determines the type of the object at runtime and then binds the function call.


## Rules for Virtual Functions:
- must be a member of a class
- can't have static members
- are accessed through object binder
- can be accessed by a friend of another class (is this true :confused:)
- must be defined in a base class
- we can't have a `virtual` constructor but will have a `virtual` destructor

# Virtual Functions and Default Arguments

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/VirtualFunctions/2_virtual_functions_default_args.cpp)

```cpp
class Base
{
public:
    virtual void display(int a = 0){}
};
class Derived : public Base
{
public:
    void display(int a){}
};
```

When the compiler checks that an argument is missing in a function call he substitutes it with the default value given in the declaration of the `virtual` function in the base class. So the value of the input value is substituted at **compile time** and the function is called at **runtime**.

## Exercise Expected Output:
```
Derived1 Class val: 0
Derived1 Class val: 2
Derived2 Class val: 0
Derived2 Class val: 2
```

# Virtual Functions and Derived Classes

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/VirtualFunctions/3_virtual_functions_derived_classes.cpp)

`virtual` key word can be only used on the declaration of the base class `virtual` function. The function will always be `virtual` for all derived classes and derived from derived classes.

## Exercise Expected Output:
```
Base Class
Derived Class
DerivedDerived Class
Derived Class
DerivedDerived Class
DerivedDerived Class
```
# :warning: Virtual Functions CAN'T be Static 

**Static Functions**, contrary to **Non Static Functions**, have no implicit `this` argument, therefore can only use static data members.   

## Rules on Static Functions:
- They can't access non static class members.
- They can't be declared as `virtual`.
- They can't have the same name as non static members that have the same argument types.

## But exactly why can't Virtual Functions be Static? :confused:
Because `virtual` functions are invoked when you have a pointer of reference to an instance of a class, and static functions are not tied to a particular instance they are tied to a class.
C++ does not have pointers to class so there is no scenario in which you should invoke a static function virtually.

So **Static Functions** can't be:
- virtual
- const

# Private Virtual Functions

Yup, Virtual Functions can be private.

[Checkout the code here](https://github.com/JoanaMota/LearnCPP/blob/main/VirtualFunctions/9_private_virtual_functions.cpp)

**Derived Classes can have private virtual functions that are public in Base Class**

This because when we create a pointer to the base class and upcast it to the derived class the access to those private virtual functions is governed by the access control of the Base Class. This is because access controls are checked at compile time, and the compiler has no idea what it might be actually pointing to (that's only known at runtime).

**Derived Classes can have public virtual functions that are private in Base Class**

We can access the private virtual method by making the `main()`(or the user of that class) as friend of the Base class.

> I can't see the purpose of this option, but good to know :confused: 

# Inline Functions

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/VirtualFunctions/10_inline_functions.cpp)

The main use of the Virtual function is to achieve runtime polymorphism and **inline** functions are actually used to increase the efficiency of the code.

The code of the **inline** function gets substituted at the point of an **inline** function call at compile time whenever the **inline** function is called. By default all the functions defined inside the class are implicitly or automatically considered as **inline** except virtual functions (Note that **inline** is a request to the compiler and its compilers choice to do inlining or not). 

So whenever a virtual function is called using the Base class reference or pointer it can't be **inline** but whenever it is call using the object without reference or point of that glass it can be **inline** because the compiler knows the exact class of the object at compile time.

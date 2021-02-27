# Virtual Destructors

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/VirtualFunctions/5_virtual_destructors.cpp)

```cpp
class Base
{
public:
    virtual ~Base(){}
};
```

When we create a pointer to a base class and assign it derived class and delete the pointer the destructor of the derived class is never called, which can result in a memory leak.

However, if we make the destructor of the base class `virtual` when we destruct the base class pointer we call first the Derived class destructor and then the Base class destructor.

## Exercise Expected Output
```
Derived Class Destructor
Base Class Destructor
```

# :warning: Constructors CAN'T be Virtual 

Because when an object has virtual functions it must have an associated v table which keep track of the addresses to the virtual functions for that class.
That would mean that an object must be instantiated firstly before a v table for that object could exist since the constructors are intended to instantiate and create the object. Therefore, there can't be no virtual constructor in C++.

When you call a constructor there is no object yet before a constructor is called. To initialize the object in a region of memory that region of memory has no type.

C++ being statically typed language, it is meaningless to the C++ compiler to create an object polymorphically. The compiler must be aware of the class type to create the object.

However, we delegate the action of creating objects to class hierarchy itself or to a function that behaves virtually. [See a good explanation and code example here](https://www.geeksforgeeks.org/advanced-c-virtual-constructor/)

[See also here a good explanation how to create also Virtual Copy Constructors](https://www.geeksforgeeks.org/advanced-c-virtual-copy-constructor/)
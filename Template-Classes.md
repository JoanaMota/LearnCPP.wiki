# Template Classes

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/Templates/2_template_classes.cpp)

Simple Example:

```cpp
template <class T>
class CTest
{
private:
    T m_obj;

public:
    CTest(T f_obj)
    {
        m_obj = f_obj;
    }
    ~CTest(){};

    inline void print()
    {
        std::cout << m_obj << std::endl;
    }
};
```

```cpp
CTest<std::string, int> test1("Hello World");
```

You can also add the definitions of the methods in a different file (`.inl`) like this:

> test.hpp

```cpp
#ifndef TEST_HPP_INCLUDED
#define TEST_HPP_INCLUDED
#include <iostream>

template<typename TType>
class MyClass
{
public:

    MyClass(){}
    void print(TType a);
    ~MyClass(){}
};
#include "test.inl"
#endif // TEST_HPP_INCLUDED
```

> test.inl

```cpp
#include "test.h"

template<typename TType>
void MyClass<TType>::print(TType a)
{
    std::cout << "MyClass: " << a <<std::endl;
}
```

:warning: Don't forget to include the `.inl` file at the end of the header file with the class definition.

# Exercise Expected Output

```
Hello World
---Calculator int 1---
Values are 4 and 20
Addition is 24
Subtraction is -16
Product is 80
Division is 0
---Calculator float 2---
Values are 4.5 and 20.8
Addition is 25.3
Subtraction is -16.3
Product is 93.6
Division is 0.216346
---Calculator float 3---
Values are 4 and 0
Addition is 4
Subtraction is 4
Product is 0
2_template_classes: 2_template_classes.cpp:41: T CCalculator<T>::div() [with T = float]: Assertion `0 != m_num2' failed.
[1]    15235 abort (core dumped)  ./2_template_classes
```

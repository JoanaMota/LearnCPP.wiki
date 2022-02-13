# RValues and LValues

[Checkout the code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/20_rvalues_lvalues.cpp)

```cpp
int value = 7;
```

`value` : **LValue** because it's on the Left.

`7` : **RValue** because it's on the Right.

In C++ **LValue** is basically anything that you can take the address of. **RValues** on the other hand you cannot take the address since they denote temporary objects which are destroyed at the next semicolon.

For example:

```cpp
int *pValue1 = &value; // value is an LValue because you an take its address
// int *pValue2 = &7; // Does not work because 7 is an RValue
```

`++value` : Is an **LValue**.

`value++` : Is an **RValue**, because it needs to create a copy of the value in the middle.

`test()` : A return value from a functions is an **RValue**.

## LValue References

**LValue** References are normal references.

```cpp
CTest test1;
CTest &rTest1 = test1;
```

```cpp
CTest testClass(){
    return CTest();
}
...
const CTest &rTest2 = testClass();
```

In this case since a function returns always an **RValue** this should not work :confused:, however a `const` of **LValue** reference can in fact bind into **RValues**. This way the lifetime of the offline return from the function gets extended. So as long as the reference(`rTest2`) exists the object that is returned from `testClass()` will continue to exist.

## RValue References

**RValue** References are only introduced in C++11. A Reference to an **RValue** can be created like this:

```cpp
CTest &&rTest = Test();
CTest &&rTest = testClass();
```

```cpp
void check(const CTest &value)
{
    std::cout << "LValue function!" << std::endl;
}
void check(CTest &&value)
{
    std::cout << "RValue function!" << std::endl;
}
...
check(test1);       // LValue function!
check(testClass()); // RValue function!
check(CTest());     // RValue function!
```

**RValue** References are used for Move Semantics. Move semantics allows you to avoid unnecessary copies when working with temporary objects that are about to evaporate, and whose resources can safely be taken from that temporary object and used by another.


## Moving from **LValue**

Sometimes we want the compiler to treat an **LValue** as if it were an **RValue**, so it can invoke the move constructor, even though it could be potentially unsafe.

For this we can use `std::move(some_lvalue)` which casts an **LValue** to an **RValue**, thus enabling a subsequent move.

Example:
```cpp
unique_ptr<Shape> a(new Triangle);
unique_ptr<Shape> b(a);              // still an error
unique_ptr<Shape> c(std::move(a));   // okay
```

This way we made our intentions clear: "Dear constructor, do whatever you want with a in order to initialize c; I don't care about a anymore. Feel free to have your way with a."
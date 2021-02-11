# Template Specialization
[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/Templates/7_template_specialization.cpp)

When you create a template function but want it to behave differently for a specific data type.

## Function
```cpp
template <class T>
void func(T a){}
// Template specialization
template <>
void func<int>(int a){}
```
```cpp
func<char>('b');    // Main template function
func<int>(2);       // Specialization int
```
## Class
```cpp
template <class T>
class Test
{
public:
    Test(){}
};
// Template specialization
template <>
class Test<int>
{
public:
    Test(){}
};
```
```cpp
Test<double> t2; // Main Template Constructor
Test<int> t3;    // Specialization int
```

Why use **Template Specialization** instead of plain **Overloading** ? :confused:
Checkout the differences between **Template Specialization** and **Overloading** [here](http://www.gotw.ca/publications/mill17.htm).

The main thing that you should take care is the order of prioritization:
1. Overloading with non-template function
2. Template Specialization function
3. Main Template function

# Exercise Expected Output
```
Main template function: b
Specialized template for integer data type: 2
Main template function: 2.22
Non Template function for double data type: 2.22
Main template function: 4.45355e+09
Main template function: Joana
Main Template Constructor
Main Template Constructor
Specialized Template Constructor
```
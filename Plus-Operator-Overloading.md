# Overloading the Plus Operator `+`

The plus operator assignment overload was implemented on the `complex` class from the previous exercise to sum complex numbers. 

[Checkout the code for the Complex Numbers class](https://github.com/JoanaMota/LearnCPP/blob/main/5_OperatorOverloading/complex.hpp)

[Checkout the code that uses the Complex Numbers class](https://github.com/JoanaMota/LearnCPP/blob/main/5_OperatorOverloading/4_overloading_plus_operator.cpp)

This can be declared as a **friend**, **free standing** and **member** function.
> The author prefers to implement them as free standing functions.

``` cpp
CComplex operator+(const CComplex &c1, double d)
{
    return CComplex(c1.getReal() + d, c1.getImaginary());
}
```
The first argument on the `+` operator is the one on the left.
With the above method definition only one of the following options works:
``` cpp
CComplex c;
c + 5 // OK
5 + c // NOT OK
```


`+` operator has right left associative, for example in:
```cpp
int value = 1 + 2 + 5;
// equal
int value = 1 + (2 + 5);
```
We first do `2 + 5` and then `1 + 7`.


**Exercise Expected Output**
```
Parameterized Constructor
Parameterized Constructor
Parameterized Constructor
(3,4) + (2,3) = (5,7)
Parameterized Constructor
Parameterized Constructor
(10,14)
Parameterized Constructor
Parameterized Constructor
(11,2)
Parameterized Constructor
(14,2)
Parameterized Constructor
(14,2)
Parameterized Constructor
Parameterized Constructor
Parameterized Constructor
Parameterized Constructor
Parameterized Constructor
Parameterized Constructor
(30,14)
```
# Overloading the Dereference Operator `*`
The dereference operator overload was implemented on the `complex` class from the other exercises to get the complex conjugate of a complex number. 

[Checkout the code for the Complex Numbers class](https://github.com/JoanaMota/LearnCPP/blob/main/5_OperatorOverloading/complex.hpp)

[Checkout the code that uses the Complex Numbers class](https://github.com/JoanaMota/LearnCPP/blob/main/5_OperatorOverloading/6_overloading_dereference_operator.cpp)

```cpp
CComplex operator*() const
{
    return CComplex(m_real, -m_imaginary);
}
```
Method is `const` because it does not change the object it returns a new one.

**Exercise Expected Output**
```
Parameterized Constructor
(3,2)
Parameterized Constructor
(3,-2)
Parameterized Constructor
(3,-2)
Parameterized Constructor
Parameterized Constructor
Parameterized Constructor
(7,1)
Parameterized Constructor
Parameterized Constructor
Parameterized Constructor
Parameterized Constructor
(7,-5)
```
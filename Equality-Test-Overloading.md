# Overloading The Equality Test
The equality operator assignment overload was implemented on the `complex` class from the other exercises to compare complex numbers. 

[Checkout the code for the Complex Numbers class](https://github.com/JoanaMota/LearnCPP/blob/main/5_OperatorOverloading/complex.hpp)

[Checkout the code that uses the Complex Numbers class](https://github.com/JoanaMota/LearnCPP/blob/main/5_OperatorOverloading/5_overloading_equality_test.cpp)

```cpp
bool operator==(const CComplex &other) const
{
    return (m_real == other.m_real) && (m_imaginary == other.m_imaginary);
}
bool operator!=(const CComplex &other) const
{
    return !(*this == other);
}
```

Both the input arguments and the method description must be `const` since the actual object will not change. 

**Exercise Expected Output**
```
Parameterized Constructor
Parameterized Constructor
Copy Constructor
Not equal
Not equal
Equal
Equal
```
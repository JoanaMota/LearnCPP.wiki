# Overloading the Left Bit Shift Operator `<<`
[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/5_OperatorOverloading/2_overloading_left_bit_shift.cpp)

We want to be able to do this:
```cpp
std::cout << obj << std::endl;
```
`std::cout` and `std::endl` return an object of type ostream.

We cannot implement the `operator<<` as we normally do because the first input argument of `<<` is an ostream object from `std::cout`. 

``` cpp
friend std::ostream &operator<<(std::ostream &f_out, const CTest &f_test)
{
    f_out << f_test.m_id << " : " << f_test.m_name;
    return f_out;
}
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
10 : Mike
10 : Mike
20 : Bob
```

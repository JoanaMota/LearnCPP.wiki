# Bind

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/29_bind.cpp)

`std::bind`

**Bind** allows the creation of _alias_ to functions, a bit like function pointers.

Bind function with the help of **placeholders**, helps to manipulate the position and number of values to be used by the function and modifies the function according to the desired output. **Placeholder** are represented by `_1`, `_2`, `_3`…

```cpp
int add(int a, int b, int c)
{
    return a + b + c;
}
```

```cpp
std::function<int()> cal = std::bind(add, 4, 5, 3);
cal(); // 4 + 5 + 3
```

```cpp
std::function<int(int, int, int)> cal = std::bind(add, std::placeholders::_1, std::placeholders::_2, std::placeholders::_3);
cal(1, 4, 5); // 1 + 4 + 5
```

When using methods of a class:

```cpp
class CTest
{
public:
    int multiply(int a, int b)
        return a * b;
};
CTest test;
auto cal = std::bind(&CTest::multiply, test, 10, std::placeholders::_1);
cal(5);
```

# Exercise Expected Output:

```
1 + 2 + 3 = 6
1 + 2 + 3 = 6
3 + 3 + 3 = 9
1 + 4 + 5 = 10
1 + 5 + 10 = 16
5 + 4 + 1 = 10
20 + 5 + 10 = 35
3 + 7 + 10 = 20
10 x 5 = 50
```

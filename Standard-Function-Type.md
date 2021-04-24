# The Standard Function Type

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/15_standard_function_type.cpp)

`std::function` is a general-purpose polymorphic function wrapper. It could wrap functions, functors, and lambda expressions allowing them to use the same argument type in the higher-order function.

```cpp
std::function<returnType(parametersTypes)>
```

Can be used to create a callable variable.

```cpp
std::function<int(int, int)> add = [](int a, int b) { return a + b; };
std::cout << add(5, 5) << std::endl;
```

Its a andy way of creating a type that can refer to anything callable. So we can also use this in an argument list of a function:

```cpp
void run(std::function<bool(std::string &)> check)
{
    std::string test = "dog";
    std::cout << check(test) << std::endl;
}
```

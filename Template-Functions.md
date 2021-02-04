# Template Function
[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/Templates/3_template_functions.cpp)

Simple Example

```cpp
template <class T>
void print(T n)
{
    std::cout << n << std::endl;
}
```

```cpp
print<std::string>("Hello");
print<int>(100);
```
```
Hello
100
Hello World
The larger between integers 1 and 5 is 5
The larger between floats 10.4 and 5.2 is 10.4
The larger between chanrs a and b is b
```
# `auto` Keyword

[Checkout some usage examples here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/2_auto.cpp)

```cpp
auto value = 7;
auto text = "Hello World";
```

This is particularly useful when you've got to declare a really long sort of type declarations in situations where C++ is somehow able to figure it out.

You can also use `auto` for return type in functions through **trailing return types (-> int)** :

```cpp
auto func()->int
{
    return 2;
}
```

This can be useful for `template` functions for example:

```cpp
template <class T>
auto func(T input)->decltype(input)
{
    return input;
}
```

## `decltype`

`decltype` inspects the declared type of an entity or the type of an expression. `auto` lets you declare a variable with particular type whereas `decltype` lets you extract the type from the variable so `decltype` is sort of an operator that evaluates the type of passed expression.

`decltype` can be also used to get the return type of a function like this:

```cpp
int get(){return 999;}

auto test() -> decltype(get()){
    return get();
}
```

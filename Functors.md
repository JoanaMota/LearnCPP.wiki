# Functors

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/PassingFunctionsToFunctions/5_functors.cpp)

A functor (or function object) is a C++ class that acts like a function. Functors are called using the same old function call syntax. To create a functor, we need to create a object that overloads the `operator()`.

It's an alternative to function pointer

Calling a functor looks like a functional call but it's not, it's only the round brackets operator being applied through functor object to the input value. Like this:
```cpp
MyFunctor(10);
// Same as
MyFunctor.operator()(10);
```

Functor Declaration:
```cpp
struct MatchTest
{
    // Overload the round brackets() operator
    bool operator()(std::string &f_text)
    {
        return f_text == "lion";
    }
};
```
Functor usage:
```cpp
MatchTest pred;
std::string value = "lion";

bool result = pred(value);
```

One advantages of functors to function pointers is that unlike regular functions, they can contain state, thus making them more flexible.

# Exercise Expected Output:
```
1
Text Matches!
Text Does Not Match!
```



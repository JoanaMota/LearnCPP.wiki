# Perfect Forwarding

`std::forward<T>`

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/28_perfect_forwarding.cpp)

Reference to reference is illegal in C++ ( `auto& &rx = x` ).

But when working with templates, references to references gets created during the process of template instantiation. For example, in a function which uses universal references, if we pass an integer variable (Lvalue), it gets instantiated with:

> void func(int& &&x)

But compiler later converts this to

> void func(int& x)

This conversion process is called **reference collapsing**.

Checkout more about reference collapsing and its rules [here](https://mainfunda.com/what-is-reference-collapsing/).

To prevent this we use **Perfect Forwarding**. Perfect forwarding allows a template function that accepts a set of arguments to forward these arguments to another function whilst retaining the lvalue or rvalue nature of the original function arguments.

The function `std::forward<T>` is required for solving the perfect forwarding problem. `std::forward<T>` will hence cast the argument as Rvalue only if T is encoded as Rvalue. This way we can preserve our RValue reference instead of being treated as an LValue.

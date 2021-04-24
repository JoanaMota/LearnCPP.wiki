# Lambda Expressions

[Checkout the code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/11_lambda_expressions.cpp)

A Lambda Expression allows us to write an inline function which can be used for short snippets of code that are not going to be reuse and not worth naming.

Simplest form of a Lambda Expression:

```cpp
[capture](parameters){method definition};
```

It's normally used as a function pointer.

```cpp
void test(void (*pFunc)())
{
    pFunc();
}
// ...
test( []() { std::cout << "Hello" << std::endl; } );
```

You can call a lambda expression when creating it with the following, but this is not widely used.

```cpp
[]() { std::cout << "Hello" << std::endl; } ();
```

## Parameters

Are passed through the curved brackets.

```cpp
auto pGreet = [](std::string name) { std::cout << "Hello " << name << std::endl; };
pGreet("Joana");
```

## Return Types

C++ can infer the return type if there is **only one**, so there is no need to specify in the lambda function.

```cpp
auto pSum = [](double a, double b) { return a + b; };
```

With more return types, we need to specify it with the **trailing return types (-> int)syntax**

```cpp
auto pDivide = [](double a, double b) -> double {
    if (b == 0.0)
    {
        return 0;
    }
    return a / b;
};
```

## Lambda Capture Expressions

To use the values of local variables we can't immediately use them because the lambda expression has its own scope. We can use the square brackets not to exactly to pass them but to **capture them** and use them inside the lambda expression.

Variables are captured by value or by reference.

Capture by value:

```cpp
// Capture one and two
[one, two]() { std::cout << one << ", " << two << std::endl; }();
// Capture all local variables
[=]() { std::cout << one << ", " << two << std::endl; }();
```

Capture by reference:

```cpp
// Capture three and update it
[&three]() {
    three = 7;
    std::cout << three << std::endl; // 7
}();
// Capture all local variables
[&]() {
    one = 10;
    two = 20;
    three = 30;
    std::cout << one << ", " << two << ", " << three << std::endl; // 10, 20, 30
}();
```

Mix between capture by value and reference

```cpp
// Capture all local variables by value but capture three by reference
[=, &three]() {
    // two = 8; Can't be change since it's passed by value
    std::cout << one << ", " << two << ", " << three << std::endl; // 1, 2, 3
    three = 9;
}();
std::cout << three << std::endl; // 9

// Capture all local variables by reference with some exceptions
[&, two, three]() {
    one = 100;
    // two = 20; Now this is passed by value so it can't be changed
    // three = 30; Now this is passed by value so it can't be changed
    std::cout << one << ", " << two << ", " << three << std::endl; // 100, 2, 3
}();
```

## Capturing `this` with Lambda Expressions

If we use lambda expressions inside a class and want to access the class's private members within the lambada function we need to capture `this`.

```cpp
auto pLambda = [this]() {}
auto pLambda = [var1, this, var2]() {}
auto pLambda = [=, this]() {} // DOES NOT WORK
auto pLambda = [&, this]() {} // WORKS
```

## `mutable` keyword in Lambdas

The `mutable` keyword allows the possibility of changing a variable that was passed by value within the lambda function.

```cpp
int var1 = 5;
[var1]() mutable {var1 = 6; std::cout << var1 << std::endl; }(); //6
std::cout << var1 << std::endl; // 5
```

Its only changing the copy of the variable pass by value, so it's only changed within the scope of the lambda function.

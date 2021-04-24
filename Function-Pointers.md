# Function Pointers

[Checkout the code for a simple intro on function pointers](https://github.com/JoanaMota/LearnCPP/blob/main/PassingFunctionsToFunctions/1_function_pointers.cpp)

```cpp
void test(){}

void (*pTest)() = test;
pTest();
```

```cpp
void test(int a){}

void (*pTest)(int) = test;
pTest();
```

An example of function pointers are `virtual`functions

## Exercise Expected Output

```
Hello
Hello
Hello
Hello 8
```

# Using Function Pointers

[Checkout the code for a simple example on how to pass function pointers as a function argument](https://github.com/JoanaMota/LearnCPP/blob/main/PassingFunctionsToFunctions/2_using_function_pointers.cpp)

```cpp
bool match(const std::string f_text)
{
    return f_text.size() == 3;
}
int test(bool (*pMatch)(std::string))
{
    bool a = pMatch("one");
}
```

## Exercise Expected Output

```
1
Counter count_if: 5
Our Counter: 5
```

# Virtual Functions, Object Slicing and Polymorphism

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/PassingFunctionsToFunctions/3_object_slicing_and_polymorphism.cpp)

In virtual functions we use function pointer implicitly. The `virtual` keyword is an instruction to call C++ to create a virtual table.

**Virtual Table** is a table of function pointers so that when you call a method in a child class via a pointer to the parent class C++ can do a look up to the table of function pointers and find the right function to call.

:warning: When we define a subclass we must have a default constructor in the parent class if we want to define a Copy Constructor in the parent class. Because when we define a Copy Constructor we lose the implicit no parameter constructor.

[Checkout more about Virtual Functions here](https://github.com/JoanaMota/LearnCPP/wiki/Virtual-Functions)

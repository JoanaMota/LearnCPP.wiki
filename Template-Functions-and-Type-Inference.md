# Template Function and Type Inference
[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/Templates/4_template_functions_type_inference.cpp)

When instantiating a template function, depending on the function declaration, we can or not instantiate it without specifying the type or not:
```cpp
print<std::string>("Hello");
print<int>(100);
print("Hello World");
print(6);   // Use non-template function if exists
print<>(6); // Use template version even without specifying the type

// show();
show<double>();
```

Template functions with no argument list, like `show()` need to know the type when instantiating the function because the compiler cannot know what is the type.

## Exercise Expected Output
```
Template version : Hello
Template version : 100
Template version : Hello World
Non-template function values: 6
Template version : 6
0
```
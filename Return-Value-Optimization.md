# Return Value Optimization

C++ can do something called **Return Value Optimization** which involves omitting or getting rid of extra copies of objects.
Some compilers can do this by default with a thing called [Copy elision](https://en.wikipedia.org/wiki/Copy_elision).

**Copy elision** is a compiler optimization technique that eliminates unnecessary copying of objects.

You can disable copy-elision with this flag `‑fno‑elide‑constructors`. This option is useful to observe (or not observe) the effects of return value optimization or other optimizations where copies are elided. It is generally not recommended to disable this important optimization.

For instance, in [this code example](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/18_elision_and_optimization.cpp) if we disable the optimization we would have the following output:

```
Default Constructor
Copy Constructor
Destructor
Copy Constructor
Destructor
Hello from Test
Destructor
```

This makes object initialization very inefficient since it is creating extra copies of objects.

Use the following line to compile the code without optimization:

> $ g++ -fno-elide-constructors -o 18_elision_and_optimization 18_elision_and_optimization.cpp

But now running the same code with optimization we get:

```
Default Constructor
Hello from Test
Destructor
```

C++ 11 actually solves this problem using something called **RValues References, move constructors and move assignment operators**.

# Constructors and Memory

[Checkout the code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/19_constructors_and_memory.cpp) to see an example on how to handle the memory of an array, that can be initialized within the Default Constructor, Parameterized Constructor, Copy Constructor and Assignment Operator, and how to correctly delete the memory on the Destructor.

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
Default Constructor
Copy Constructor
Destructor
Destructor
Destructor
```

The Copy Constructor is called when pushing back an object to the vector.

Even with the optimization we have this copying is still inefficient. However, C++ 11 actually solves this problem using something called **[RValue References](https://github.com/JoanaMota/LearnCPP/wiki/RValue-LValue-References#rvalue-references), [Move Constructors](https://github.com/JoanaMota/LearnCPP/wiki/Constructores#move-constructors) and [Move Assignment Operators](https://github.com/JoanaMota/LearnCPP/wiki/Constructores#move-assignment-operators)**.

# Constructors and Memory

[Checkout the code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/19_constructors_and_memory.cpp) to see an example on how to handle the memory of an array, that can be initialized within the Default Constructor, Parameterized Constructor, Copy Constructor and Assignment Operator, and how to correctly delete the memory on the Destructor.

# Copy Constructors

[Checkout the code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/19_constructors_and_memory.cpp)

Member function that initializes an object using another object of the same class.

```cpp
CTest(const CTest &f_other)
{
    m_pBuffer = new int[SIZE]{}; // initialize all to zero
    memcpy(m_pBuffer, f_other.m_pBuffer, SIZE * sizeof(int));
}
```

A call to the Copy Constructor can happen in any of the following 4 scenarios when:

- The compiler generates a temporary object
- An object is constructed or based on some another object of the same class
- An object of the class is returned by value
- An object of the class is passed (i.e., to a function) by value as an argument

# Move Constructors

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/23_move_constructores_move_assignment_operrator.cpp)

```cpp
CTest(CTest &&f_other)
{
    m_pBuffer = f_other.m_pBuffer;
    f_other.m_pBuffer = nullptr;
}
```

So now instead of calling the Copy Constructor it will call the Move Constructor.

```
Default Constructor
Move Constructor
Destructor
Destructor
```

Looks a lot like a Copy Constructor but it uses [RValue References](https://github.com/JoanaMota/LearnCPP/wiki/RValue-LValue-References#rvalue-references).
This way the input of a Move Constructor is a temporary object which we just want to use to steal its resources.

**Advantages:** In a Copy Constructor we have to allocate memory since we need to do a copy and in the Move Constructor we don't so it's more efficient.

# Move Assignment Operators

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/23_move_constructores_move_assignment_operrator.cpp)

Looks a lot like the [normal assignment operator `=`](https://github.com/JoanaMota/LearnCPP/wiki/Assignment-Operator-Overloading) and it also returns a reference to the class. However, instead of receiving a const [LValue Reference](https://github.com/JoanaMota/LearnCPP/wiki/RValue-LValue-References#lvalue-references) it receives a mutable [RValue References](https://github.com/JoanaMota/LearnCPP/wiki/RValue-LValue-References#rvalue-references).

```cpp
const CTest &operator=(CTest &&f_other)
{
    delete[] m_pBuffer;
    m_pBuffer = f_other.m_pBuffer;
    f_other.m_pBuffer = nullptr;
    return *this;
}
```

So just like Move Constructor, Move Assignment Operator is also more efficient with resource handling than the normal assignment operator.

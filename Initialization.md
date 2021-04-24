# Initialization

Differences between initialization in C++98 and C++11

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/7_8_initialization.cpp)

C++11 generalizes the usage of braces, which very useful for types like `vector`.

## C++98

### Integer

```cpp
int value = 5;
```

### String

```cpp
std::string text = "Hello";
```

### Array

```cpp
int values[] = {1, 5, 8, 8};
```

### Class / Struct

```cpp
struct S
{
    std::string text;
    int id;
} s1 = {"Hello", 5}, s2 = {"Hi", 9};
```

### Vector

```cpp
std::vector<std::string> strings;
strings.push_back("One");
strings.push_back("Two");
strings.push_back("Three");
```

## C++11

### Integer

```cpp
int value1{5};
int value2{};
```

### String

```cpp
std::string text{"Hello"};
```

### Array

```cpp
int numbers[]{1, 2, 4};
int numbers1[5]{}; // Initialize all to zero
int *pInts = new int[3]{1, 2, 4};
delete pInts;
```

### Pointers

```cpp
int *pSomething{&value1};
```

### Struct

```cpp
struct S
{
    std::string text;
    int id;
} s{"Joana", 4};
```

### Vectors

C++ uses **Initializer List** to be able to initialize vectors like this

```cpp
std::vector<std::string> strings{"one", "two", "three"};
```

# Initializer Lists

`#include <initializer_list>`

Initializer List is used in initializing the data members of a class.

`vector` uses `initializer_list` if you initialize a vector like this:

```cpp
std::vector<int> numbers{1, 2, 3, 4};
```

[Checkout an example of usage here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/9_initializer_list.cpp)

[For more information checkout here](https://www.geeksforgeeks.org/when-do-we-use-initializer-list-in-c/)

# Object Initialization, Default and Delete

[Checkout the code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/10_object_initialization_default_delete.cpp)

## Default

In this case with the default Constructor we recover a functionality that we lost with the parameterized constructor

```cpp
Test() = default;
Test(int f_id) : m_id(f_id){}; // Parameterized constructor
```

Here we are only emphasizing something that we already have

```cpp
Test(const Test &other) = default;
Test &operator=(const Test &other) = default;
```

## Delete

Delete Copy Constructor

```cpp
Test(const Test &other) = delete;
```

```
error: use of deleted function ‘Test::Test(const Test&)’
     Test test3 = test2;
                  ^~~~~
```

Delete the Assignment Operator

```cpp
Test &operator=(const Test &other) = delete;
```

```
error: use of deleted function ‘Test& Test::operator=(const Test&)’
     test3 = test1;
```

## Delegating Constructors

[Checkout the code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/17_delegating_constructors.cpp)

Constructor Delegation is the possibility of a constructor to call another constructor of the same class.

To simplify the constructors we can pass this:

```cpp
class CBefore
{
private:
    int m_x, m_y, m_z;
public:
    CBefore() : m_x{0}, m_y{0}, m_z{0} {}
    CBefore(int f_z) : m_x{0}, m_y{0}, m_z(f_z) {}
};
```

to this:

```cpp
class CAfter
{
private:
    int m_x, m_y, m_z;
public:
    CAfter() : m_x{0}, m_y{0}, m_z{0} {}
    // Constructor delegation
    CAfter(int f_z) : CAfter()
    {
        m_z = f_z;
    }
};
```

This away we don't need to repeat the other members initialization.

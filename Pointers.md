# Pointers

Normal pointers don't handle the deallocation of memory of the object they are pointing to, if not deleted. :waning:

For example if we don't delete the pointer that points to the `CTest` object its memory will not be deallocated, which can cause memory leaks.

```cpp
int main()
{
    CTest *t = new CTest(0);

    std::cout << "Right before return" << std::endl;
    return 0;
}
```

### Output:

```
Constructing 0
Right before return
```

Now when we delete the pointer the object gets destroyed.

```cpp
int main()
{
    CTest *t = new CTest(0);

    delete t;
    std::cout << "Right before return" << std::endl;
    return 0;
}
```

### Output:

```
Constructing 0
Destructing 0
Right before return
```

## Pointers and Memory leaks

```cpp
// pointer is destroyed because it goes out of scope,
// but not the object it pointed to. memory leak
if (1) {
 Foo *myfoo = new Foo("foo");
}


// pointer is destroyed because it goes out of scope,
// object it points to is deleted. no memory leak
if(1) {
 Foo *myfoo = new Foo("foo");
 delete myfoo;
}

// no memory leak, object goes out of scope
if(1) {
 Foo myfoo("foo");
}
```

:thinking: So what if we don't want to take care about correctly deleting every pointer when they get out of scope?

:sunglasses: So that's when **Smart Pointers** come to the rescue.

# [Smart Pointers](https://www.internalpointers.com/post/beginner-s-look-smart-pointers-modern-c)

For more information on how to use them checkout [this](https://www.geeksforgeeks.org/smart-pointers-cpp/).

## Unique Pointers

`#include <memory>`

`std::unique_ptr<type>`

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/30_unique_pointers)

**Unique Pointers** are smart pointers. A smart pointer behave like a normal pointers but they handle the deallocation of memory for you. So memory leaks can be avoided with smart pointers.

**Unique Pointers** destruct the memory when the pointer goes out of scope.

```cpp
int main()
{
    std::unique_ptr<CTest> pTest1(new CTest(1));
    {
        std::unique_ptr<CTest> pTest2(new CTest(2));
    } // pTest2 is destructed here
    return 0;
} // pTest1 is destructed here
```

`auto_ptr` is the same as `unique_ptr` but `unique_ptr` is the one used after C++11. Also you cannot use `auto_prt` in arrays

### Exercise Expected Output

```
7
Constructing 1
Hello 1
Constructing 2
Hello 2
Destructing 2
Constructing 55
Constructing Temp
Right before return
Destructing Temp
Destructing 55
Destructing 1
```

## Shared Pointers

`#include <memory>`

`std::shared_ptr<type>`

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/31_shared_pointers)

**Shared Pointers** are similar to unique pointers but they don't delete the memory associated with your objects until all the pointers that point at that object have gone out of scope. :warning:

The best way to use **Shared Pointers** is to use the `std::make_shared` macro which is more efficient.

With only one pointer pointing to the object:

```cpp
int main()
{
    std::shared_ptr<CTest> pTest1(new CTest(1));
    {
        std::shared_ptr<CTest> pTest2 = std::make_shared<CTest>(2);
    } // pTest2 is destructed here because it gets out of scope.
    std::cout << "Right before return" << std::endl;
    return 0;
} // pTest1 is destructed here
```

### Output:

```
Constructing 1
Constructing 2
Destructing 2
Right before return
Destructing 1
```

With more than one pointer pointing to the object:

```cpp
int main()
{
    std::shared_ptr<CTest> pTest3(nullptr);

    std::shared_ptr<CTest> pTest1(new CTest(1));
    {
        std::shared_ptr<CTest> pTest2 = std::make_shared<CTest>(2);
        pTest3 = pTest2;
    } // pTest2 is NOT destructed here when it gets out of scope.
    std::cout << "Right before return" << std::endl;
    return 0;
} // pTest1 is destructed here and now also pTest2 because pTest3 is only destructed here
```

### Output:

```
Constructing 1
Constructing 2
Right before return
Destructing 1
Destructing 2
```

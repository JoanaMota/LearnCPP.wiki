# Iterable Classes

By making our class iterable we can create a **Range Based For Loop**:

```cpp
CRing<std::string> textRing(3);
for (auto value : textRing)
{
    std::cout << value << std::endl;
}
```

Which is the same as this:

```cpp
CRing<std::string> textRing(3);
for (CRing<std::string>::CIterator it = textRing.begin(); it != textRing.end(); it++)
{
    std::cout << *it << std::endl;
}
```

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/6_making_classes_iterable.cpp)

So if we implement all the necessary methods and nested classes both `for` loops will work.

So we need to implement:

- nested iterator class
- begin method
- end method
- ++ operator
- \* operator
- != operator

Which we will implement on the nested template class `CIterator`.

[Checkout the implementation of the CIterator here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/ring.hpp)

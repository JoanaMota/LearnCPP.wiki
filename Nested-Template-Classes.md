# Nested Template Classes

[Checkout an use case for this here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/ring.hpp)

## Nested Class

```cpp
class CRing
{
public:
    class CIterator;
};

class CRing::CIterator{};
```

usage:

```cpp
CRing::CIterator iterator;
```

And now templated ...

```cpp
template <class Type>
class CRing
{
public:
    class CIterator;
};

template <class Type>
class CRing<Type>::CIterator{};
```

usage:

```cpp
CRing<std::string>::CIterator iterator;
```

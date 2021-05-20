# Casting???

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Cpp11NewFeatures/25_casting.cpp)

```cpp
float value = 3.23;
(int)value
int(value)
```

# Static Cast

```cpp
float value = 3.23;
static_cast<int>(value)
```

Casting a subclass to a main class can be done like the following:

```cpp
CChild child;
CParent *pParent = &child;
```

This just works without any explicit casting because the idea of polymorphism is that we can use a pointer or a reference to a subclass in any situation where we expect a pointer or reference to a superclass.

However, casting a main class to a subclass is possible with `static_cast`.

```cpp
CChild *pChild = static_cast<CChild *>(pParent);
```

:warning: **This is dangerous because `static_cast` is used at compile time and so there is no runtime checking** :warning:

You can also use `static_cast` to cast an [LValue Reference](https://github.com/JoanaMota/LearnCPP/wiki/RValue-LValue-References#lvalue-references) to an [RValue Reference](https://github.com/JoanaMota/LearnCPP/wiki/RValue-LValue-References#rvalue-references).

```cpp
CParent &&p = static_cast<CParent &&>(parent);
```

# Dynamic Cast

Casting a main class to a subclass is possible with `static_cast` but is dangerous because there is no runtime type checking.

For this you can use **`dynamic_cast` which checks types at runtime** to see if you are using a correct cast.

```cpp
CChild *pChild = dynamic_cast<CChild *>(pParent);
```

We need to make the main class functions `virtual` otherwise we will have an error.

> error: cannot dynamic_cast ‘pParent’ (of type ‘class CParent*’) to type ‘class CChild*’ (source type is not polymorphic)

With `dynamic_cast` if you cast a parent class to a child class it will return a `nullptr` in this situations. So you can add a check afterwards and don't get undefined behavior.

# Reinterpret Cast

This type of cast is not much used.

```cpp
CBrother brother;
CParent *pParent = &brother;
CSister *pSister = reinterpret_cast<CSister *>(pParent);
```

`reinterpret_cast` does a binary cast from one pointer to another, so it can cast almost anything to another but sometimes it does not make much sense.

`reinterpret_cast` can be used when neither `static_cast` nor `dynamic_cast` work, for example when casting a subclass to another subclass, but this should be handled with care. : warning:

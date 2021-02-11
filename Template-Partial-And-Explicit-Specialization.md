# Template Partial Specialization
[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/Templates/8_template_partial_specialization.cpp)

A class template can be partially specialized and/or fully specialized. A function template can only be fully specialized.

Difference between **Partial** Specialization and **Explicit** Specialization:

**Partial** specialization basically is a generalization of an explicit specialization.**Explicit** specialization only has a template argument list whereas a partial specialization has both a template argument list and a template parameter list as well.

```cpp
template <parameter-list> class-key class-head-name <argument-list> declaration
// OR
template <parameter-list> decl-pecifier-seq declarator <argument-list> initializer
```
```cpp
// Primary Template
template <class T, class U, int I>
struct Test
{
    Test(){}
};
// Partial Specialization
template <class T, int I>
struct Test<T, T *, I>
{
    Test(){}
};
```

The order of a partial specializations argument list `<T, T *, I>` is the same as the order of the primary template implied argument list `<class T, class U, int I>`.


The type of a non type template argument cannot depend on the template parameter of a partial specialization, for example:
```cpp
// Primary Template
template<int I, int J>
class X{};
// Partial Specialization NOT Allowed
template<int I>
class X<I*4, I+3>{};
// Partial Specialization Allowed
template<int I>
class X<I, I>{};
```

A partial specialization template argument list cannot also be the same as the list implied by the primary template and you would not have default values in template parameter list of partial specialization.

You can not have default values in the template parameter list of the partial specialization for non-type parameter template.

## Matching of class template partial specialization
### First condition
If the compiler finds only one specialization then the compiler generates a definition from that specialization.
### Second condition
If we have more than one specialization which of the specializations is the most specialized?
A template X is more specialized than a template Y if every argument that matches the one specified by X also matches the one specified by Y but not the other way around.
### Third condition
If the compiler does not find any matches then he generates a definition from the primary template.


> Huffff this was tiring! :disappointed_relieved:

## Exercise Expected Output
```
Primary template
Partial specialization 1
Partial specialization 2
Partial specialization 3
Partial specialization 4
```

# Template Explicit Specialization
[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/Templates/9_template_explicit_specialization.cpp)

When you instantiate a template with a given set of template arguments the compiler generates a new definition based on those template arguments. You can override this behavior of definition generation. You can instead specify the definition the compiler uses for a given set of template arguments. This is **Explicit Specialization**

```cpp
template<class T> void f(T t){};
// Explicit specialization of f with 'char' with the
// template argument explicitly specified:
template<> void f<char>(char c){}
// Explicit specialization of f with 'double' with the
// template argument deduced:
template<> void f(double d){}
```

## Exercise Expected Output
```
Primary Template 8
Explicit Specialization Default Arguments
Explicit Specialization <double,10>
```

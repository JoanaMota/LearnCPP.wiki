# Templates Intro

With Templates the implementation and the definitions must be together to be recognized by the compiler, so we cannot add the implementation in a separate `.cpp` file.

Therefore, normally a templated class goes in an header file and all the method implementation is `inline`.

There are ways of separating the declaration from the definition but they ara all a bit hacky. You can put the implementation in an `.inl` file.

`template <class T> ...`

`template <typename T> ...`

According to Scott Myers in Effective C++ (3rd ed.) item 42 the difference between the previous options is *nothing*.

> Advice is to use `class` if `T` will always be a class and `typename` if it will be another type (int, char* whatever). Consider it a usage hint :wink:

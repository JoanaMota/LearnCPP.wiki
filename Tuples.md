# Tuples

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/tuples.cpp)

`std::tuple<type1, type2, type3, ...>`

A `tuple` is an object that can hold a number of elements that can be of different data types. The elements are initialized as arguments in order in which they will be accessed.

Operations:

- `get()` : to access a tuple value and modify it.
- `make_tuple()` : assign tuples with variables.
- `tuple_size()` : returns the number of elements present in the tuple.
- `swap()` : swaps the elements of the two different tuples.
- `tie()` : unpacks the tuple values into separate variables. There are two variants of `tie()`, with and without “ignore” , the `std::ignore` ignores a particular tuple element and stops it from getting unpacked.
- `tuple_cat()` : concatenates two tuples and returns a new tuple.

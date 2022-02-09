# Vectors and Memory `std::vector`

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/2_Vectors_and_Memory.cpp)

[Vector in C++ STL](https://www.geeksforgeeks.org/vector-in-cpp-stl/)

Vectors are simply arrays which have wrapped grow/shrink functions.

Unlike static arrays, which are always of a fixed size, vectors can be grown. This can be done either explicitly or by adding more data. In order to do this efficiently, **the typical vector implementation grows by doubling its allocated space (rather than incrementing it) and often has more space allocated to it at any one time than it needs.** This is because reallocating memory is usually an expensive operation.

`size()` - Number of elements. **Resize** updates the vector size up or down

`capacity()` - Number of elements for which there is allocated memory. **Reserve** updates the vector capacity only up

**`vector` in Memory:**

The `vector` instance you have on the stack is a small object containing a pointer to a heap-allocated buffer, plus some extra variables to keep track of the size and and capacity of the vector. The heap-allocated buffer has a fixed capacity. When you reach the **end of the buffer, a new buffer will be allocated somewhere else on the heap** and all the previous elements will be moved into the new one. Their addresses will therefore change.

The storage is growing geometrically to ensure the requirement of the amortized O(1) `push_back()`. The growth factor is 2 (Capn+1 = Capn + Capn) in most implementations of the C++ Standard Library (GCC, Clang, STLPort) and 1.5 (Capn+1 = Capn + Capn / 2) in the MSVC variant.

# 2D Vectors `std::vector<std::vector<type>>`

:warning: A vector of vectors does not layout contiguously in memory, even if all vectors are resized.

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/3_2D_Vectors.cpp)

[2D Vector In C++ With User Defined Size](https://www.geeksforgeeks.org/2d-vector-in-cpp-with-user-defined-size/)

Like Matrixes.

## 2D Vector vs 2D Arrays

Since the 2D vector does not layout contiguously in memory like the 2D array accessing a 2D array can be faster.

[Checkout this code example which compares 2D `std::vector` with a 2D array and a 2D `std::array`](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/2d_vector_vs_array.cpp)

Time difference for this example:
```
Vector    access: 23551 Time: 300 nanoseconds
Array     access: 23551 Time: 206 nanoseconds
STL Array access: 23551 Time: 258 nanoseconds
```

:warning: We get a better performance with the simple 2D array.


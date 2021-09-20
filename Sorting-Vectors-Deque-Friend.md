# Sorting Vectors `std::sort` and Friends `friend`

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/11_sorting_vectors_deque_friend.cpp)

`std::sort`

`std::sort (element start, elment end)`

`std::sort (element start, elment end, function pointer algorithm)`

- Sort vector from one specified element to another.
- If the vector contains objects it is necessary to create a sort algorithm which can be:
  - operator < overload on the objects class
  - compare functions which can be passed to sort as a function pointer
- It is very costly in terms of computation (consider using `std::set` instead)

**`friend`**

- Friends are allowed to access private members;
- When a function with this prototype is found it will be made a friend to the class

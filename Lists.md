# Lists `std::list`

Lists are sequence containers like std::vectors but that allow non-contiguous memory allocation.

**List `std::list` -> [Doubly Linked List](https://github.com/JoanaMota/LearnCPP/wiki/Linked-List-Intro#doubly-linked-list)**

**Forward List `std::forward_list` -> [Singly Linked List](https://github.com/JoanaMota/LearnCPP/wiki/Linked-List-Intro#singly-linked-list)**

## Insertion and Deletion

```cpp
// Insert front and back
std::list<int> numbers;
numbers.push_back(1);
numbers.push_front(0);
// Insert middle
std::list<int>::iterator it = numbers.begin();
it++;
numbers.insert(it, 100);
// Delete
std::list<int>::iterator eraseIt = numbers.begin();
eraseIt++;
eraseIt = numbers.erase(eraseIt);
```

`remove()` - Removes all the elements from the list, which are equal to given element.

## Search

```cpp
td::list<int>::iterator findIter = std::find(numbers.begin(), numbers.end(), 1);
```

`sort()` - Sorts the list in increasing order.

...

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/4_lists.cpp)

[List in C++ Standard Template Library (STL)](https://www.geeksforgeeks.org/list-cpp-stl/)

[Difference Between Vector and List](https://www.geeksforgeeks.org/difference-between-vector-and-list/)

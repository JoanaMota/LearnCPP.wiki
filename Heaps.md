# Heaps

A **Heap** is a specific [Tree](https://github.com/JoanaMota/LearnCPP/wiki/Trees) based data structure in which all the **nodes** of tree are in a **specific order**. In a heap, each node can theoretically have any number of children.

:warning: In the STL, heaps's nodes have two children.

A heap is a useful data structure when it is necessary to repeatedly remove the object with the highest (or lowest) priority.

![](images/heap.png)

**Heaps** are an implementation of [**Priority Queues**](https://github.com/JoanaMota/LearnCPP/wiki/Stacks-Queues#priority-queue-stdpriority_queue).

### :warning:Priority queues can be implemented by heaps, and heaps can be implemented by arrays.

An advantage of Heaps vs Priority Queues is that since Heaps have access to the whole structure you can extract a sub-heap (that’s also a heap by construction) and use only that sub-heap.

## Types

- Max Heap : greatest value is on the root (top)
- Min Heap : smallest value is on the root (top)

## Implementing a heap

One implementation is to make a dynamic allocation for each **node**, with **2 pointers** pointing to its **children** (like a linked list).

But there is a more efficient implementation: representing it in the form of an **array**, by doing a **level order traversal** of the heap.

![](images/heap.gif)

A nice property of **binary trees** represented as **arrays** is that, to get to the left child of a node at a certain index i, we can just hop to the index (i + 1) \* 2 - 1 to get to the left child, and to the index (i + 1) \* 2 for the right child.

## Heaps in C++

> `#include <algorithm>`

```cpp
std::vector<double> numbers1 = {0.0, 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0};
std::vector<int> numbers2 = {3, 1, 6, 5, 4, 0, 7, 9, 2, 8};

std::make_heap(begin(numbers1), end(numbers1)); // 9 8 6 7 4 5 2 0 3 1
std::make_heap(begin(numbers2), end(numbers2)); // 9 8 7 5 4 0 6 1 2 3
```

### Checking if is a Heap

```cpp
std::is_heap(begin(numbers1), end(numbers1)) << std::endl;
auto heapUntil = std::is_heap_until(begin(numbers1), end(numbers1));
```

### Insertion

`std::push_heap`

**Time Complexity:** O(log n)

We need to make the new value bubble up its way through the heap. We compare it with its parent and, whenever it’s larger than its parent we swap them together.

![](images/add_to_heap.gif)

```cpp
numbers1.push_back(8.8);
std::push_heap(begin(numbers1), end(numbers1)); // 9 8.8 6 7 8 5 2 0 3 1 4
```

### Deletion

`std::pop_heap`

**Time Complexity:** O(log n)

:warning: We can only remove one element, the **top element**.

We start by swapping the top element with the last, and then the last one will bubble its way down to his final position by comparing to it's children.

![](images/remove_from_heap.gif)

```cpp
std::pop_heap(begin(numbers1), end(numbers1));
numbers1.pop_back();
```

### Sorting

`std::sort_heap`

**Time Complexity:** is maximum 2*N*log(N).

If we do `std::pop_heap` repeatedly but without popping back the elements from the vector, then the top elements are going to pile up at the end of the vector, in sorted order. Doing this as many times are as there are elements in the heap **ends up with a sorted vector and no more heap**.

```cpp
std::sort_heap(begin(numbers1), end(numbers1));
print(numbers1);
```

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Trees/heaps.cpp)

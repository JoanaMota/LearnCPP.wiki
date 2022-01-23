# Stacks, Queues, Deques and Priority Queues

Can be implemented with both linked-lists and vectors, however, the STL (Standard Template Library) also provides implementations for both stacks and queues as container adaptors, and deque as a sequence container.

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/10_stacks_and_queus.cpp)

## Stack - LIFO (Last In, First Out) `std::stack`

![](images/stack.png)

> `#include <stack>`

- `top` to access the top element(the last one in) (O(1))

```cpp
std::stack<CTest> testStack;

testStack.push(CTest("Mike"));
std::cout << testStack.size() << std::endl;
testStack.pop(); // Destroys last object
CTest test1 = testStack.top();
```

## Queue - FIFO (First In, First Out) `std::queue`

![](images/queue.png)

> `#include <queue>`

- `front` to access the first element(first in) (O(1)).

- `back` to access the last element(last in) (O(1)).

```cpp
std::queue<CTest> testQueue;

testQueue.push(CTest("Mike"));
std::cout << testQueue.size() << std::endl;
testQueue.pop(); // Destroys last object
CTest test2 = testQueue.front();
CTest test3 = testQueue.back();
```

For both:

- `push(val)` and `pop` to add and remove elements respectively (destroys the element) (O(1)).

- `emplace` to add new elements without creating a copy of the object to add to the container.

## Deque `std::deque`

![](images/deque.png)

> `#include <bits/stdc++.h>`

Similar to both `std::stack` and `std::queue` but you can access both ends. It's also revered a **D**ouble **E**nded **Que**ues.

- `front` to access the first element(first in) (O(1)).

- `back` to access the last element(last in) (O(1)).

- `push_front(val)`/`pop_front` to add/remove elements to the beginning O(1).

- `push_back(val)`/`pop_back` to add/remove elements to the end O(1).

- `emplace_front(obj)`/`emplace_back(obj)` to add new elements O(1).

- `insert(itr, val)` to insert element in the middle O(n).

```cpp
std::deque<int>::iterator it = dq.begin();
++it;
it = dq.insert(it, 105);
```

To find the correct iterator to insert in a sorted deque for instance you can use 
`lower_bound` or `upper_bound`:
```cpp
// nums = 1 2 5 8 
auto it = std::upper_bound(nums.begin(), nums.end(), 4);
nums.insert(it, 4);
// nums = 1 2 4 5 8 
```

:warning: It's also similar to vector since elements can be accessed through iterators.

```cpp
for (int val : dq)
    std::cout << val << " ";
```

As opposed to `std::vector`, the elements of a deque are not stored contiguously, typical implementations use a sequence of individually allocated fixed-size arrays, with additional bookkeeping, which means indexed access to deque must perform two pointer dereferences, compared to vector's indexed access which performs only one.

The storage of a deque is automatically expanded and contracted as needed. Expansion of a deque is cheaper than the expansion of a `std::vector` because it does not involve copying of the existing elements to a new memory location. On the other hand, deques typically have large minimal memory cost; a deque holding just one element has to allocate its full internal array (e.g. 8 times the object size on 64-bit libstdc++; 16 times the object size or 4096 bytes, whichever is larger, on 64-bit libc++).

## Priority Queue `std::priority_queue`

![](images/priority_queue.png)

> `#include <queue>`

In a priority queue, you can add successive pieces of data and retrieve the one that has the “highest priority” in constant time. In this type of containers the first element of the queue is the greatest of all elements in the queue and elements are in non increasing order (hence we can see that each element of the queue has a priority {fixed order}).

:warning: **Priority queues** does **not** give access to the element **most recently inserted** (the equivalent of back in the queue). Instead, the elements get swallowed up by the priority queue, and it only spits out the top element.

- `push`: add a new element to the queue O(log n)
- `pop`: remove the largest element of the queue O(log n)
- `top`: access the largest element of the queue O(1)

**Priority Queues** can be implemented with a **Heap**.

- Max Heaps : `std::priority_queue<int> pqueue`
- Min Heaps : `std::priority_queue<int, std::vector<int>, std::greater<int>> pqueue`

```cpp
std::priority_queue<int> pqueue;
pqueue.push(10);
pqueue.push(30);
pqueue.push(20);
pqueue.push(5);
pqueue.push(1); // 30 20 10 5 1
std::cout << "Top: " << pqueue.top() << std::endl; // 30
std::cout << "Size: " << pqueue.size() << std::endl; // 5
pqueue.pop(); // 20 10 5 1
```

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/priority_queue.cpp)

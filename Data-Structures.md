# Data Structures:

## Primitive Data Structures:

- `int`
- `float`
- `char`
- ...

## Non-Primitive or User-Defined Data Structures

### Linear

#### Static

- [Array](https://github.com/JoanaMota/LearnCPP/wiki/Arrays)
- Strings (Array of `char`s)

#### Dynamic

- [Linked Lists](https://github.com/JoanaMota/LearnCPP/wiki/Linked-List-Intro)
- [Stack](https://github.com/JoanaMota/LearnCPP/wiki/Stacks-Queues#stack---lifo-last-in-first-out-stdstack)
- [Queue](https://github.com/JoanaMota/LearnCPP/wiki/Stacks-Queues#queue---fifo-first-in-first-out-stdqueue)
- [Deque](https://github.com/JoanaMota/LearnCPP/wiki/Stacks-Queues#deque-stddeque)
- [Hash Tables](https://github.com/JoanaMota/LearnCPP/wiki/Hash-Tables)

### Non-Linear

- [Trees](https://github.com/JoanaMota/LearnCPP/wiki/Trees)
  - [Heaps](https://github.com/JoanaMota/LearnCPP/wiki/Heaps)
- Graphs
- Tries

---

| Data Structure |                      STL                       |                   Memory                   |             Accessing             |                                        Insertion/Deletion                                         |                                                                                  Search                                                                                   |
| :------------: | :--------------------------------------------: | :----------------------------------------: | :-------------------------------: | :-----------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|     Arrays     |                  `std::aray`                   |         Static and contiguous O(n)         |               O(1)                |                                               O(n)                                                | - O(1) if you know the index <br /> - O(log(n)) if you don't know the index and it's sorted (binary search) <br /> - O(n) if you don't know the index and it's not sorted |
|  Linked Lists  | DLL `std::list` <br /> SLL `std::forward_list` |         Dynamic and not contiguous         |               O(n)                |        - Beginning: O(1) <br /> - Middle: O(n) <br /> - End: O(1), if tail node is stored         |                                                                                   O(n)                                                                                    |
|     Stacks     |                  `std::stack`                  |           Dynamic and contiguous           |           `top()` O(1)            |                                       `push()` `pop()` O(1)                                       |                                                                                     -                                                                                     |
|     Queues     |                  `std::queue`                  |           Dynamic and contiguous           |      `front()` `back()` O(1)      |                                       `push()` `pop()` O(1)                                       |                                                                                     -                                                                                     |
|     Deque      |                  `std::deque`                  |         Dynamic and not contiguous         |      `front()` `back()` O(1)      | `push_front()` `pop_front()` `push_back()` `pop_back()` -> O(1) <br /> `insert(itr, val)` -> O(n) |                                                                                   O(n)                                                                                    |
|  Hash Tables   |              `std::unordered_map`              | Dynamic and does not need to be contiguous | O(1) <br /> average and amortized |                                 O(1) <br />average and amortized                                  |                                                                     O(1) <br />average and amortized                                                                      |
|     Heaps      |                `std::make_heap`                |                                            |         top element O(1)          |                       O(log n) <br /> Deletion is only of the root element                        |                                                                                   O(n)                                                                                    |

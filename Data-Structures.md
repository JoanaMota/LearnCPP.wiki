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
  - [Binary Tree](https://github.com/JoanaMota/LearnCPP/wiki/Trees#binary-tree)
  - [Binary Search Tree (BST)](https://github.com/JoanaMota/LearnCPP/wiki/Trees#binary-search-tree-bst)
  - [Heaps](https://github.com/JoanaMota/LearnCPP/wiki/Heaps)
  - Tries
- [Graphs](https://github.com/JoanaMota/LearnCPP/wiki/Graphs)

---

[![](images/data_structures.png)](https://www.bigocheatsheet.com/)

| Data Structure |                      STL                       |                                                Memory                                                 |                                       Accessing                                        |                                        Insertion/Deletion                                         |                                                                                  Search                                                                                   |
| :------------: | :--------------------------------------------: | :---------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|     Arrays     |                  `std::aray`                   |                                      Static and contiguous O(n)                                       |                                          O(1)                                          |                                               O(n)                                                | - O(1) if you know the index <br /> - O(log(n)) if you don't know the index and it's sorted (binary search) <br /> - O(n) if you don't know the index and it's not sorted |
|  Linked Lists  | DLL `std::list` <br /> SLL `std::forward_list` |                                      Dynamic and not contiguous                                       |                                          O(n)                                          |        - Beginning: O(1) <br /> - Middle: O(n) <br /> - End: O(1), if tail node is stored         |                                                                                   O(n)                                                                                    |
|     Stacks     |                  `std::stack`                  |                                        Dynamic and contiguous                                         |                                      `top()` O(1)                                      |                                       `push()` `pop()` O(1)                                       |                                                                                     -                                                                                     |
|     Queues     |                  `std::queue`                  |                                        Dynamic and contiguous                                         |                                `front()` `back()` O(1)                                 |                                       `push()` `pop()` O(1)                                       |                                                                                     -                                                                                     |
|     Deque      |                  `std::deque`                  |                                      Dynamic and not contiguous                                       |                                `front()` `back()` O(1)                                 | `push_front()` `pop_front()` `push_back()` `pop_back()` -> O(1) <br /> `insert(itr, val)` -> O(n) |                                                                                   O(n)                                                                                    |
|  Hash Tables   |              `std::unordered_map`              |                              Dynamic and does not need to be contiguous                               |                           O(1) <br /> average and amortized                            |                                 O(1) <br />average and amortized                                  |                                                                     O(1) <br />average and amortized                                                                      |
|  Binary Tree   |                                                |                                        Non-linear hierarchical                                        |                                                                                        |                                               O(n)                                                |                                                                                   O(n)                                                                                    |
|      BST       |                   `std::set`                   |                                        Non-linear hierarchical                                        |                                                                                        |                             Average: O(log n) <br /> Worst Case: O(n)                             |                                                                 Average: O(log n) <br /> Worst Case: O(n)                                                                 |
|     Heaps      |                `std::make_heap`                |          Non-linear hierarchical(tree) <br /> Dynamic not contiguous(vector or linked list)           |                                    top element O(1)                                    |                       O(log n) <br /> Deletion is only of the root element                        |                                                                                   O(n)                                                                                    |
|     Graphs     |                                                | Adjacency Matrix: Time build O(V^2) Space O(V^2)<br /> Adjacency List: Time build O(E) Space O(V + E) | Detect if 2 nodes have an edge <br />Adjacency Matrix: O(1) <br />Adjacency List: O(n) |                                                                                                   |                                                                  BFS and DFS: Time: O(V + E) Space: O(V)                                                                  |

[More information on Data Structures Time and Space Complexity here](https://bigocheatsheet.io/?dark-mode=true)

# [Sorting and Searching Algorithms](https://www.programiz.com/dsa/bubble-sort)

[![](images/search_sort.png)](https://www.bigocheatsheet.com/)

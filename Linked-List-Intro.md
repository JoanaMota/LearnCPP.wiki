# Linked List Intro

![](images/linkedlist.png)

# Arrays VS Linked Lists

**Array** is a consistent set of a fixed number of data items. 
**Linked list** is an ordered set comprising of variable number of data items.

|                                    | Array                                          | Linked List                                         |
|------------------------------------|------------------------------------------------|-----------------------------------------------------|
| Size                               | Specified in declaration                       | Not Specified. Can grow and shrink during execution |
| Storage Allocation                 | During Compile time                            | During Runtime                                      |
| Order of Elements                  | Elements are stores consecutively on the Stack | Elements are stored randomly in the Heap            |
| Assessing the Elements             | Direct or random access                        | Sequential access method                            |
| Insertion and Deletion of Elements | Relatively slow since shifting is required     | Easier, faster and more efficient                   |
| Searching                          | Binary search and linear search                | Linear search                                       |
| Memory Required                    | Less memory                                    | More memory                                         |
| Memory Utilization                 | Ineffective                                    | Very efficient                                      |

In **sequential access method** you traverse between nodes of the list with a pointer to the next node

# Types of Linked Lists

## Singly Linked List
[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/5_structure_singly_linked_list.cpp)
```cpp
struct Node
{
    int data;
    Node * next;
};
```
![](images/singlyLinkedList.png)

## Doubly Linked List
[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/11_structure_doubly_linked_list.cpp)

```cpp
struct Node
{
    Node * previous;
    int data;
    Node * next;
};
```
![](images/doublyLinkedList.png)

**Advantages over SLL:**
- We can move in the 2 directions.
- The deletion operation is more efficient if given a pointer to the node to be deleted.
- Easier to insert a node.
**Disadvantages over SLL:**
- Every node requires a more space for the previous pointer.
- All operations require extra effort because we need to also maintain the previous pointer. We will need always to keep correct connections in both ends of the node.

## Circular Linked List
Can be also Singly or Circular.
```cpp
struct Node
{
    int data;
    Node * next;
};
// OR
struct Node
{
    Node * previous;
    int data;
    Node * next;
};
```
![](images/circularLinkedList.png)


Only one pointer is required.

### Applications:
- processes on a computer
- multiplayer games in which all players are kept in a CLL and the pointer keeps moving forward as a player changes ( I did not understand this example but ok :confused:)


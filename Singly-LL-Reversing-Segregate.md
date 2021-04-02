# Reversing a Singly Linked List

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/10_reversing_and_segregate_SLL.cpp)

```cpp
Node *current = m_head;
Node *before = NULL;
Node *after = NULL;

while (current != NULL)
{
    after = current->next;
    current->next = before;

    before = current;
    current = after;
}
m_head = before;
```

![](images/singlyLinkedList_revert.png)


# Segregate Even and Odd Nodes in Singly Linked List

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/10_reversing_and_segregate_SLL.cpp)


Modify the linked list such that all even number appear before all the odd ones.
```
Input: 17->15->8->12->10->5->4->1->7->6->NULL
Output: 8->12->10->4->6->17->15->5->1->7->NULL

Input: 8->12->10->5->4->1->6->NULL
Output: 8->12->10->4->6->5->1->NULL
```

If all numbers are even then do not change the list
```
Input: 8->12->10->NULL
Output: 8->12->10->NULL
```

If all numbers are odd then do not change the list
```
Input: 1->3->5->7->NULL
Output: 1->3->5->7->NULL
```

To do this every odd number found will be moved to the end of the list.

Segregate the odd nodes before reaching the first even node:
```cpp
while (current->data % 2 != 0 && current != NULL)
{
    new_end->next = current;
    current = current->next;
    new_end->next->next = NULL;
    new_end = new_end->next;
}
```

![](images/SLL_segregation_odd.png)

Now when pointing to the first even node we just iterate if even ant move to the end if odd.
``` cpp
if ((current->data) % 2 == 0)
{
    previous = current;
    current = current->next;
}
else
{
    previous->next = current->next;
    current->next = NULL;
    new_end->next = current;
    new_end = current;
    current = previous->next;
}
``` 

![](images/SLL_segregation_even_odd.png)

## Exercise Expected Output:
```
LL1 After Create:
2
3
4
5
LL1 After Reverse:
5
4
3
2
LL2 After Create:
20
3
41
6
12
9
15
14
10
LL2 After Segregating Even and Odd numbers:
20
6
12
14
10
3
41
9
15
```

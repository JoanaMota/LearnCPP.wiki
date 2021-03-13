# Singly Linked List
```cpp
struct Node
{
    int data;
    Node * next;
};
```
## Insertion
[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/6_insertion_singly_linked_list.cpp)
### Insert at the end:
``` cpp
tail->next = temp;
tail = temp;
``` 
<img src="images/singlyLinkedList_insertion_end.png" width="40%">

### Insert at the start:
``` cpp
temp->data = value;
temp->next = head;
head = temp;
``` 
### Insert in the middle:
1. Iterate through list until the correct position
``` cpp
current = head;
for (int i = 0; i < position; i++)
{
    previous = current;
    current = current->next;
}
``` 
<img src="images/singlyLinkedList_insertion_iterate.png" width="60%">

2. Then add the new node at that position
``` cpp
temp->data = value;
previous->next = temp;
temp->next = current;
``` 
<img src="images/singlyLinkedList_insertion_midle.png" width="60%">

## Deletion
[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/7_deletion_singly_linked_list.cpp)
### Iterative Method
When deleting a member of a singly linked list:
1. find the previous node of the one you want to delete;
2. change the next pointer of the previous node;
3. free the memory of the node you want to delete so no garbage is generated.

![](images/SinglyLinkedlist_deletion.png)

```cpp
Node *temp = *head_ref;
Node *prev = NULL;
if (temp != NULL && temp->data == key) 
{
    *head_ref = temp->next; 
    delete temp;            
    return;
}
while (temp != NULL && temp->data != key)
{
    prev = temp;
    temp = temp->next;
}
if (temp == NULL) return;
prev->next = temp->next;
delete temp;
```

### Recursive Method
[Checkout explanation and example here](https://www.geeksforgeeks.org/linked-list-set-3-deleting-node/)

### Delete Complete List
```cpp
Node *current = *head_ref;
Node *next = NULL;
while (current != NULL)
{
    next = current->next;
    free(current);
    current = next;
}
*head_ref = NULL;
```

# Exercise Expected Output:
```
After Create:
2
3
4
After Delete by key 4:
2
3
After Delete Entire List:
```
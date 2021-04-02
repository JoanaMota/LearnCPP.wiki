# Doubly Linked List

```cpp
struct Node
{
    Node * previous;
    int data;
    Node * next;
};
```

## Insertion:

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/12_insertion_dll.cpp)

### At the front
```cpp
Node* prevHead = m_head;
Node* newNode = new Node;
newNode->data = f_data;
newNode->previous = NULL;
m_head = newNode;
m_head->next = prevHead;
prevHead->previous = m_head; 
```
![](images/DLL_add_front1.png)
### At the end
```cpp
Node* endNode = m_head;
while (endNode->next != NULL)
{
    endNode = endNode->next;
}
Node* newNode = new Node;
newNode->data = f_data;
endNode->next = newNode;
newNode->previous = endNode;
newNode->next = NULL;
```
![](images/DLL_add_end1.png)
### After a given node
```cpp
Node* prevNode = m_head;
Node* nextNode;
while (prevNode->data != f_key)
{
    prevNode = prevNode->next;
}
nextNode = prevNode->next;
Node* newNode = new Node;
newNode->data = f_data;
prevNode->next = newNode;
newNode->previous = prevNode;
newNode->next = nextNode;
nextNode->previous = newNode;
```
![](images/DLL_add_middle1.png)
### Before a given node
```cpp
Node* nextNode = m_head;
Node* prevNode;
while (nextNode->data != f_key)
{
    nextNode = nextNode->next;
}
prevNode = nextNode->previous;
Node* newNode = new Node;
newNode->data = f_data;
nextNode->previous = newNode;
newNode->previous = prevNode;
newNode->next = nextNode;
prevNode->next = newNode;
```
### Exercise Expected Output
```
0
1
2
3
4
6
8
9
```

## Deletion

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/13_deletion_dll.cpp)

```cpp
if (m_head == NULL || delNode == NULL)
    return;
// If we want to delete the head node
if (m_head == delNode)
    m_head = delNode->next;
if (delNode->next != NULL)
    delNode->next->previous = delNode->previous;
if (delNode->previous !=NULL)
    delNode->previous->next = delNode->next;
free(delNode);
```
### Exercise Expected Output
```
After Creation
1
2
4
8
After Deletion
2
4
```


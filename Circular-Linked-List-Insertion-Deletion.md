# Circular Linked List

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

## Insertion:

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/16_insertion_deletion_cll.cpp)

### At the start
```cpp
Node* newNode = new Node;
newNode->data = f_data;
newNode->next = m_head;
m_head = newNode;
m_tail->next = m_head;
```
![](images/CLL_insert.png)
### At the end
```cpp
Node *newNode = new Node;
Node *temp;
newNode->data = f_data;
// First Node
if (m_head == NULL)
{
    m_head = newNode;
    newNode->next = NULL;
    temp = newNode;
    m_tail = newNode;
}
else
{
    newNode->next = m_head;
    temp->next = newNode;
    temp = newNode;
    m_tail = newNode;
}
```
## Search element
```cpp
Node* search = m_head;
do
{
    if (search->data == key)
    {
        std::cout << "Element Exists" << std::endl;
    }
    search = search->next;
} while (search != m_head);
```

## Deletion

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/16_insertion_deletion_cll.cpp)

### Delete element from the start
```cpp
m_head=m_head->next;
m_tail->next=m_head;
```
### Delete element from the end
```cpp
Node* temp1, *temp2;
temp1 = m_head;
do
{
    if (temp1->data == key)
    {
        if(temp1 == m_tail)
        {
            m_tail = temp2; 
            m_tail->next = m_head;
            free(temp1);
            return;
        }
    }
    temp2 = temp1;
    temp1 = temp1->next;
} while (temp1 != m_head);
```
### Delete element middle
```cpp
Node* temp1, *temp2;
temp1 = m_head;
do
{
    if (temp1->data == key)
    {
        std::cout << "Element " << key << " Exists" << std::endl;
        temp2->next = temp1->next;
        free(temp1);
        return;
    }
    temp2 = temp1;
    temp1 = temp1->next;
} while (temp1 != m_head);
```
### Exercise Expected Output
```
Creation
1
2
4
5
7
8
Element 5 Exists
Adding to Start
0
1
2
4
5
7
8
Deleting 4
Element 4 Exists
0
1
2
5
7
8
Deleting Head
1
2
5
7
8
Deleting Tail
1
2
5
```


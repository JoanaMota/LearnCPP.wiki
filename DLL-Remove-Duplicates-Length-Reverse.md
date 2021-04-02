# Remove Duplicates from DLL
[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/14_remove_duplicates_dll.cpp)

Using delete node function from [here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/13_deletion_dll.cpp)

## Sorted DLL
```cpp
if (m_head == NULL)
    return;
Node* current = m_head;
while (current->next != NULL)
{
    if (current->data == current->next->data)
        deleteNode(current->next);
    else
        current = current->next;
}
```
## Unsorted DLL
```cpp
if (m_head == NULL)
    return;
Node* current = m_head;
while (current->next != NULL)
{
    if (current->data == current->next->data)
        deleteNode(current->next);
    else
        current = current->next;
}
```

# Length
[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/15_length_and_reverse_dll.cpp)

```cpp
int counter{0};
Node* temp = m_head;
while (temp !=  NULL)
{
    counter++;
    temp = temp->next;
}
```
# Reverse
[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/15_length_and_reverse_dll.cpp)

```cpp
Node* temp = NULL;
Node* current = m_head;
while (current != NULL)
{
    temp = current->previous;
    current->previous = current->next;
    current->next = temp;
    current = current->previous;
}
if (temp != NULL)
{
    m_head = temp->previous;
}
```

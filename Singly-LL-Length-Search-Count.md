# Finding Length of SLL, Searching Element in a SLL and Counting occurrences of Element in SLL

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/8_find_singly_linked_list.cpp)

## Exercise Expected Output:
```
After Create:
2
3
3
4
4
4
Length of Linked List: 6
Find key 3: true
Find key 5: false
How many keys 2: 1
How many keys 3: 2
How many keys 4: 3
How many keys 5: 0
```

# Remove Duplicate from SLL

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/LinkedList/9_duplicate_singly_linked_list.cpp)

## Sorted SLL
```cpp
while (current->next !=NULL)
{
    if (current->data == current->next->data)
    {
        nextOfNext = current->next->next;
        free(current->next);
        current->next = nextOfNext;
    }
    else
    {
        current = current->next; // Iterate normally
    }
}
```

![](images/removeDuplicates.png)

## Unsorted SLL
Similar process but now we need 2 loops, to compare each element with the rest of the List.

```cpp
while (ptr1 != NULL && ptr1->next != NULL)
{
    ptr2 = ptr1;
    while (ptr2->next != NULL)
    {
        if (ptr1->data == ptr2->next->data)
        {
            duplicate = ptr2->next;
            ptr2->next = ptr2->next->next;
            delete duplicate;
        }
        else
        {
            ptr2 = ptr2->next;
        }
    }
    ptr1 = ptr1->next;
}
```

## Exercise Expected Output:
```
After Create:
4
4
4
3
3
2
After Remove Duplicates on Sorted List:
4
3
2
After Adding more elements:
2
4
5
5
5
4
3
2
After Remove Duplicates on Unsorted List:
2
4
5
3
```

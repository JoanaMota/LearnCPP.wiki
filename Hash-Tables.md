# Hash Tables

A **Hash Table** is a data structure that maps keys to values.

The whole benefit of using a Hash Table is due to it’s very fast access time. While there can be a collision, if we choose a very good hash function, this chance is almost zero.

![](images/hash_table.png)

- **Hash function**: is used to compute an index into an array of buckets or slots, from which the desired value can be found.

- **Hash value**: The value you will get if you apply the hash function onto the key.

- **Collision**: If different keys are mapped to the same hash value, we will have a collision. The unordered associative containers have to deal with this situation.

Ways to handle collisions:

- **Chaining:** The idea is to make each cell of hash table point to a linked list of records that have same hash function value. Chaining is simple, but requires additional memory outside the table.
- **Open Addressing:** In open addressing, all elements are stored in the hash table itself. Each table entry contains either a record or NIL. When searching for an element, we examine the table slots one by one until the desired element is found or it is clear that the element is not in the table.

## Memory

O(n)
Dynamic

## Search, Insertion and Deletion

**Time Complexity:** Constant O(1) average and amortized. Worst case is O(n)

## Hash Tables in C++

In C++ **Hash Tables** area also called an **Associative Arrays** or **Unordered Associative Containers**.
**Associative Containers** are [Sets, Maps, Multisets and Multimaps](https://github.com/JoanaMota/LearnCPP/wiki/Sets-Maps). Therefore to use an Hash Table in C++ you have the following containers provided by STL (Standard Template Library) :

- `std::unordered_set`
- `std::unordered_multiset`
- `std::unordered_map`
- `std::unordered_multimap`

which they implement all the necessary hash table functions.

## Implement Hash Table

To construct an Hash Table from scratch the following 3 components are needed:

- A good **Hash function** to map keys to values
- A **Hash Table Data Structure** that supports insert, search and delete operations.
- A Data Structure to account for **collision** of keys

[Checkout here more information on how to implement a Hash table from scratch.](https://www.journaldev.com/35238/hash-table-in-c-plus-plus)

### Differences between hash table (`std::unordered_map`) and `std::map`

- **Null Keys** : STL Map allows one null key and multiple null values whereas hash table doesn’t allow any null key or value.
- **Thread synchronization** : Map is generally preferred over hash table if thread synchronization is not needed. Hash table is synchronized.
- **Thread safe** : STL Maps are not thread safe whereas Hashmaps are thread safe and can be shared with many threads.
- **Value Order** : In `std::map`, values are stored in sorted order whereas in hash table values are not stored in sorted order
- **Searching Time** : You can use STL Map or binary tree for smaller data( Although it takes O(log n) time, the number of inputs may be small enough to make this time negligible) and for large amount of data, hash table is preferred.

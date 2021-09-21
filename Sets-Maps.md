# Sets, Maps, Multisets and Multimaps

Sets, Maps, Multisets and Multimaps are **Associative containers**. Associative containers associate a key with a value. Therefore, you can get the value by using the key.

![](images/set_map_multimap.png)

The difference between Sets and Maps is that sets are used to store only keys while map is used to store key value pairs.

# Sets `std::set`

In Sets which each element has to be **unique**, because the value of the element identifies it. The value of the element cannot be modified once it is added to the set, though it is possible to remove and add the modified value of that element. Are implemented as **Binary Search Trees**.

## Insertion and Deletion

**Time Complexity:** O(log n)

```cpp
std::set<int> numbers;
numbers.insert(50);
numbers.insert(10);
numbers.insert(10); // only stores a unique set ov values so this is not added
numbers.erase(50);

for (std::set<int>::iterator it = numbers.begin(); it != numbers.end(); it++)
    std::cout << *it << std::endl;
```

## Searching

**Time Complexity:** O(log n)

```cpp
std::set<int>::iterator indexFind = numbers.find(100);
if (indexFind != numbers.end())
    std::cout << "Found: " << *indexFind << std::endl;

if (numbers.count(40))
    std::cout << "Number Found" << std::endl;
```

`lower_bound(const g)` - Returns an iterator to the first element that is equivalent to ‘g’ or definitely will not go before the element ‘g’ in the set.

`upper_bound(const g)` - Returns an iterator to the first element that will go after the element ‘g’ in the set.

> An operator overload for `<` (`operator<`) is needed when using a loop if the `set` type is not a primitive data structure, this because the iterator is compared using the < sign but it does not know what to do.

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/9_sets.cpp)

[Set in C++ Standard Template Library (STL)](https://www.geeksforgeeks.org/set-in-cpp-stl/)

# Maps `std::map`

Maps stores the values in the pattern of key-value pair and are implemented as a **self-balancing red-black tree**.
:warning: You can override the value but not the existing key.

## Insertion

**Time Complexity:** O(log n)

```cpp
std::map<std::string, int> ages;

ages["Mike"] = 40; // add new element
ages["Raj"] = 20;
ages["Vicky"] = 30;

ages["Mike"] = 70; // update existent

for (std::map<std::string, int>::iterator it = ages.begin(); it != ages.end(); it++)
{
    std::pair<std::string, int> age = *it;
    std::cout << age.first << ": " << age.second << std::endl;
}
```

> Use `std::pair` and `std::make_pair` to `insert()` elements.

```cpp
ages.insert(std::pair<std::string, int>("Peter", 100));
ages.insert(std::make_pair("Elen", 100));
```

## Deletion

**Time Complexity:** O(log n)

```cpp
ages.erase("Sue"); // erase by key

auto it = ages.find("Peter");
ages.erase(it); // erase by iterator

auto it1 = ages.find("Mike");
auto it2 = ages.find("Vicky");
ages.erase(it1, it2); // erase from it1 to it2 not including it2
```

## Searching

**Time Complexity:** O(log n)

`find()`, `count()`, `lower_bound(const g)` and `upper_bound(const g)`.

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/5_maps.cpp)

[Map in C++ Standard Template Library (STL)](https://www.geeksforgeeks.org/map-associative-containers-the-c-standard-template-library-stl/)

## Custom Objects as map values `std::map<int,CObject>`

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/6_custom_objects_as_map_values.cpp)

> Don't forget the Default Constructor, the Copy Constructor and the desired Constructor with input parameters

## Custom Objects as map keys `std::map<CObject,int>`

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/7_custom_objects_as_map_keys.cpp)

> The same as above but now we need also an operator overload for `<` (`operator<`) because the map orders the elements by keys so we need to define how the map should order by the Object key.

# Multimap and Multiset

`std::multimap` `std::multiset`

Multimap is similar to map with an addition that multiple elements can have same keys, same goes for set.

| Map  | Multimap | Set | Multiset |
| :--: | :------: | :-: | :------: |
| 1 10 |   1 10   | 10  |    10    |
| 2 20 |   2 20   | 20  |    10    |
| 3 20 |   2 10   | 30  |    20    |

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/8_multimap.cpp)

[Multimap in C++ Standard Template Library (STL)](https://www.geeksforgeeks.org/multimap-associative-containers-the-c-standard-template-library-stl/)

[Map vs Multimap in C++ STL](https://iq.opengenus.org/map-vs-multimap-cpp-stl/)

# Unordered Maps and Multimaps and Unordered Sets nad Multisets

`std::unordered_map` `std::unordered_multimaps` `std::unordered_set` `std::unordered_multiset`

For all this containers the elements are not sorted when inserted. [Hash table](https://github.com/JoanaMota/LearnCPP/wiki/Hash-Tables) used to store elements.

The interface of `std::map` is a subset of the interface of `std::unordered_map`, same goes for sets.

[Differences between hash table (`std::unordered_map`) and `std::map`](https://github.com/JoanaMota/LearnCPP/wiki/Hash-Tables#differences-between-hash-table-stdunordered_map-and-stdmap)

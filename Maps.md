# Maps `std::map`

> Search mapped values through a key

```cpp
std::map<std::string, int> ages;

ages["Mike"] = 40; // add new element
ages["Raj"] = 20;
ages["Vicky"] = 30;

ages["Mike"] = 70; // update existent
```

**Insertion**

> Use `std::pair` and `std::make_pair` to `insert()` elements.

```cpp
ages.insert(std::pair<std::string, int>("Peter", 100));
ages.insert(std::make_pair("Elen", 100));
```

**Deletion**

```cpp
ages.erase("Sue"); // erase by key

auto it = ages.find("Peter");
ages.erase(it); // erase by iterator

auto it1 = ages.find("Mike");
auto it2 = ages.find("Vicky");
ages.erase(it1, it2); // erase from it1 to it2 not including it2
```

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/5_maps.cpp)

[Map in C++ Standard Template Library (STL)](https://www.geeksforgeeks.org/map-associative-containers-the-c-standard-template-library-stl/)

## Custom Objects as map values `std::map<int,CObject>`

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/6_custom_objects_as_map_values.cpp)

> Don't forget the Default Constructor, the Copy Constructor and the desired Constructor with input parameters

## Custom Objects as map keys `std::map<CObject,int>`

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/7_custom_objects_as_map_keys.cpp)

> The same as above but now we need also an operator overload for `<` (`operator<`) because the map orders the elements by keys so we need to define how the map should order by the Object key.

> You can override the value but not the existing key.

## Multimap

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/8_multimap.cpp)

[Multimap in C++ Standard Template Library (STL)](https://www.geeksforgeeks.org/multimap-associative-containers-the-c-standard-template-library-stl/)

[Map vs Multimap in C++ STL](https://iq.opengenus.org/map-vs-multimap-cpp-stl/)

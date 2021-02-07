# Maps `std::map`

[Checkout the code](https://github.com/JoanaMota/LearnCPP/blob/main/TheStandardTemplateLibrarySTL/5_maps.cpp)

[Map in C++ Standard Template Library (STL)](https://www.geeksforgeeks.org/map-associative-containers-the-c-standard-template-library-stl/)
> Search mapped values through a key
> Use `std::pair` and `std::make_pair` to `insert()` elements.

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

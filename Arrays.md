# Arrays

An array is a collection of elements of the same type placed in contiguous memory locations that can be individually referenced by using an index to a unique identifier.

## Memory

Static contiguous memory (O(n)) allocated at compile time on the stack:

```cpp
myarray stackArray[100]; // 100 objects
```

or on the heap:

```cpp
myarray* heapArray = new myarray[100];
delete [] heapArray; // when you're done
```

## Writing to and Accessing

**Time Complexity:** Constant O(1)

## Search

**Time Complexity:**

- Constant O(1) if you know the index
- Logarithmic O(log(n)) if you don't know the index and it's sorted (binary search)
- Linear O(n) if you don't know the index and it's not sorted

## Insertion and Deletion

**Time Complexity:** Linear O(n)

## Initialization

```cpp
int baz [5] = { };
int foo [5] = { 16, 2, 77, 40, 12071 };
int bar [5] = { 10, 20, 30 };
int foo [] = { 16, 2, 77, 40, 12071 };
int foo[] { 10, 20, 30 };
```

Multidimensional Array:
```cpp
int test[2][3] = { {2, 4, 5}, {9, 0, 19}};
int test[2][3] = {2, 4, 5, 9, 0, 19};
```

### Passing array to a function

```cpp
void myFunction(int *param) {};
void myFunction(int param[10]) {};
void myFunction(int param[]) {};
```

Multidimensional Array:
```cpp
void myFunction(int param[][2]) {};
```

## [`std::array`](https://www.modernescpp.com/index.php/std-array-dynamic-memory-no-thanks)

It has the size and efficiency of a C array, on the other hand, `std::array` has the interface of a `std::vector`.
`std::array` is stored on the stack.

```cpp
std::array <int,8> array1{1,2,3,4,5,6,7,8};
std::for_each( array1.begin(),array1.end(),[](int v){std::cout << v << " ";});
```

### Index Access:

`arr[n-1]`: Access to the nth element **without a check** of the array boundaries.

`arr.at(n-1)`: Access to the nth element **with a check** of the array boundaries. Eventually, a std::range_error exception is thrown.

`std::get<n-1>(arr)`: Access to the nth element **with a check** of the array boundaries at **compile time** . The syntax is according to std::tuple.

> This is so great :open_mouth:

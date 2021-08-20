# Reverse `vector`

**Time complexity:** O(n)

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Algorithms/Arrays_Vectors/reverse_vector.cpp)

## Using `std::reverse`

This function internally uses `std::iter_swap` for swapping the elements from both ends of the given range.

```cpp
#include <algorithm>
std::reverse(v.begin(), v.end());
```

```cpp
// Definition of std::reverse()
template void reverse(BidirectionalIterator first,
                        BidirectionalIterator last)
{
    while ((first != last) && (first != --last))
    {
        std::iter_swap(first, last);
        ++first;
    }
}
```

## Using reverse iterator and `std::swap`

```cpp
std::vector<int> r(v.rbegin(), v.rend());
v.swap(r); // or, call `v = r`
```

### std::iter_swap vs std::swap

They are basically the same. However, some of the reasons in support of iter_swap are:

- **Optimization for node-based sequences:** Most STL algorithms operate on iterator ranges. It therefore makes sense to use iter_swap when swapping elements within those ranges, swapping the elements pointed to by two iterators. This allows optimization for node-based sequences such as std::list, whereby the nodes are just relinked, rather than the data actually being swapped.

- **Use in STL definition:** Some STL algorithm like std::reverse involve the use of std::iter_swap in its definition. Therefore, one should have knowledge about this in order to understand these definition.

- **Providing abstraction:** iter_swap usefully encapsulates the part of the swappable interface which you would otherwise implement every time.

## Using only `std::swap`

```cpp
for (auto start = data.begin(), end = std::prev(data.end());
        start < end;
        ++start, --end)
{
    std::swap(*start, *end);
}
```

## Using `std::transform` and `std::swap`

`std::transform` applies a function to each element of a range and can be used in two forms:

- Applies a unary operator on input to convert into output
  > transform(Iterator inputBegin, Iterator inputEnd,Iterator OutputBegin, unary_operation)
  ```cpp
   std::transform (input.begin(), input.end(), output.begin(), [](int i) { return ++i; }
  ```
- Applies a binary operator on input to convert into output
  > transform(Iterator inputBegin1, Iterator inputEnd1, Iterator inputBegin2, Iterator OutputBegin, binary_operation)
  ```cpp
   std::transform (input1.begin(), input1.end(), input2.begin(), output.begin(), std::plus<int>());
  ```

So to revert a vector with transform you need to apply a binary operation in which:

- input1 -> the first half of the vector

- input2 -> the second half of the vector

- output iterator -> points to begin of the input vector

- operation -> swaps the values of the first half with the second half

```cpp
auto mid = data.begin() + data.size() / 2;
std::transform(data.begin(), mid,
                data.rbegin(), data.begin(),
                [](int &x, int &y)
                {
                    std::swap(x, y);
                    return x;
                });
```

# Contain Duplicates `vector`

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Algorithms/Arrays_Vectors/contains_duplicates_vector.cpp)

```cpp
bool containsDuplicates(std::vector<int> &nums)
{
    std::unordered_map<int, int> equals;
    for (int i = 0; i < nums.size(); ++i)
    {
        if (equals[nums[i]] != 0)
            return true;

        equals[nums[i]] = 1;
    }
    return false;
}
```

**Time complexity:** O(2n)

**Space complexity:** O(n)

# Remove Duplicates `vector`

## Sorted:

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Algorithms/Arrays_Vectors/remove_duplicates_sorted_vector.cpp)

```cpp
int removeDuplicates(std::vector<int> &nums)
{
    int back = 0;
    for (int front = 1; front < nums.size(); front++)
    {
        if (nums[front] != nums[back])
        {
            back++;
            nums[back] = nums[front];
        }
    }
    return back + 1;
}
```

**Time complexity:** O(n) Assume that n is the length of array. Each of i and j traverses at most n steps.

**Space complexity:** O(1)

### STD Algorithms

```cpp
int removeDuplicatesSTL(std::vector<int> &nums)
{
  nums.erase(std::unique(nums.begin(), nums.end()), nums.end());
  return nums.size();
}
```

**Time complexity:** O(n^2)

**Space complexity:** O(1)

# Only Single Number `vector`

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Algorithms/Arrays_Vectors/single_number.cpp)

```cpp
int singleNumber(std::vector<int> &nums)
{
    int result = nums[0];
    for (int i = 1; i < nums.size(); i++)
    {
        result = result ^ nums[i];
    }
    return result;
}
```

**Time complexity:** O(n)

**Space complexity:** O(1)

The `^` (bitwise `XOR`) takes two numbers as operands and does `XOR` on every bit of two numbers. The result of `XOR` is 1 if the two bits are different.

Since there is only one single number if we apply `XOR` element by element the duplicates will cancel each other out.

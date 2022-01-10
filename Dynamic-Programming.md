# Dynamic Programming
Dynamic programming amounts to **breaking down an optimization problem into simpler sub-problems**, and **storing the solution to each sub-problem** so that each sub-problem is only solved once.

### Fibonacci Sequence:
First lets create a naive **Recursive** solution for comparison:

```cpp
int fibRecursion(int n)
{
    if (n == 0 || n == 1)
        return n;
    else
        return fibRecursion(n - 1) + fibRecursion(n - 2);
}
```

**Memoization**

```cpp
int fibMemo(int n, std::vector<int> &memo)
{
    if (memo[n] != -1)
    {
        return memo[n];
    }
    if (n == 0 || n == 1)
    {
        memo[n] = n;
    }
    else
    {
        memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
    }
    return memo[n];
}

int fibMemoized(int n)
{
    std::vector<int> memo(n + 1);
    int result = fibMemo(n, memo);
    return result;
}
```

**Bottom Up with Memoization No Resize on `vector`**

```cpp
int fibBottomUpMemoizedNoResize(int n)
{
    std::vector<int> memo;
    memo.push_back(0);
    memo.push_back(1);
    for (int i = 2; i < n + 1; i++)
    {
        memo.push_back(memo[i - 1] + memo[i - 2]);
    }
    return memo[n];
}
```

**Bottom Up with Memoization**

```cpp
int fibBottomUpMemoized(int n)
{
    std::vector<int> memo(n + 1);
    memo[0] = 0;
    memo[1] = 1;
    for (int i = 2; i < memo.size(); i++)
    {
        memo[i] = memo[i - 1] + memo[i - 2];
    }
    return memo[n];
}
```

**Bottom Up Space Optimization**

```cpp
int fibBottomUp(int n)
{
    int t1 = 0, t2 = 1, nextTerm = 0;
    for (int i = 0; i < n; i++)
    {
        nextTerm = t1 + t2;
        t1 = t2;
        t2 = nextTerm;
    }
    return t1;
}
```

**Time Comparison:**
```
Fibonacci Recursion:                    102334155 Time: 966908075 nanoseconds
Fibonacci Recursion Memoized:           102334155 Time: 3214 nanoseconds
Fibonacci Bottom Up Memoized No Resize: 102334155 Time: 4589 nanoseconds
Fibonacci Bottom Up Memoized:           102334155 Time: 893 nanoseconds
Fibonacci Bottom Up:                    102334155 Time: 183 nanoseconds
```

## Steps:
1. Identify the sub-problem in words
2. Write out the sub-problem as a recurring mathematical decision
1. Determine the dimensions of the memoization array and the direction in which it should be filled
2. Code your top-down or bottom-up dynamic programming solution.

### Time Complexity = Number of sub-problems * time per subproblem
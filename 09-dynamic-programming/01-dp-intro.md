# Dynamic programming — introduction

**DP** solves problems by combining solutions to **overlapping subproblems** with **optimal substructure**. Avoid recomputation via **memoization** (top-down) or **tabulation** (bottom-up).

## Fibonacci — memo vs tab

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n: int) -> int:
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)


def fib_tab(n: int) -> int:
    if n < 2:
        return n
    dp = [0] * (n + 1)
    dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]
```

## Steps to design

1. Define **state** (often indices or tuples of indices).
2. Write **recurrence** / transition.
3. Identify **base cases**.
4. Order computation (topological order of states) for bottom-up.
5. Optimize space if dimensions roll off (e.g., keep last two rows only).

## Classic patterns

- Counting ways
- Min/max cost
- Yes/no feasibility
- Interval DP (palindrome, matrix chain)

---
**<-** [Previous: Binary search ->](../08-sorting-searching/02-binary-search.md) | [Index](../README.md) | [Next: 1D DP ->](02-1d-dp.md)

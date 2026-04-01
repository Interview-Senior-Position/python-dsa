# Binary search

Find a target in a **sorted** array in **O(log n)** by halving the search space each step.

## Standard lower bound (first `>= target`)

```python
def lower_bound(arr: list[int], target: int) -> int:
    """Smallest index i with arr[i] >= target; len(arr) if none."""
    lo, hi = 0, len(arr)
    while lo < hi:
        mid = (lo + hi) // 2
        if arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid
    return lo
```

## Upper bound (first `> target`)

```python
def upper_bound(arr: list[int], target: int) -> int:
    lo, hi = 0, len(arr)
    while lo < hi:
        mid = (lo + hi) // 2
        if arr[mid] <= target:
            lo = mid + 1
        else:
            hi = mid
    return lo
```

## `bisect` module

```python
import bisect

arr = [1, 2, 2, 2, 3]
bisect.bisect_left(arr, 2)   # first position for 2
bisect.bisect_right(arr, 2)  # after last 2
```

## Answer binary search on monotonic predicate

```python
def min_ok(n: int, predicate) -> int:
    """Smallest x in [0, n] where predicate(x); assume False..True pattern."""
    lo, hi = 0, n
    while lo < hi:
        mid = (lo + hi) // 2
        if predicate(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
```

---
**<-** [Previous](01-sorting.md) | [Index](../README.md) | [Next: DP intro ->](../09-dynamic-programming/01-dp-intro.md)

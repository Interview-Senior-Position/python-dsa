# Prefix sums & difference arrays

## Prefix sum array

`pref[i] = sum(nums[0:i])` (half-open) so range sum is **O(1)** after **O(n)** build.

```python
def build_prefix(nums: list[int]) -> list[int]:
    pref = [0]
    s = 0
    for x in nums:
        s += x
        pref.append(s)
    return pref

def range_sum(pref: list[int], l: int, r: int) -> int:
    """Inclusive l, r on nums — pref has len n+1."""
    return pref[r + 1] - pref[l]
```

## 2D prefix sums (rectangle sum)

```python
def build_prefix_2d(grid: list[list[int]]) -> list[list[int]]:
    """grid is m x n; returns (m+1) x (n+1) with padding zeros."""
    m, n = len(grid), len(grid[0])
    p = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m):
        row = 0
        for j in range(n):
            row += grid[i][j]
            p[i + 1][j + 1] = p[i][j + 1] + row
    return p


def rect_sum(p: list[list[int]], r1: int, c1: int, r2: int, c2: int) -> int:
    """Inclusive rectangle using half-open conversion if you prefer."""
    return p[r2 + 1][c2 + 1] - p[r1][c2 + 1] - p[r2 + 1][c1] + p[r1][c1]
```

## Difference array (range add)

For many range increments on an array, use a diff array and prefix once at the end.

```python
def apply_range_adds(n: int, updates: list[tuple[int, int, int]]) -> list[int]:
    """Each update: (l, r, val) adds val to [l, r] inclusive."""
    diff = [0] * (n + 1)
    for l, r, val in updates:
        diff[l] += val
        if r + 1 < n:
            diff[r + 1] -= val
    out = []
    s = 0
    for i in range(n):
        s += diff[i]
        out.append(s)
    return out
```

---
**<-** [Previous](03-sliding-window.md) | [Index](../README.md) | [Next: String algorithms ->](05-string-algorithms.md)

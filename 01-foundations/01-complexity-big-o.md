# Big-O, time & space complexity

Asymptotic complexity describes how runtime or memory **grows** with input size \(n\), ignoring constants and lower-order terms.

## Common classes (worst-case typical)

| Class | Name | Example |
|-------|------|---------|
| \(O(1)\) | constant | Hash map lookup average |
| \(O(\log n)\) | logarithmic | Binary search |
| \(O(n)\) | linear | Single pass array |
| \(O(n \log n)\) | linearithmic | Efficient comparison sorts |
| \(O(n^2)\) | quadratic | Naive nested loops on \(n\) |
| \(O(2^n)\) | exponential | Naive subset enumeration |
| \(O(n!)\) | factorial | Naive permutations |

## Growth in Python (intuition)

```python
def example_linear(nums: list[int]) -> int:
    """O(n) time, O(1) extra space (besides input reference)."""
    return sum(nums)


def example_quadratic(nums: list[int]) -> int:
    """O(n^2) time — compare every pair."""
    count = 0
    n = len(nums)
    for i in range(n):
        for j in range(i + 1, n):
            if nums[i] > nums[j]:
                count += 1
    return count
```

## Amortized analysis

Some operations are **rarely** expensive; average cost over a sequence is low.

```python
# list.append is amortized O(1): occasional resize copies elements,
# but the work "averages out" over many appends.
xs: list[int] = []
for i in range(10**6):
    xs.append(i)
```

## Space complexity

Count **auxiliary** space (extra structures), not always the input itself.

```python
def copy_doubled(nums: list[int]) -> list[int]:
    """O(n) auxiliary space for the new list."""
    return [x * 2 for x in nums]


def sum_in_place(nums: list[int]) -> int:
    """O(1) auxiliary if you only use a few scalars."""
    total = 0
    for x in nums:
        total += x
    return total
```

## Big-O vs Big-Θ vs Big-Ω (brief)

- **Big-O**: upper bound (worst-case growth you guarantee not to exceed).
- **Big-Ω**: lower bound (best-case or minimum growth).
- **Big-Θ**: tight bound (same growth upper and lower).

Interviews usually mean **worst-case Big-O** unless stated otherwise.

---
**<-** [Index](../README.md) | [Next: Recursion ->](02-recursion.md)

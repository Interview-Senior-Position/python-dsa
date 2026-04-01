# Two pointers

Use two indices moving through an array/string to reduce brute force **\(O(n^2)\)** toward **\(O(n)\)** or **\(O(n \log n)\)** (if sort first).

## Opposite ends (sorted pair sum)

```python
def two_sum_sorted(nums: list[int], target: int) -> tuple[int, int] | None:
    """nums must be sorted."""
    lo, hi = 0, len(nums) - 1
    while lo < hi:
        s = nums[lo] + nums[hi]
        if s == target:
            return lo, hi
        if s < target:
            lo += 1
        else:
            hi -= 1
    return None
```

## Same direction (fast/slow — cycle, partition)

```python
def move_zeros(nums: list[int]) -> None:
    """Stable: push non-zeros forward."""
    write = 0
    for read in range(len(nums)):
        if nums[read] != 0:
            nums[write], nums[read] = nums[read], nums[write]
            write += 1
```

## Three pointers variants

Problems like **3Sum** fix one index, run two-pointer on the rest after sorting — **\(O(n^2)\)**.

---
**<-** [Previous](01-array-fundamentals.md) | [Index](../README.md) | [Next: Sliding window ->](03-sliding-window.md)

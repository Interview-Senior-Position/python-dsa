# Sliding window

Maintain a **window** `[left, right]` over an array/string and update aggregate **incrementally** instead of recomputing from scratch.

## Fixed-size window — max sum of k elements

```python
def max_sum_k(nums: list[int], k: int) -> int:
    if k == 0 or not nums:
        return 0
    window = sum(nums[:k])
    best = window
    for i in range(k, len(nums)):
        window += nums[i] - nums[i - k]
        best = max(best, window)
    return best
```

## Variable window — smallest subarray with sum ≥ target

```python
import math

def min_subarray_len(target: int, nums: list[int]) -> int:
    left = 0
    cur = 0
    ans = math.inf
    for right, x in enumerate(nums):
        cur += x
        while cur >= target:
            ans = min(ans, right - left + 1)
            cur -= nums[left]
            left += 1
    return 0 if ans is math.inf else ans
```

**Time:** each index enters and leaves at most once → **\(O(n)\)**.

## Window with frequency map

Use `collections.Counter` or `defaultdict(int)` when the condition depends on character counts.

---
**<-** [Previous](02-two-pointers.md) | [Index](../README.md) | [Next: Prefix sum ->](04-prefix-sum.md)

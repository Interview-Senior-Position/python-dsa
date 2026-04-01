# Hashing patterns

## Frequency map

```python
from collections import Counter

def anagram_groups(strs: list[str]) -> list[list[str]]:
    buckets: dict[tuple[int, ...], list[str]] = {}
    for w in strs:
        key = tuple(sorted(w))
        buckets.setdefault(key, []).append(w)
    return list(buckets.values())
```

(Alternative: `Counter` as key needs conversion to sorted tuple of items.)

## Complement lookup (two-sum style)

```python
def two_sum(nums: list[int], target: int) -> tuple[int, int] | None:
    seen: dict[int, int] = {}  # value -> index
    for i, x in enumerate(nums):
        need = target - x
        if need in seen:
            return seen[need], i
        seen[x] = i
    return None
```

## Sliding window + hash — longest substring without repeat

```python
def length_longest_unique(s: str) -> int:
    last: dict[str, int] = {}
    left = 0
    best = 0
    for right, ch in enumerate(s):
        if ch in last and last[ch] >= left:
            left = last[ch] + 1
        last[ch] = right
        best = max(best, right - left + 1)
    return best
```

## Prefix sum + hash map — subarray sum equals k

```python
def subarray_sum(nums: list[int], k: int) -> int:
    count = pref = 0
    seen = {0: 1}  # prefix sum -> frequency
    for x in nums:
        pref += x
        count += seen.get(pref - k, 0)
        seen[pref] = seen.get(pref, 0) + 1
    return count
```

---
**<-** [Previous](01-hash-map-set.md) | [Index](../README.md) | [Next: Binary tree basics ->](../05-trees/01-binary-tree-basics.md)

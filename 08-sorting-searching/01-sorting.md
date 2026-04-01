# Sorting algorithms

Python’s `list.sort` and `sorted()` use **Timsort** — stable, **O(n log n)** worst case, great on real-world partially ordered data.

## Built-in sort

```python
xs = [3, 1, 4, 1, 5]
ys = sorted(xs)     # new list
xs.sort()           # in-place
xs.sort(key=abs)    # custom key
xs.sort(reverse=True)
```

## Merge sort (stable divide & conquer)

```python
def merge_sort(arr: list[int]) -> list[int]:
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return merge(left, right)


def merge(a: list[int], b: list[int]) -> list[int]:
    i = j = 0
    out: list[int] = []
    while i < len(a) and j < len(b):
        if a[i] <= b[j]:
            out.append(a[i])
            i += 1
        else:
            out.append(b[j])
            j += 1
    return out + a[i:] + b[j:]
```

**Time:** **O(n log n)**, **Space:** **O(n)**.

## Quick sort (Lomuto partition sketch)

```python
def quicksort(arr: list[int]) -> list[int]:
    if len(arr) <= 1:
        return arr
    pivot = arr[len(arr) // 2]
    lo = [x for x in arr if x < pivot]
    eq = [x for x in arr if x == pivot]
    hi = [x for x in arr if x > pivot]
    return quicksort(lo) + eq + quicksort(hi)
```

(Not in-place; classic in-place QS is more code. Worst case **O(n²)** if pivot bad.)

## Counting sort (integer keys in small range)

```python
def counting_sort(nums: list[int], k: int) -> list[int]:
    """nums in [0, k-1]."""
    cnt = [0] * k
    for x in nums:
        cnt[x] += 1
    out: list[int] = []
    for v, c in enumerate(cnt):
        out.extend([v] * c)
    return out
```

**Time:** **O(n + k)**.

---
**<-** [Previous: Union-Find ->](../07-graphs/05-union-find.md) | [Index](../README.md) | [Next: Binary search ->](02-binary-search.md)

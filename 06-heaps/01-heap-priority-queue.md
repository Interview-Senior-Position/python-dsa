# Binary heap & `heapq`

Python’s `heapq` implements a **min-heap** (smallest at index 0) over a `list` **in-place**.

## Push / pop

```python
import heapq

h: list[int] = []
heapq.heappush(h, 3)
heapq.heappush(h, 1)
heapq.heappush(h, 2)
heapq.heappop(h)  # 1
```

## Heapify

```python
nums = [3, 1, 4, 1, 5]
heapq.heapify(nums)  # O(n) build min-heap
```

## Largest k elements

```python
def largest_k(nums: list[int], k: int) -> list[int]:
    return heapq.nlargest(k, nums)


def smallest_k(nums: list[int], k: int) -> list[int]:
    return heapq.nsmallest(k, nums)
```

## Max-heap trick

Store **negated** values.

```python
import heapq

h = []
heapq.heappush(h, -5)
max_val = -heapq.heappop(h)
```

## `merge` sorted iterables

```python
import heapq

for x in heapq.merge([1, 3, 5], [2, 4], [0, 6]):
    ...
    # yields sorted stream
```

## Custom priority — tuples

```python
heapq.heappush(h, (priority, tie_breaker, item))
```

If items might compare equal, add a **monotonic counter** as second field to avoid `@dataclass` comparison issues.

---
**<-** [Previous: Trie ->](../05-trees/05-trie.md) | [Index](../README.md) | [Next: Heap algorithms ->](02-heap-algorithms.md)

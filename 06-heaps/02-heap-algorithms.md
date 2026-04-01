# Heap algorithms

## kth largest (streaming)

Maintain size-**k** min-heap of the largest seen.

```python
import heapq

def kth_largest(nums: list[int], k: int) -> int:
    return heapq.nlargest(k, nums)[-1]


def kth_largest_streaming(nums: list[int], k: int) -> int:
    h = nums[:k]
    heapq.heapify(h)
    for x in nums[k:]:
        if x > h[0]:
            heapq.heapreplace(h, x)
    return h[0]
```

## Merge k sorted lists (heap of iterators)

Concept: push `(head_value, list_id)` for each list; pop min, push next from same list.

## Heap sort (concept)

Repeated `heappop` after `heapify` yields sorted order **O(n log n)** time, **O(1)** extra if sorting in place (typical implementations use the same array).

```python
import heapq

def heapsort(nums: list[int]) -> list[int]:
    heapq.heapify(nums)
    return [heapq.heappop(nums) for _ in range(len(nums))]
```

(Destructive on `nums`; copy first if you need the original.)

## Dijkstra’s uses a heap

See graphs: shortest paths.

---
**<-** [Previous](01-heap-priority-queue.md) | [Index](../README.md) | [Next: Graph representations ->](../07-graphs/01-representations.md)

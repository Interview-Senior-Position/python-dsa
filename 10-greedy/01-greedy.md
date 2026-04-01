# Greedy algorithms

At each step, take the **locally optimal** choice hoping it leads to a global optimum. Works only when the problem has **greedy choice property** + **optimal substructure** (often proved by **exchange argument**).

## Activity selection (interval scheduling)

Pick max non-overlapping intervals by ending time.

```python
def max_intervals(intervals: list[tuple[int, int]]) -> int:
    intervals.sort(key=lambda x: x[1])  # sort by end
    count = 0
    end = float("-inf")
    for s, e in intervals:
        if s >= end:
            count += 1
            end = e
    return count
```

## Minimum spanning tree — Kruskal (greedy on edges)

Sort edges by weight; add edge if it connects two components **(Union-Find)**.

```python
def kruskal(n: int, edges: list[tuple[int, int, int]]) -> int:
    """Return total weight of MST; edges are (u, v, w)."""
    edges = sorted(edges, key=lambda x: x[2])
    parent = list(range(n))

    def find(x: int) -> int:
        if parent[x] != x:
            parent[x] = find(parent[x])
        return parent[x]

    total = 0
    used = 0
    for u, v, w in edges:
        ru, rv = find(u), find(v)
        if ru != rv:
            parent[rv] = ru
            total += w
            used += 1
            if used == n - 1:
                break
    return total
```

## Huffman coding (concept)

Build optimal prefix codes by repeatedly merging two smallest frequencies — classic greedy on a min-heap.

## When greedy **fails**

Example: **0/1 knapsack** is not solved by value/weight ratio greedy; use DP.

---
**<-** [Previous: String DP ->](../09-dynamic-programming/05-string-dp.md) | [Index](../README.md) | [Next: Backtracking ->](../11-backtracking/01-backtracking.md)

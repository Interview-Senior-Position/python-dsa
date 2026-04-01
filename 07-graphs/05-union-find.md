# Union-Find (Disjoint Set Union)

Maintains a partition of elements into disjoint sets with **near-constant** amortized `union` and `find` using **path compression** and **union by rank/size**.

## Implementation

```python
class UnionFind:
    __slots__ = ("parent", "rank")

    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, a: int, b: int) -> bool:
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False
        if self.rank[ra] < self.rank[rb]:
            ra, rb = rb, ra
        self.parent[rb] = ra
        if self.rank[ra] == self.rank[rb]:
            self.rank[ra] += 1
        return True


def count_components(n: int, edges: list[tuple[int, int]]) -> int:
    uf = UnionFind(n)
    for u, v in edges:
        uf.union(u, v)
    return len({uf.find(i) for i in range(n)})
```

## Use cases

- Kruskal’s MST
- Detect cycles in undirected graph when adding edges
- Offline connectivity queries

---
**<-** [Previous](04-shortest-paths.md) | [Index](../README.md) | [Next: Sorting ->](../08-sorting-searching/01-sorting.md)

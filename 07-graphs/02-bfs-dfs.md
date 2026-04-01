# BFS & DFS on graphs

## BFS — shortest hops on **unweighted** graph

```python
from collections import deque

def bfs_dist(start: int, graph: dict[int, list[int]]) -> dict[int, int]:
    dist = {start: 0}
    q = deque([start])
    while q:
        u = q.popleft()
        for v in graph[u]:
            if v not in dist:
                dist[v] = dist[u] + 1
                q.append(v)
    return dist
```

**Time:** **O(V + E)**.

## DFS — recursive

```python
def dfs_component(start: int, graph: dict[int, list[int]]) -> set[int]:
    seen = set()

    def visit(u: int) -> None:
        seen.add(u)
        for v in graph[u]:
            if v not in seen:
                visit(v)

    visit(start)
    return seen
```

## DFS — iterative

```python
def dfs_iter(start: int, graph: dict[int, list[int]]) -> list[int]:
    stack = [start]
    order = []
    seen = {start}
    while stack:
        u = stack.pop()
        order.append(u)
        for v in graph[u]:
            if v not in seen:
                seen.add(v)
                stack.append(v)
    return order
```

## Connected components count

Loop all nodes; if unvisited, run BFS/DFS and increment count.

---
**<-** [Previous](01-representations.md) | [Index](../README.md) | [Next: Topological sort ->](03-topological-sort.md)

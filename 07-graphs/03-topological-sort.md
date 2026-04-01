# Topological sort

For a **directed acyclic graph (DAG)**, topological order is a linear ordering where every edge `u → v` has **u before v**.

## Kahn’s algorithm (BFS, peeling sources)

```python
from collections import deque, defaultdict

def topological_sort_kahn(
    n: int, edges: list[tuple[int, int]]
) -> list[int] | None:
    graph: dict[int, list[int]] = defaultdict(list)
    indeg = [0] * n
    for u, v in edges:
        graph[u].append(v)
        indeg[v] += 1
    q = deque(i for i in range(n) if indeg[i] == 0)
    order: list[int] = []
    while q:
        u = q.popleft()
        order.append(u)
        for v in graph[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                q.append(v)
    return order if len(order) == n else None  # None => cycle
```

## DFS postorder stack (reverse finish order)

```python
def topological_sort_dfs(
    n: int, edges: list[tuple[int, int]]
) -> list[int] | None:
    graph: dict[int, list[int]] = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
    state = [0] * n  # 0=unseen,1=visiting,2=done
    stack: list[int] = []

    def dfs(u: int) -> bool:
        state[u] = 1
        for v in graph[u]:
            if state[v] == 1:
                return False  # back edge => cycle
            if state[v] == 0 and not dfs(v):
                return False
        state[u] = 2
        stack.append(u)
        return True

    for i in range(n):
        if state[i] == 0 and not dfs(i):
            return None
    return stack[::-1]
```

---
**<-** [Previous](02-bfs-dfs.md) | [Index](../README.md) | [Next: Shortest paths ->](04-shortest-paths.md)

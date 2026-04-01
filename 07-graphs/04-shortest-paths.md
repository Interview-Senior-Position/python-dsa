# Shortest paths

## Unweighted graph — BFS

See [`02-bfs-dfs.md`](02-bfs-dfs.md): BFS distance is shortest edge count.

## Dijkstra (non-negative weights)

Greedy relaxation with a **min-heap** of `(dist, node)`.

```python
import heapq
from math import inf
from collections import defaultdict

def dijkstra(
    start: int, graph: dict[int, list[tuple[int, float]]]
) -> dict[int, float]:
    dist: dict[int, float] = defaultdict(lambda: inf)
    dist[start] = 0.0
    pq: list[tuple[float, int]] = [(0.0, start)]
    while pq:
        d, u = heapq.heappop(pq)
        if d != dist[u]:
            continue
        for v, w in graph[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v] = nd
                heapq.heappush(pq, (nd, v))
    return dist
```

**Time:** **O((V + E) log V)** with binary heap.

## Bellman–Ford (negative edges OK, detects negative cycles)

Relax all edges **V−1** times; extra pass checks for improvement.

```python
def bellman_ford(
    n: int, edges: list[tuple[int, int, float]], src: int
) -> list[float] | None:
    dist = [float("inf")] * n
    dist[src] = 0.0
    for _ in range(n - 1):
        for u, v, w in edges:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
    for u, v, w in edges:
        if dist[u] + w < dist[v]:
            return None  # negative cycle
    return dist
```

## Floyd–Warshall (all-pairs, small V)

**O(V³)** dynamic programming: `dist[i][j] = min(dist[i][j], dist[i][k]+dist[k][j])`.

```python
def floyd_warshall(
    dist: list[list[float]],
) -> list[list[float]] | None:
    n = len(dist)
    d = [row[:] for row in dist]
    for k in range(n):
        for i in range(n):
            for j in range(n):
                if d[i][k] + d[k][j] < d[i][j]:
                    d[i][j] = d[i][k] + d[k][j]
    if any(d[i][i] < 0 for i in range(n)):
        return None
    return d
```

---
**<-** [Previous](03-topological-sort.md) | [Index](../README.md) | [Next: Union-Find ->](05-union-find.md)

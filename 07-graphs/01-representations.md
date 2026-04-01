# Graph representations

Graph **G = (V, E)**. Store vertices as integers `0..n-1` or hashable labels.

## Adjacency list (most common in Python)

```python
from collections import defaultdict

# undirected
g: dict[int, list[int]] = defaultdict(list)

def add_edge(u: int, v: int) -> None:
    g[u].append(v)
    g[v].append(u)


# weighted directed
gw: dict[int, list[tuple[int, int]]] = defaultdict(list)

def add_w(u: int, v: int, w: int) -> None:
    gw[u].append((v, w))
```

**Space:** **O(V + E)**.

## Adjacency matrix

`A[u][v] = weight` or `True/False` for unweighted.

- **Pro:** **O(1)** edge lookup.
- **Con:** **O(V²)** space; bad for sparse graphs.

```python
# unweighted: bool or 0/1
n = 5
adj = [[False] * n for _ in range(n)]
adj[0][1] = True
```

## Edge list

```python
edges = [(0, 1, 4.5), (1, 2, 1.0)]  # u, v, weight
```

Good for **Kruskal** (sort edges) if you add MST topics later.

---
**<-** [Previous: Heap algorithms ->](../06-heaps/02-heap-algorithms.md) | [Index](../README.md) | [Next: BFS & DFS ->](02-bfs-dfs.md)

# Conceptual questions — Graphs

**Theory:** [Representations](../07-graphs/01-representations.md) · [BFS/DFS](../07-graphs/02-bfs-dfs.md) · [Topological](../07-graphs/03-topological-sort.md) · [Shortest paths](../07-graphs/04-shortest-paths.md) · [Union-Find](../07-graphs/05-union-find.md)

---

### 1. Adjacency list vs matrix — when to choose each?

**Answer:** **List** for **sparse** graphs (**O(V+E)** space). **Matrix** for **dense** graphs or when you need **O(1)** edge existence check and **V** is small.

### 2. Why BFS gives shortest path in **unweighted** graphs?

**Answer:** BFS explores vertices in **nondecreasing distance** from source; first time you reach a node is via fewest edges.

### 3. Topological sort possible iff?

**Answer:** Graph is a **DAG** (no directed cycles). Cycle ⇒ Kahn’s queue empties before processing all nodes.

### 4. Union-Find `find` with path compression — why?

**Answer:** Flattens trees so future **`find`** is **nearly O(1)** amortized with union by rank/size.

### 5. Bellman–Ford vs Dijkstra?

**Answer:** **Dijkstra** faster with **non-negative** weights (**heap**). **Bellman–Ford** handles **negative** edges and detects **negative cycles**, slower (**O(VE)**).

---
**<-** [Previous](06-heaps.md) | [Questions index](README.md) | [Next: Sorting & searching ->](08-sorting-searching.md)

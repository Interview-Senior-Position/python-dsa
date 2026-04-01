# Conceptual questions — Heaps

**Theory:** [heapq basics](../06-heaps/01-heap-priority-queue.md) · [Algorithms](../06-heaps/02-heap-algorithms.md)

---

### 1. Is Python’s `heapq` a max-heap or min-heap?

**Answer:** **Min-heap** — `heappop` returns the **smallest** item.

### 2. How do you simulate a max-heap?

**Answer:** Push **negated** values, negate when popping; or wrap items in a tuple **`(-priority, tie_breaker, item)`** with extra tie-breaker to avoid comparing incomparable objects.

### 3. Time to build heap from `heapify`?

**Answer:** **O(n)** for `heapify` on **n** elements (not **n log n** each push naively compared in aggregate analysis).

### 4. When is Dijkstra’s algorithm wrong with negative edges?

**Answer:** Once a node is finalized, negative edges from it could **reduce** paths already considered — standard Dijkstra assumes **non-negative** relaxations. Use **Bellman–Ford** or other algorithms for general negative weights.

### 5. `nlargest` vs maintaining size-k heap?

**Answer:** **`heapq.nlargest(k, iterable)`** is convenient; for **streaming** data use a **size-k min-heap** of the largest seen.

---
**<-** [Previous](05-trees.md) | [Questions index](README.md) | [Next: Graphs ->](07-graphs.md)

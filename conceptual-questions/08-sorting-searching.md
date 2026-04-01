# Conceptual questions — Sorting & searching

**Theory:** [Sorting](../08-sorting-searching/01-sorting.md) · [Binary search](../08-sorting-searching/02-binary-search.md)

---

### 1. Python `list.sort` — stability?

**Answer:** **Timsort is stable** — equal elements keep **relative order**.

### 2. Merge sort vs quicksort typical interview tradeoff?

**Answer:** **Merge sort** stable, **O(n log n)** worst time, **O(n)** extra space. **Quicksort** in-place variants **fast** in practice but **O(n²)** worst without good pivots.

### 3. Lower bound for comparison-based sorting?

**Answer:** **Ω(n log n)** in worst case (decision tree argument).

### 4. `bisect_left` vs `bisect_right`?

**Answer:** **`left`** first position where element **could be inserted** keeping order (≥ target for sorted ascending). **`right`** position **after** any equal run.

### 5. Binary search on answer (min feasible `x`)?

**Answer:** When **predicate(x)** monotonic (**False** then **True**), binary search **x** in a range — classic for “smallest capacity”, “minimum speed”, and similar feasibility problems.

---
**<-** [Previous](07-graphs.md) | [Questions index](README.md) | [Next: Dynamic programming ->](09-dynamic-programming.md)

# Conceptual questions — Hashing

**Theory:** [Hash map & set](../04-hashing/01-hash-map-set.md) · [Patterns](../04-hashing/02-hashing-patterns.md)

---

### 1. Average vs worst-case `dict` lookup complexity?

**Answer:** **Average O(1)**; **worst-case O(n)** if many hash collisions (rare with CPython’s hash + resizing).

### 2. Why can’t lists be dict keys?

**Answer:** Keys must be **hashable** (immutable). Lists are **mutable** → unhashable.

### 3. `dict` vs balanced BST — when does order matter?

**Answer:** **`dict`** does **not** keep keys sorted (it keeps **insertion order**). For **sorted keys**, use **`sorted(d)`**, **`bisect`** on a sorted list, or a tree map from a library.

### 4. Two-sum with hash map — why O(n)?

**Answer:** Each element checked once; complement lookup is **O(1)** average.

### 5. Prefix sum + hash map for subarray sum — intuition.

**Answer:** If **prefix[j] − prefix[i] = k**, then subarray **(i, j]** sums to **k**. Store **frequency of prefix sums** while scanning.

---
**<-** [Previous](03-linear-structures.md) | [Questions index](README.md) | [Next: Trees ->](05-trees.md)

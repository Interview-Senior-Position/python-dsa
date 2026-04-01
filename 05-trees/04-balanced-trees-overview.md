# Balanced trees (overview)

**Goal:** keep height **\(O(\log n)\)** so search/insert stay efficient.

## AVL tree

Self-balancing BST; maintains **balance factor** (left height − right height) in `{−1, 0, 1}`. Rotations restore balance after insert/delete.

## Red–black tree

Each node has a color bit; rules ensure no path is more than twice as long as another. Used in many language runtimes (e.g., **Java `TreeMap`**, **C++ `std::map`**).

## Python

Built-in `dict` and `set` are **hash tables**, not BSTs. For **sorted** mapping, use `sortedcontainers` (third-party) or keep keys in a `list` + `bisect` if dynamic order is needed without heavy deps.

## `bisect` on sorted list

```python
import bisect

xs = [1, 3, 3, 5]
bisect.bisect_left(xs, 3)   # first position >= 3
bisect.insort(xs, 4)        # insert keeping order — O(n) shifting
```

---
**<-** [Previous](03-traversals.md) | [Index](../README.md) | [Next: Trie ->](05-trie.md)

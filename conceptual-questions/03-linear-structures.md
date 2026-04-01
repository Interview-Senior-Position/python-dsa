# Conceptual questions — Linear structures

**Theory:** [Linked lists](../03-linear-structures/01-linked-lists.md) · [Stacks](../03-linear-structures/02-stacks.md) · [Queues](../03-linear-structures/03-queues-deque.md)

---

### 1. Linked list vs Python list for random access?

**Answer:** **`list`** gives **O(1)** index access; linked list is **O(n)**. Lists win for indexing; linked lists win for **stable insert/delete at a known node** (theoretically **O(1)** pointer rewrite; finding the node still costs).

### 2. Why does Floyd’s cycle detection work?

**Answer:** If there’s a cycle, a **slow** (1 step) and **fast** (2 steps) pointer **must meet** inside the cycle; the relative speed closes the gap.

### 3. What is a monotonic stack used for?

**Answer:** Typically **next greater/smaller element** problems — each item pushed/popped once → **O(n)**.

### 4. BFS vs DFS on a tree?

**Answer:** **BFS** visits level by level (uses **queue**); good for **shortest path in unweighted** graphs and level-order. **DFS** goes deep first (**stack** or recursion); natural for path enumeration, some DP on trees.

### 5. Can one `deque` be stack and queue?

**Answer:** Yes: **`append` + `pop`** for stack; **`append` + `popleft`** for queue — all **O(1)**.

---
**<-** [Previous](02-arrays-strings.md) | [Questions index](README.md) | [Next: Hashing ->](04-hashing.md)

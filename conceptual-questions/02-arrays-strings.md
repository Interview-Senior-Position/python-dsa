# Conceptual questions — Arrays & strings

**Theory:** [Arrays](../02-arrays-strings/01-array-fundamentals.md) · [Two pointers](../02-arrays-strings/02-two-pointers.md) · [Sliding window](../02-arrays-strings/03-sliding-window.md) · [Prefix](../02-arrays-strings/04-prefix-sum.md) · [Strings](../02-arrays-strings/05-string-algorithms.md)

---

### 1. Why avoid `list.pop(0)` for a queue?

**Answer:** Removing from index **0** shifts all elements → **O(n)** per pop. Use **`collections.deque`’s `popleft`** for **O(1)**.

### 2. When does sorting + two pointers beat a hash map for 2-sum–style problems?

**Answer:** If you need **indices of original unsorted array**, sorting changes positions (unless you track pairs carefully). Hash map solves **two-sum in one pass** without sorting; two pointers on **sorted** array use **O(1)** extra space vs **O(n)** for the map.

### 3. What makes sliding window **O(n)**?

**Answer:** Each index is visited a **constant** number of times as **left** and **right** move monotonically (typically forward).

### 4. Why are Python strings immutable for algorithm design?

**Answer:** Concatenation in a loop can be **O(n²)** total copying; prefer **`list` of chars + `''.join`** or **`io.StringIO`** for big outputs.

### 5. What problem does a prefix sum array solve?

**Answer:** **Range sum queries** in **O(1)** after **O(n)** preprocessing, for static arrays.

### 6. KMP vs built-in `str.find` — when care?

**Answer:** **`find`** is highly optimized C; KMP teaches **linear** search ideas and helps when building on streaming / custom alphabet logic. For interviews, know **idea** and **failure function** role.

---
**<-** [Previous](01-foundations.md) | [Questions index](README.md) | [Next: Linear structures ->](03-linear-structures.md)

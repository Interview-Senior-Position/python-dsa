# Conceptual questions — Greedy, backtracking, bits

**Theory:** [Greedy](../10-greedy/01-greedy.md) · [Backtracking](../11-backtracking/01-backtracking.md) · [Bits](../12-bit-manipulation/01-bit-manipulation.md)

---

### 1. How do you argue a greedy is correct?

**Answer:** Often **exchange argument**: any optimal solution can be **transformed** without worse cost to one that includes the greedy choice (**greedy stays ahead** or **matroid** structure for some problems).

### 2. Backtracking vs brute force?

**Answer:** Backtracking **prunes** invalid partial assignments early — still exponential on worst case but much faster in practice for many puzzles.

### 3. Why XOR finds single unique number?

**Answer:** XOR is **commutative/associative**; pairs **`a ^ a = 0`**, so duplicated values cancel; only the unique remains.

### 4. What is `x & -x` (lowbit)?

**Answer:** Isolates the **least significant 1-bit** (used in Fenwick trees and some subset DP).

### 5. Bitmask DP complexity caution?

**Answer:** Often **O(n · 2^n)** — feasible only for small **n** (roughly **n ≤ 20–22** typical in contests).

---
**<-** [Previous](09-dynamic-programming.md) | [Questions index](README.md) | **[Back to main index](../README.md)** | [Bit manipulation notes](../12-bit-manipulation/01-bit-manipulation.md)

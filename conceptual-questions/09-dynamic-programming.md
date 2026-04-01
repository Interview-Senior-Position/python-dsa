# Conceptual questions — Dynamic programming

**Theory:** [Intro](../09-dynamic-programming/01-dp-intro.md) · [1D](../09-dynamic-programming/02-1d-dp.md) · [2D](../09-dynamic-programming/03-2d-dp.md) · [Knapsack](../09-dynamic-programming/04-knapsack.md) · [String DP](../09-dynamic-programming/05-string-dp.md)

---

### 1. Memoization vs tabulation — key tradeoff?

**Answer:** **Memo** only visits **reachable** states, easy from recursion; may hit **recursion limits**. **Tabulation** is iterative, often easier to **optimize space** rolling arrays.

### 2. When does greedy fail but DP works?

**Answer:** Example: **0/1 knapsack** — local ratio greedy can miss global optimum; **DP** considers combinations.

### 3. Why 0/1 knapsack loops capacity **backwards**?

**Answer:** To ensure each item used **once**: processing `for x from cap down to w` uses previous row’s values for **`dp[x-w]`** without reusing the item in the same iteration.

### 4. LCS recurrence intuition?

**Answer:** If last chars **match**, extend LCS from **substrings without both**. If not, take **max** of LCS dropping one side or the other.

### 5. Edit distance states?

**Answer:** **`dp[i][j]`** often cost to transform **first i** chars of **A** to **first j** of **B** — transitions from **delete, insert, replace**.

---
**<-** [Previous](08-sorting-searching.md) | [Questions index](README.md) | [Next: Greedy, backtracking, bits ->](10-greedy-backtracking-bits.md)

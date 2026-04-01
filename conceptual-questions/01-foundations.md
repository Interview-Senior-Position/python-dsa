# Conceptual questions — Foundations

**Theory:** [Big-O](../01-foundations/01-complexity-big-o.md) · [Recursion](../01-foundations/02-recursion.md) · [Math](../01-foundations/03-math-for-dsa.md)

---

### 1. Why do we use Big-O instead of exact step counts?

**Answer:** Exact counts depend on hardware, language, and constant factors. Asymptotic notation describes **how scaling behaves** as \(n\) grows, so we can compare algorithms independent of machine details.

### 2. What is amortized time? Give a Python example.

**Answer:** Amortized cost is the **average** cost per operation over a **sequence**. `list.append` is amortized **O(1)** because occasional table resizing spreads expensive copies over many cheap appends.

### 3. Does Python optimize tail recursion?

**Answer:** **No** guaranteed tail-call elimination. Deep recursion can hit **recursion limit** (`sys.getrecursionlimit()`). Prefer iteration or an explicit stack when depth can be large.

### 4. What is the recursion stack cost of `factorial(n)`?

**Answer:** **O(n)** stack frames until base case; time is also **O(n)** for this simple function.

### 5. When is `O(n log n)` sorting better than counting sort?

**Answer:** Counting sort needs a bounded integer range and **O(k)** extra space for range size **k**. If **k** is huge compared to **n**, comparison sorts like **O(n log n)** Timsort are more practical.

### 6. Why is modular exponentiation `(base ** exp) % m` computed with binary exponentiation?

**Answer:** Direct power explodes in size; repeated squaring keeps intermediates **modulo m**, in **O(log exp)** multiplications.

---
**<-** [Questions index](README.md) | [Main index](../README.md) | **[Topic: Big-O ->](../01-foundations/01-complexity-big-o.md)** | [Next Q&A: Arrays & strings ->](02-arrays-strings.md)

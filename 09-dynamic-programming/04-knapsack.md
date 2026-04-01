# Knapsack family

## 0/1 knapsack — max value with weight cap

```python
def knapsack(weights: list[int], values: list[int], cap: int) -> int:
    dp = [0] * (cap + 1)
    for w, v in zip(weights, values):
        for x in range(cap, w - 1, -1):  # reverse to avoid reuse
            dp[x] = max(dp[x], dp[x - w] + v)
    return dp[cap]
```

## Unbounded knapsack — unlimited items each

```python
def unbounded_knapsack(weights: list[int], values: list[int], cap: int) -> int:
    dp = [0] * (cap + 1)
    for x in range(1, cap + 1):
        best = dp[x]
        for w, v in zip(weights, values):
            if w <= x:
                best = max(best, dp[x - w] + v)
        dp[x] = best
    return dp[cap]
```

## Subset sum — can we hit target exactly?

```python
def can_partition_subset(nums: list[int], target: int) -> bool:
    dp = [False] * (target + 1)
    dp[0] = True
    for x in nums:
        for s in range(target, x - 1, -1):
            dp[s] = dp[s] or dp[s - x]
    return dp[target]
```

---
**<-** [Previous](03-2d-dp.md) | [Index](../README.md) | [Next: String DP ->](05-string-dp.md)

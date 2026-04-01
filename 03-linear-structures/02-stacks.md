# Stacks

**LIFO** — last in, first out. In Python use a `list` with `append` / `pop()`, or `collections.deque` if you also need queue operations from the same ends.

## Array as stack

```python
stk: list[int] = []
stk.append(5)
stk.append(7)
top = stk[-1]
stk.pop()
```

## Valid parentheses

```python
def is_valid(s: str) -> bool:
    pairs = {")": "(", "]": "[", "}": "{"}
    stk: list[str] = []
    for ch in s:
        if ch in "([{":
            stk.append(ch)
        else:
            if not stk or stk[-1] != pairs[ch]:
                return False
            stk.pop()
    return not stk
```

## Monotonic stack

Keep stack **increasing** or **decreasing** to find next greater / smaller element in **O(n)**.

```python
def next_greater(nums: list[int]) -> list[int]:
    """
    For each index, next greater element to the right.
    Use -1 if none.
    """
    n = len(nums)
    ans = [-1] * n
    stk: list[int] = []  # indices, values decreasing
    for i in range(n):
        while stk and nums[stk[-1]] < nums[i]:
            j = stk.pop()
            ans[j] = nums[i]
        stk.append(i)
    return ans
```

---
**<-** [Previous](01-linked-lists.md) | [Index](../README.md) | [Next: Queues & deque ->](03-queues-deque.md)

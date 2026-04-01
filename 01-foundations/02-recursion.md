# Recursion & the call stack

A recursive function solves a problem by calling itself on **smaller subproblems** until a **base case** stops the recursion.

## Template

```python
def recurse(state) -> ...:
    if base_case(state):
        return trivial_value
    # reduce / divide
    return combine(recurse(smaller_state(state)))
```

## Example: factorial

```python
def factorial(n: int) -> int:
    if n <= 1:
        return 1
    return n * factorial(n - 1)
```

**Stack depth** is \(O(n)\); **time** is \(O(n)\).

## Example: Fibonacci (naive vs memoized)

```python
from functools import lru_cache

def fib_naive(n: int) -> int:
    if n < 2:
        return n
    return fib_naive(n - 1) + fib_naive(n - 2)  # exponential time


@lru_cache(maxsize=None)
def fib_memo(n: int) -> int:
    if n < 2:
        return n
    return fib_memo(n - 1) + fib_memo(n - 2)  # O(n) time, O(n) space


def fib_iter(n: int) -> int:
    """O(n) time, O(1) space."""
    if n < 2:
        return n
    a, b = 0, 1
    for _ in range(2, n + 1):
        a, b = b, a + b
    return b
```

## Tail recursion (note for Python)

Python **does not** guarantee tail-call optimization; prefer loops or explicit stacks for very deep recursion.

## Explicit stack (DFS-style)

```python
def preorder_iter(root):
    """Simulate recursive preorder with a stack."""
    stack = [root]
    out = []
    while stack:
        node = stack.pop()
        if not node:
            continue
        out.append(node.val)
        stack.append(node.right)
        stack.append(node.left)
    return out
```

---
**<-** [Previous](01-complexity-big-o.md) | [Index](../README.md) | [Next: Math for DSA ->](03-math-for-dsa.md)

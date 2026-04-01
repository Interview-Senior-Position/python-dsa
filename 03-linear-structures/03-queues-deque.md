# Queues & `deque`

**FIFO** — first in, first out. Use `collections.deque` for **O(1)** `append` and `popleft`. Avoid `list.pop(0)` (linear).

## Basic queue

```python
from collections import deque

q: deque[int] = deque()
q.append(1)
q.append(2)
q.popleft()  # 1
```

## BFS level order (tree)

```python
def bfs_levels(root) -> list[list[int]]:
    if not root:
        return []
    res: list[list[int]] = []
    q = deque([root])
    while q:
        level = []
        for _ in range(len(q)):
            node = q.popleft()
            level.append(node.val)
            if node.left:
                q.append(node.left)
            if node.right:
                q.append(node.right)
        res.append(level)
    return res
```

## Double-ended queue patterns

- Sliding window maximum (monotonic deque).
- Palindrome checker with deque from both ends.

```python
from collections import deque

def is_pal_deque(s: str) -> bool:
    d = deque(c for c in s.lower() if c.isalnum())
    while len(d) > 1:
        if d.popleft() != d.pop():
            return False
    return True
```

---
**<-** [Previous](02-stacks.md) | [Index](../README.md) | [Next: Hash map & set ->](../04-hashing/01-hash-map-set.md)

# Hash maps & sets in Python

`dict` and `set` are **hash tables**: average **O(1)** lookup, insert, delete. Keys must be **hashable** (immutable scalars, tuples of hashables, frozen sets, etc.).

## Basics

```python
d: dict[str, int] = {}
d["a"] = 1
"a" in d
d.get("b", 0)

s = {1, 2, 3}
s.add(4)
s.remove(2)
```

## `defaultdict` & `Counter`

```python
from collections import defaultdict, Counter

dd = defaultdict(list)
dd["k"].append(1)

cnt = Counter("banana")
cnt["a"]  # 3
```

## `dict` preserves insertion order (3.7+)

Iteration order follows insert order; re-assigning an existing key does not move it to the end unless you `pop` and reinsert.

## Hashable custom keys

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Point:
    x: int
    y: int

vis: set[Point] = set()
vis.add(Point(1, 2))
```

## Complexity notes

- Worst-case collisions can degrade to **O(n)** per operation; rare with good hashing.
- Space is **O(k)** for **k** stored keys.

---
**<-** [Previous: Queues & deque ->](../03-linear-structures/03-queues-deque.md) | [Index](../README.md) | [Next: Hashing patterns ->](02-hashing-patterns.md)

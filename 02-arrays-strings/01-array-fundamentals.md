# Arrays & lists in Python

Python’s `list` is a **dynamic array**: contiguous storage, **O(1)** index access, **amortized O(1)** `append`, **O(n)** insert/delete in the middle.

## Indexing & slicing

```python
xs = [10, 20, 30, 40]
xs[-1]      # 40 — last element
xs[1:3]     # [20, 30] — slice [1, 3)
xs[::-1]    # reversed copy
```

## Common patterns

```python
nums = [3, 1, 4, 1, 5]

sorted(nums)           # new sorted list
nums.sort()            # in-place O(n log n)
max(nums), min(nums)
sum(nums)

# enumeration
for i, v in enumerate(nums):
    ...

# frequency
from collections import Counter
Counter(nums)          # multiset counts
```

## List as stack / queue

```python
stk = []
stk.append(1)    # push
stk.pop()        # pop O(1)

from collections import deque
q = deque()
q.append(1)
q.popleft()      # O(1) — prefer over list.pop(0)
```

## Rotations & copy

```python
from collections import deque

d = deque([1, 2, 3, 4])
d.rotate(1)      # right rotate; deque([4,1,2,3])

import copy
shallow = copy.copy(nested)      # one level
deep = copy.deepcopy(nested)     # full tree
```

## `array` module (optional)

Fixed-type C arrays via `array.array('i', ...)` save memory; most interview code uses `list[int]`.

---
**<-** [Previous: Math for DSA ->](../01-foundations/03-math-for-dsa.md) | [Index](../README.md) | [Next: Two pointers ->](02-two-pointers.md)

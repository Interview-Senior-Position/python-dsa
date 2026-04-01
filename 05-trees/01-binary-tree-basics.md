# Binary tree basics

A **binary tree** node has at most two children: `left` and `right`.

## Definition

```python
class TreeNode:
    __slots__ = ("val", "left", "right")

    def __init__(
        self,
        val: int = 0,
        left: "TreeNode | None" = None,
        right: "TreeNode | None" = None,
    ):
        self.val = val
        self.left = left
        self.right = right
```

## Properties

- **Full** binary tree: every node has 0 or 2 children.
- **Complete** binary tree: all levels filled except possibly the last, filled left to right.
- **Height** \(h\): longest root-to-leaf path edge count; nodes at most \(2^{h+1}-1\).

## Max depth (recursive)

```python
def max_depth(root: TreeNode | None) -> int:
    if not root:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))
```

## Tree from LeetCode-style list

`[1,2,3,None,None,4]` — level-order with `None` markers (common in platforms).

---
**<-** [Previous: Hashing patterns ->](../04-hashing/02-hashing-patterns.md) | [Index](../README.md) | [Next: Binary search trees ->](02-bst.md)

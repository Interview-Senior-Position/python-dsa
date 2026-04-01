# Binary search trees (BST)

BST property: for every node, **left subtree values < node.val**, **right subtree values > node.val** (for strict BST; duplicates policy varies).

## Search

```python
def search_bst(root: TreeNode | None, val: int) -> TreeNode | None:
    while root and root.val != val:
        root = root.left if val < root.val else root.right
    return root
```

Average **O(h)** time; **h** is height (log n if balanced, n if skewed).

## Insert

```python
def insert_bst(root: TreeNode | None, val: int) -> TreeNode:
    if not root:
        return TreeNode(val)
    if val < root.val:
        root.left = insert_bst(root.left, val)
    else:
        root.right = insert_bst(root.right, val)
    return root
```

## Inorder traversal of BST → sorted order

```python
def inorder(root: TreeNode | None) -> list[int]:
    if not root:
        return []
    return inorder(root.left) + [root.val] + inorder(root.right)
```

## Validate BST

Track allowed `(low, high)` interval per node.

```python
def is_bst(root: TreeNode | None) -> bool:
    def dfs(node: TreeNode | None, lo: float, hi: float) -> bool:
        if not node:
            return True
        if not (lo < node.val < hi):
            return False
        return dfs(node.left, lo, node.val) and dfs(node.right, node.val, hi)

    return dfs(root, float("-inf"), float("inf"))
```

---
**<-** [Previous](01-binary-tree-basics.md) | [Index](../README.md) | [Next: Traversals ->](03-traversals.md)

# Conceptual questions — Trees

**Theory:** [Basics](../05-trees/01-binary-tree-basics.md) · [BST](../05-trees/02-bst.md) · [Traversals](../05-trees/03-traversals.md) · [Balanced](../05-trees/04-balanced-trees-overview.md) · [Trie](../05-trees/05-trie.md)

---

### 1. BST search worst-case time?

**Answer:** **O(h)** height; **O(log n)** if balanced, **O(n)** if skewed (sorted insert order).

### 2. Why inorder of BST is sorted?

**Answer:** Inorder visits **left → root → right**; BST property places all smaller keys left, larger right — induction yields sorted order.

### 3. BFS vs preorder?

**Answer:** **BFS** uses **level order** (queue); **preorder** is depth-first (**root before children**).

### 4. Trie vs hash set for exact word lookup?

**Answer:** **Hash set** **O(L)** average for word length **L**. **Trie** shines for **prefix** queries, autocomplete, and shared-prefix memory (sometimes).

### 5. Why AVL / red–black trees?

**Answer:** Self-balancing keeps **height ~ log n** so operations don’t degrade to **O(n)** like a naive BST on sorted input.

---
**<-** [Previous](04-hashing.md) | [Questions index](README.md) | [Next: Heaps ->](06-heaps.md)



<｜tool▁calls▁begin｜><｜tool▁call▁begin｜>
StrReplace
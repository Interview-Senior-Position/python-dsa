# Trie (prefix tree)

A trie stores strings sharing **common prefixes** as paths from the root. Useful for autocomplete, prefix counts, XOR max queries on binary trie.

## Node map implementation

```python
class TrieNode:
    __slots__ = ("children", "is_end")

    def __init__(self):
        self.children: dict[str, TrieNode] = {}
        self.is_end = False


class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for ch in word:
            node = node.children.setdefault(ch, TrieNode())
        node.is_end = True

    def search(self, word: str) -> bool:
        node = self.root
        for ch in word:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return node.is_end

    def starts_with(self, prefix: str) -> bool:
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return True
```

## Space / time

- Insert/search **O(L)** for word length **L**.
- Space can be large with many unique prefixes (`O(AL * N)` alphabet size × total chars).

---
**<-** [Previous](04-balanced-trees-overview.md) | [Index](../README.md) | [Next: Heap & heapq ->](../06-heaps/01-heap-priority-queue.md)

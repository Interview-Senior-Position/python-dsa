# String algorithms (Python)

Strings are immutable sequences; many list techniques apply. For **large** text processing, `str` methods and `re` are idiomatic.

## Python built-ins

```python
s = "hello world"
s.split()              # ['hello', 'world']
"-".join(["a", "b"])   # 'a-b'
s.find("ll")           # 2, or -1
s.count("l")
reversed(s)            # iterator
```

## Check palindrome, anagram

```python
from collections import Counter

def is_palindrome(s: str) -> bool:
    s = "".join(c.lower() for c in s if c.isalnum())
    return s == s[::-1]


def is_anagram(a: str, b: str) -> bool:
    return Counter(a) == Counter(b)
```

## KMP (sketch) — linear pattern search

Full KMP builds a **failure function** on the pattern to avoid resetting the text pointer.

```python
def kmp_search(text: str, pat: str) -> int:
    """Return start index or -1 (educational — use str.find in production)."""
    if not pat:
        return 0
    n, m = len(text), len(pat)
    fail = [0] * m
    j = 0
    for i in range(1, m):
        while j and pat[i] != pat[j]:
            j = fail[j - 1]
        if pat[i] == pat[j]:
            j += 1
        fail[i] = j
    j = 0
    for i in range(n):
        while j and text[i] != pat[j]:
            j = fail[j - 1]
        if text[i] == pat[j]:
            j += 1
        if j == m:
            return i - m + 1
    return -1
```

## Rolling hash (Rabin–Karp idea)

Use a polynomial hash modulo a large prime for substring comparison in **average** O(n).

---
**<-** [Previous](04-prefix-sum.md) | [Index](../README.md) | [Next: Linked lists ->](../03-linear-structures/01-linked-lists.md)

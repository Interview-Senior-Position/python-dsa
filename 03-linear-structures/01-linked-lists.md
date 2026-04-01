# Linked lists

A linked list is a chain of **nodes** `(value, next)`. Python has no built-in singly linked list; interviews often use a simple class or **LeetCode-style** `ListNode`.

## Node definition

```python
class ListNode:
    __slots__ = ("val", "next")

    def __init__(self, val: int = 0, next: "ListNode | None" = None):
        self.val = val
        self.next = next
```

## Traverse

```python
def to_list(head: ListNode | None) -> list[int]:
    out = []
    while head:
        out.append(head.val)
        head = head.next
    return out
```

## Reverse linked list (iterative)

```python
def reverse_list(head: ListNode | None) -> ListNode | None:
    prev = None
    cur = head
    while cur:
        nxt = cur.next
        cur.next = prev
        prev, cur = cur, nxt
    return prev
```

## Fast & slow pointers — middle / cycle

```python
def has_cycle(head: ListNode | None) -> bool:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False
```

## Merge two sorted lists

```python
def merge_two(
    l1: ListNode | None, l2: ListNode | None
) -> ListNode | None:
    dummy = ListNode()
    tail = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            tail.next, l1 = l1, l1.next
        else:
            tail.next, l2 = l2, l2.next
        tail = tail.next
    tail.next = l1 or l2
    return dummy.next
```

**Complexity:** most single-pass list algorithms are **O(n)** time, **O(1)** extra space.

---
**<-** [Previous: String algorithms ->](../02-arrays-strings/05-string-algorithms.md) | [Index](../README.md) | [Next: Stacks ->](02-stacks.md)

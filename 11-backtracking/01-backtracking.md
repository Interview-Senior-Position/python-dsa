# Backtracking

Explore a **decision tree**: try a choice, recurse, then **undo** (backtrack). Prune when constraints fail.

## Template

```python
def backtrack(state) -> None:
    if reject(state):
        return
    if accept(state):
        record(state)
        return
    for choice in candidates(state):
        make_move(choice)
        backtrack(state)
        undo_move(choice)
```

## Subsets

```python
def subsets(nums: list[int]) -> list[list[int]]:
    res: list[list[int]] = []
    path: list[int] = []

    def dfs(start: int) -> None:
        res.append(path.copy())
        for i in range(start, len(nums)):
            path.append(nums[i])
            dfs(i + 1)
            path.pop()

    dfs(0)
    return res
```

## N-Queens (sketch)

```python
def solve_n_queens(n: int) -> list[list[str]]:
    cols = set()
    diag1 = set()  # r - c
    diag2 = set()  # r + c
    board = [["."] * n for _ in range(n)]
    res: list[list[str]] = []

    def dfs(r: int) -> None:
        if r == n:
            res.append(["".join(row) for row in board])
            return
        for c in range(n):
            if c in cols or (r - c) in diag1 or (r + c) in diag2:
                continue
            cols.add(c)
            diag1.add(r - c)
            diag2.add(r + c)
            board[r][c] = "Q"
            dfs(r + 1)
            board[r][c] = "."
            cols.remove(c)
            diag1.remove(r - c)
            diag2.remove(r + c)

    dfs(0)
    return res
```

---
**<-** [Previous](../10-greedy/01-greedy.md) | [Index](../README.md) | [Next: Bit manipulation ->](../12-bit-manipulation/01-bit-manipulation.md)

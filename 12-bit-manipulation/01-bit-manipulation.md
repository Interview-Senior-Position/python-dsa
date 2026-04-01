# Bit manipulation

Integers in Python have **unlimited precision**; bit tricks still apply for finite-width reasoning and CP.

## Basic ops

```python
x & y   # AND
x | y   # OR
x ^ y   # XOR
~x      # NOT (infinite ones in two's complement abstraction)
x << k  # left shift
x >> k  # arithmetic right (Python: sign extends)
```

## Lowbit (power-of-2 isolate)

```python
def lowbit(x: int) -> int:
    return x & -x
```

## Count set bits (popcount)

```python
def popcount(x: int) -> int:
    return x.bit_count()  # Python 3.10+; else: bin(x).count("1")
```

## Subset enumeration of bitmask

```python
def subsets_mask(mask: int):
    sub = mask
    while True:
        yield sub
        if sub == 0:
            break
        sub = (sub - 1) & mask
```

## XOR properties

- `a ^ a == 0`
- `a ^ 0 == a`
- **Single number** that appears once while others appear twice: XOR all values.

```python
def single_number(nums: list[int]) -> int:
    x = 0
    for n in nums:
        x ^= n
    return x
```

## Fenwick tree uses lowbit (optional)

Binary indexed tree updates use `i += lowbit(i)` and queries `i -= lowbit(i)`.

---
**<-** [Previous](../11-backtracking/01-backtracking.md) | [Index](../README.md) | [Next: Conceptual questions ->](../conceptual-questions/README.md)

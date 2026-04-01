# Math for DSA

Common mathematical ideas used in competitive programming and interviews.

## Modular arithmetic

```python
MOD = 10**9 + 7

def mod_add(a: int, b: int) -> int:
    return (a + b) % MOD


def mod_mul(a: int, b: int) -> int:
    return (a * b) % MOD
```

## Powers (fast binary exponentiation)

```python
def pow_mod(base: int, exp: int, m: int) -> int:
    """base^exp % m in O(log exp)."""
    res = 1
    base %= m
    while exp > 0:
        if exp & 1:
            res = (res * base) % m
        base = (base * base) % m
        exp >>= 1
    return res
```

## GCD & LCM

```python
import math

def lcm(a: int, b: int) -> int:
    return a * b // math.gcd(a, b)
```

## Primes (trial division sketch)

```python
def is_prime(n: int) -> bool:
    if n < 2:
        return False
    r = int(n**0.5)
    for d in range(2, r + 1):
        if n % d == 0:
            return False
    return True
```

## Combinations (binomial coefficient)

```python
from math import comb  # Python 3.8+

# C(n, k) = n! / (k! (n-k)!)
def n_choose_k(n: int, k: int) -> int:
    return comb(n, k)
```

## Inclusion–exclusion & counting (concept)

For “count objects satisfying at least one property…”, inclusion–exclusion relates unions of sets to intersections; useful in bitmask / DP counting problems.

---
**<-** [Previous](02-recursion.md) | [Index](../README.md) | [Next: Array fundamentals ->](../02-arrays-strings/01-array-fundamentals.md)

# Hash Function Properties

## The Big Three

### 1. Preimage Resistance (One-wayness)
Given `h = H(m)`, it should be computationally infeasible to find `m`.
This is what makes hashing "irreversible."

### 2. Second Preimage Resistance
Given `m1`, it should be hard to find `m2 != m1` such that `H(m1) = H(m2)`.
Prevents forging a different message with the same hash.

### 3. Collision Resistance
Should be hard to find ANY pair `(m1, m2)` where `m1 != m2` and `H(m1) = H(m2)`.
Stronger than second preimage resistance.

## Birthday Paradox

For an n-bit hash function:
- Preimage attack: O(2^n) — brute force
- Collision attack: O(2^(n/2)) — birthday bound

This is why SHA-256 provides 128-bit collision security.

## Avalanche Effect

A good hash function should satisfy the Strict Avalanche Criterion (SAC):
flipping one input bit should flip each output bit with ~50% probability.

```
SHA256("hello")  = 2cf24d...
SHA256("hellp")  = 37503f...  (completely different)
```

## Random Oracle Model

In theoretical crypto, hash functions are often modeled as "random oracles" —
perfect black boxes that return uniform random output for each unique input.
Real hash functions approximate this but aren't truly random.

# Verkle Trees

## Overview

Next-generation state tree structure for Ethereum (EIP-6800).
"Verkle" = Vector commitment + Merkle.

## Why Replace Patricia Tries?

- Patricia trie proofs are large (~4 KB per account)
- Verkle proofs are much smaller (~150 bytes per value)
- Enables stateless clients (critical for Ethereum scaling)

## How They Work

### Vector Commitments (IPA/KZG)
Instead of hashing pairs (Merkle), commit to vectors of children:
```
Patricia: Hash(child1 || child2)  — 2 children per node
Verkle:   Commit(child1, child2, ..., child256)  — 256 children
```

Wider branching = shallower tree = smaller proofs.

### Inner Product Arguments (IPA)
Used for the polynomial commitment scheme:
- No trusted setup (unlike KZG)
- Based on the Pedersen commitment scheme
- Proof of evaluation at a point

## Proof Size Comparison

| Tree Type | Proof Size (1 value) | Proof Size (1000 values) |
|-----------|---------------------|--------------------------|
| Patricia  | ~4 KB               | ~4 MB                    |
| Verkle    | ~150 B              | ~100 KB                  |

## Current Status

- Active development in Ethereum
- go-verkle implementation exists
- Expected in a future Ethereum hard fork

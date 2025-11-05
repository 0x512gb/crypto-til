# Merkle Trees

## Overview

Binary tree of hashes. Enables efficient and secure verification
of data integrity.

## Construction

```
        Root Hash
       /         \
    H(AB)       H(CD)
   /    \      /    \
  H(A)  H(B) H(C)  H(D)
   |     |    |     |
   A     B    C     D
```

Each leaf is a hash of data.
Each internal node is a hash of its two children.

## Merkle Proof

To prove that C is in the tree, provide:
- H(D) (sibling)
- H(AB) (uncle)

Verifier computes:
```
H(CD) = Hash(H(C) || H(D))
Root = Hash(H(AB) || H(CD))
```
Compare with known root. O(log n) proof size.

## In Bitcoin

- Transaction Merkle tree in each block header
- SPV (Simplified Payment Verification) relies on Merkle proofs
- Allows light clients to verify transactions without full blocks

## In Ethereum

Three trees per block:
1. State trie (account balances, nonces, code)
2. Transaction trie
3. Receipt trie (logs, events)

These are Modified Merkle Patricia Tries (not binary trees).

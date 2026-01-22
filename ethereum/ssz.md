# SSZ (Simple Serialize)

## Overview

Serialization format for Ethereum's consensus layer (beacon chain).
Replaces RLP for consensus data.

## Why Not RLP?

- RLP doesn't support Merkleization natively
- RLP has no schema — hard to generalize proof generation
- SSZ is designed for efficient Merkle proofs

## Encoding Rules

### Fixed-size types
Encoded directly in little-endian:
```
uint8:    1 byte
uint64:   8 bytes (little-endian)
bool:     1 byte (0x00 or 0x01)
Bytes32:  32 bytes
```

### Variable-size types
Use offset-based encoding:
```
Container(a: uint64, b: List[uint64]):
  [a: 8 bytes] [offset_b: 4 bytes] [b_data...]
```

### Containers
Fields concatenated in order. Variable-length fields use offsets.

## Merkleization (hash_tree_root)

Every SSZ value has a Merkle root:
1. Serialize the value
2. Split into 32-byte chunks (pad if needed)
3. Build a binary Merkle tree
4. Root is the hash_tree_root

This enables efficient proofs for any field in any struct.

## Generalized Indices

Each node in the Merkle tree has an index:
```
         1
       /   \
      2     3
     / \   / \
    4   5 6   7
```

Enables compact Merkle proofs: path from leaf to root.

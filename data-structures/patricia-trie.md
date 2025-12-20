# Patricia Trie (Modified Merkle Patricia Trie)

## Overview

Ethereum's state storage structure. A combination of:
- Patricia trie (path compression)
- Merkle tree (hash-based verification)

## Node Types

### 1. Branch Node
- 17 items: 16 children (one per hex nibble) + value
- Fan-out of 16 (hexary trie)

### 2. Leaf Node
- [encodedPath, value]
- Stores the remaining key path and the value

### 3. Extension Node
- [encodedPath, next_node_hash]
- Path compression: collapses single-child chains

## Hex Prefix Encoding

Distinguishes leaf vs extension nodes:
```
0: extension, even remaining nibbles
1: extension, odd remaining nibbles
2: leaf, even remaining nibbles
3: leaf, odd remaining nibbles
```

## Why Ethereum Uses It

- Efficient proofs of inclusion AND exclusion
- Deterministic root hash for any state
- Light clients can verify individual account states
- Supports efficient state diff computation

## Performance Issues

- Many database reads per lookup (deep trie)
- Storage overhead from hashing at every node
- Why Verkle trees are being explored as replacement

# Keccak-256

## Overview

Keccak is the algorithm that won NIST's SHA-3 competition (2012).
Ethereum uses Keccak-256 (pre-NIST standardization version).

Note: Ethereum's "SHA3" is actually Keccak-256, NOT NIST SHA-3.
They differ in padding: Keccak uses `0x01`, SHA-3 uses `0x06`.

## Sponge Construction

Unlike SHA-2's Merkle-Damgard, Keccak uses a sponge:

```
State = [0...0]  (1600 bits)
         |
Absorb: XOR message blocks into state, apply permutation
         |
Squeeze: Extract output blocks from state
```

Parameters:
- Rate (r): bits absorbed per block (1088 for Keccak-256)
- Capacity (c): security parameter (512 for Keccak-256)
- r + c = 1600

## In Ethereum

```solidity
// Solidity
bytes32 hash = keccak256(abi.encodePacked(data));

// Address derivation
address = keccak256(publicKey)[12:]  // last 20 bytes
```

## vs SHA-256

| Property | SHA-256 | Keccak-256 |
|----------|---------|------------|
| Construction | Merkle-Damgard | Sponge |
| Length extension | Vulnerable | Resistant |
| State size | 256 bits | 1600 bits |
| Used in | Bitcoin | Ethereum |

# Taproot — BIP-340, 341, 342

## Overview

Bitcoin's most significant upgrade since SegWit. Activated November 2021.
Combines Schnorr signatures, MAST, and Taptweak.

## Three BIPs

### BIP-340: Schnorr Signatures
- x-only public keys (32 bytes)
- Deterministic nonces
- Batch verification

### BIP-341: Taproot (SegWit v1)
Key path + Script path spending:

```
Output key Q = P + hash(P, script_tree) * G

Key path: Sign with internal key P (looks like any payment)
Script path: Reveal script + Merkle proof
```

The key insight: most transactions are cooperative. Only reveal
the script tree if there's a dispute.

### BIP-342: Tapscript
Updated script system for Taproot:
- OP_CHECKSIGADD (replaces OP_CHECKMULTISIG)
- Signature validation uses Schnorr
- Leaf versioning for future upgrades

## Privacy Benefits

- All Taproot outputs look the same (32-byte key)
- Cooperative multisig looks identical to single-sig
- Only the executed script path is revealed

# Schnorr Signatures

## Overview

Simpler and more elegant than ECDSA. Patented until 2008,
which is why Bitcoin initially used ECDSA instead.

## Signing (simplified)

1. Private key: x, Public key: P = xG
2. Choose random nonce k, compute R = kG
3. e = H(R || P || m) — challenge
4. s = k + e*x — response
5. Signature: (R, s) or (e, s)

## Verification

Check: s*G == R + e*P

```
s*G = (k + ex)*G = kG + exG = R + eP  ✓
```

## Key Property: Linearity

Schnorr signatures are linear, enabling:

### Multi-signatures (MuSig)
Multiple signers can produce a single signature:
```
P_agg = P1 + P2 + P3
R_agg = R1 + R2 + R3
s_agg = s1 + s2 + s3
```
Looks like a single-signer signature on-chain (privacy + smaller tx).

### Adapter Signatures
Enable atomic swaps and payment channels without hash locks.

## In Bitcoin (BIP-340)

Taproot (activated Nov 2021) introduced Schnorr signatures:
- x-only public keys (32 bytes, no prefix)
- Batch verification possible
- Enables MuSig2, FROST (threshold sigs)

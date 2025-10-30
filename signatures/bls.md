# BLS Signatures

## Overview

Boneh-Lynn-Shacham signatures. Based on bilinear pairings on elliptic curves.

## Pairing

A bilinear pairing is a map e: G1 x G2 -> GT where:
- e(aP, bQ) = e(P, Q)^(ab) — bilinearity
- e(P, Q) != 1 for generators P, Q — non-degeneracy

## Signing

- Private key: sk (scalar)
- Public key: pk = sk * G2
- Signature: sig = sk * H(m) where H maps to G1

## Verification

Check: e(sig, G2) == e(H(m), pk)

```
e(sig, G2) = e(sk * H(m), G2) = e(H(m), G2)^sk
e(H(m), pk) = e(H(m), sk * G2) = e(H(m), G2)^sk  ✓
```

## Aggregation

The killer feature: signatures can be aggregated.

```
agg_sig = sig1 + sig2 + ... + sigN
agg_pk = pk1 + pk2 + ... + pkN
Verify: e(agg_sig, G2) == e(H(m), agg_pk)
```

One verification for N signatures.

## Used In

- Ethereum 2.0 (beacon chain validators)
- Chia blockchain
- Threshold signatures
- Curve: BLS12-381

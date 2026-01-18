# zk-STARKs

**S**calable **T**ransparent **AR**guments of **K**nowledge

## vs SNARKs

| Property | SNARKs | STARKs |
|----------|--------|--------|
| Trusted setup | Yes (toxic waste) | No (transparent) |
| Proof size | ~200 bytes | ~50-200 KB |
| Verification time | O(1) | O(log^2 n) |
| Post-quantum | No (relies on pairings) | Yes (hash-based) |
| Prover time | Faster | Slower |

## Key Ideas

### Algebraic Intermediate Representation (AIR)
Express computation as polynomial constraints over a trace table.

### FRI (Fast Reed-Solomon Interactive Oracle Proofs)
Core proof technique. Uses Reed-Solomon codes to check that a
function is close to a low-degree polynomial.

No elliptic curves — only hash functions and field arithmetic.

## Why Transparent?

The verifier's randomness is derived from the proof itself
(Fiat-Shamir). No per-circuit trusted setup needed.

## Used In

- StarkNet (Ethereum L2)
- StarkEx (dYdX v3, ImmutableX)
- Cairo language (StarkWare's proving language)

## Trade-off

Larger proofs are the main downside. Research is working on
reducing proof sizes (recursion, aggregation).

# Zero-Knowledge Proofs — Basics

## Definition

A zero-knowledge proof lets a prover convince a verifier that a statement
is true without revealing any information beyond the truth of the statement.

## Three Properties

1. **Completeness**: If the statement is true, an honest prover can
   convince an honest verifier.

2. **Soundness**: If the statement is false, no cheating prover can
   convince the verifier (except with negligible probability).

3. **Zero-knowledge**: The verifier learns nothing except that the
   statement is true.

## Classic Example: Ali Baba's Cave

A circular cave with a locked door in the middle.
- Prover knows the secret to open the door
- Prover enters from a random side
- Verifier calls out which side to exit from
- If prover knows the secret, they can always exit correctly
- Repeat many times to build confidence

## Interactive vs Non-Interactive

- **Interactive**: Prover and verifier exchange messages (multiple rounds)
- **Non-Interactive (NIZK)**: Single message from prover to verifier
  - Fiat-Shamir heuristic: Replace verifier's randomness with hash

## Use Cases in Crypto

- **Privacy**: Zcash (shielded transactions)
- **Scalability**: zk-Rollups (prove batch validity off-chain)
- **Identity**: Prove age > 18 without revealing birthdate
- **Compliance**: Prove solvency without revealing balances

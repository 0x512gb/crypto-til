# zk-SNARKs

**S**uccinct **N**on-interactive **AR**guments of **K**nowledge

## Properties

- **Succinct**: Proof is small (constant size, ~200 bytes)
- **Non-interactive**: Single message, no back-and-forth
- **Arguments**: Computationally sound (not information-theoretic)
- **Knowledge**: Prover must "know" a witness, not just that one exists

## How It Works (High Level)

1. **Arithmetization**: Convert computation into arithmetic circuit
2. **R1CS**: Express circuit as Rank-1 Constraint System
3. **QAP**: Convert R1CS to Quadratic Arithmetic Program (polynomial)
4. **Trusted Setup**: Generate proving/verification keys (toxic waste!)
5. **Prove**: Create proof using witness and proving key
6. **Verify**: Check proof using verification key (fast, O(1))

## Trusted Setup

The biggest drawback. Requires generating parameters that must
be destroyed. If the "toxic waste" is kept, fake proofs can be created.

Solutions:
- Multi-party ceremonies (powers of tau)
- Transparent setups (no trusted setup): STARKs, Bulletproofs

## Groth16

Most efficient SNARK construction:
- Proof size: 3 group elements (~192 bytes)
- Verification: 3 pairings (constant time)
- Requires per-circuit trusted setup

## In Practice

- Zcash: Privacy-preserving transactions
- Filecoin: Proof of replication
- zk-Rollups: Ethereum L2 scaling (zkSync, Scroll, Polygon zkEVM)

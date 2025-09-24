# Scrypt & Argon2

## The Problem with PBKDF2

PBKDF2 only requires CPU time. Attackers with GPUs/ASICs can parallelize
the computation cheaply. We need memory-hard functions.

## Scrypt

Memory-hard KDF by Colin Percival (2009).

Parameters:
- N: CPU/memory cost (must be power of 2)
- r: Block size
- p: Parallelization

Typical: N=2^20, r=8, p=1 (uses ~1 GB RAM)

Used in:
- Litecoin mining (with lower params)
- Various password storage systems

## Argon2

Winner of the Password Hashing Competition (2015).

Three variants:
- **Argon2d**: Data-dependent memory access (mining, no side-channel risk)
- **Argon2i**: Data-independent access (password hashing)
- **Argon2id**: Hybrid (recommended default)

Parameters:
- Memory cost (KiB)
- Time cost (iterations)
- Parallelism (threads)

## Comparison

| KDF | CPU | Memory | GPU-resistant |
|-----|-----|--------|---------------|
| PBKDF2 | High | None | No |
| Scrypt | High | High | Yes |
| Argon2id | Configurable | Configurable | Yes |

Argon2id is the current best practice for password hashing.

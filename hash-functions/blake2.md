# BLAKE2

## Overview

Cryptographic hash function. Faster than SHA-256, MD5, and SHA-1.
Based on ChaCha stream cipher's core permutation.

## Variants

| Variant | Output | Optimized for |
|---------|--------|---------------|
| BLAKE2b | up to 64 bytes | 64-bit platforms |
| BLAKE2s | up to 32 bytes | 32-bit/embedded |
| BLAKE2bp | parallel BLAKE2b | multi-core |
| BLAKE2sp | parallel BLAKE2s | multi-core |

## Features

- **Keyed hashing** (built-in MAC, no need for HMAC)
- **Salted hashing** (built-in salt parameter)
- **Personalization** (domain separation)
- **Tree hashing** mode

## BLAKE3

Latest evolution (2020):
- Even faster (uses Merkle tree internally for parallelism)
- Single variant (no b/s split)
- Always 256-bit output
- Can be used as: hash, MAC, KDF, XOF

## Used In

- Zcash (Equihash PoW uses BLAKE2b)
- Argon2 password hashing (uses BLAKE2b internally)
- WireGuard (BLAKE2s for MAC)
- libsodium (crypto_generichash)

## Performance

Typically 2-3x faster than SHA-256 in software
(no hardware acceleration needed).

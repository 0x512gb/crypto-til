# AES (Advanced Encryption Standard)

## Overview

AES is a symmetric block cipher. Selected by NIST in 2001 (Rijndael algorithm).
Block size: 128 bits. Key sizes: 128, 192, or 256 bits.

## Structure (Substitution-Permutation Network)

Each round applies 4 transformations:
1. **SubBytes** — non-linear S-box substitution (confusion)
2. **ShiftRows** — cyclically shift rows of the state matrix
3. **MixColumns** — matrix multiplication in GF(2^8) (diffusion)
4. **AddRoundKey** — XOR with round key

Number of rounds depends on key size:
- AES-128: 10 rounds
- AES-192: 12 rounds
- AES-256: 14 rounds

## Modes of Operation

| Mode | Stream? | Parallelizable? | Notes |
|------|---------|-----------------|-------|
| ECB  | No      | Yes             | Never use — leaks patterns |
| CBC  | No      | Decrypt only    | Needs IV, sequential encrypt |
| CTR  | Yes     | Yes             | Turns block cipher into stream |
| GCM  | Yes     | Yes             | CTR + authentication (AEAD) |

## AES-GCM

Authenticated Encryption with Associated Data (AEAD).
Provides both confidentiality and integrity. Used in TLS 1.3.

```
ciphertext, tag = AES-GCM(key, nonce, plaintext, aad)
```

- Nonce must NEVER be reused with the same key
- 96-bit nonce is standard (allows 2^32 messages per key)

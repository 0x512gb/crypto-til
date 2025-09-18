# HKDF (HMAC-based Key Derivation Function)

RFC 5869. Used when you already have good key material but need to
derive multiple keys from it.

## Two Steps

### 1. Extract
```
PRK = HMAC-Hash(salt, IKM)
```
Takes input keying material (IKM) and produces a pseudorandom key (PRK).
The salt is optional but recommended.

### 2. Expand
```
OKM = T(1) || T(2) || ... || T(N)
T(i) = HMAC-Hash(PRK, T(i-1) || info || i)
```
Expands PRK into output keying material of desired length.
`info` provides context separation (e.g., "encryption key", "mac key").

## When to Use

- HKDF: Input is already high-entropy (DH shared secret, random key)
- PBKDF2/scrypt: Input is low-entropy (passwords)

## In Practice

- TLS 1.3 uses HKDF for all key derivation
- Signal Protocol uses HKDF
- BIP-32 uses HMAC-SHA512 directly (similar to HKDF-Extract)

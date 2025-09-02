# RSA

## Key Generation

1. Choose two large primes p, q
2. Compute n = p * q (modulus)
3. Compute phi(n) = (p-1)(q-1) — Euler's totient
4. Choose e such that gcd(e, phi(n)) = 1 (commonly e = 65537)
5. Compute d = e^(-1) mod phi(n) — private exponent

Public key: (n, e)
Private key: (n, d)

## Operations

```
Encrypt: c = m^e mod n
Decrypt: m = c^d mod n
Sign:    s = m^d mod n
Verify:  m = s^e mod n
```

## Security

Based on the difficulty of factoring large integers.
Current recommendation: 2048-bit keys minimum (3072+ preferred).

## Why NOT Used in Bitcoin/Ethereum

- Large key sizes (256 bytes vs 32 bytes for ECC)
- Slower operations
- ECC provides equivalent security with much smaller keys
- RSA-2048 ~ ECC-224 in security level

## Textbook RSA is Insecure

Must use padding schemes:
- **OAEP** for encryption (PKCS#1 v2)
- **PSS** for signatures (PKCS#1 v2.1)

Without padding, RSA is malleable and deterministic.

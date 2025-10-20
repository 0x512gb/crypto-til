# ECDSA (Elliptic Curve Digital Signature Algorithm)

## Key Generation

1. Private key: d (random integer in [1, n-1])
2. Public key: Q = d * G

## Signing

To sign message m with private key d:

1. e = HASH(m), take leftmost n bits
2. Choose random k in [1, n-1] (CRITICAL: must be truly random)
3. (x1, y1) = k * G
4. r = x1 mod n (if r == 0, go to step 2)
5. s = k^(-1) * (e + r*d) mod n (if s == 0, go to step 2)
6. Signature is (r, s)

## Verification

Given message m, signature (r, s), public key Q:

1. e = HASH(m)
2. u1 = e * s^(-1) mod n
3. u2 = r * s^(-1) mod n
4. (x1, y1) = u1*G + u2*Q
5. Valid if r == x1 mod n

## The Nonce Problem

If k is reused for two different messages, the private key can be recovered:

```
s1 = k^(-1)(e1 + r*d)
s2 = k^(-1)(e2 + r*d)
s1 - s2 = k^(-1)(e1 - e2)
k = (e1 - e2) / (s1 - s2)
d = (s1*k - e1) / r
```

This happened in the Sony PS3 hack (reused k) and an Android Bitcoin wallet bug.

Solution: RFC 6979 — deterministic nonce derived from private key + message.

## Malleability

Given (r, s), (r, n-s) is also a valid signature.
Bitcoin fixed this with BIP-62 / BIP-66 (require low-s values).

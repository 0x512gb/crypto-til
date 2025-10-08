# secp256k1

The elliptic curve used by Bitcoin and Ethereum.

## Parameters

```
Equation: y^2 = x^3 + 7  (a=0, b=7)
p = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEFFFFFC2F
    (2^256 - 2^32 - 977)
n = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141
    (order of the generator point)
G = (0x79BE667EF9DCBBAC55A06295CE870B07029BFCDB2DCE28D959F2815B16F81798,
     0x483ADA7726A3C4655DA4FBFC0E1108A8FD17B448A68554199C47D08FFB10D4B8)
```

## Why Satoshi Chose It

- Not a NIST curve (no suspicion of backdoors)
- Special structure allows faster computation
  - a=0 simplifies point operations
  - p has special form allowing fast modular reduction (pseudo-Mersenne)
- Efficiently computable endomorphism (GLV method)

## Private Key → Public Key

```
private_key = random 256-bit integer in [1, n-1]
public_key = private_key * G  (point on curve)
```

Public key is a point (x, y) — 64 bytes uncompressed, 33 bytes compressed.

## Compressed vs Uncompressed

- Uncompressed: 04 || x || y (65 bytes)
- Compressed: (02 or 03) || x (33 bytes)
  - Prefix 02 if y is even, 03 if y is odd
  - y can be recovered from x using the curve equation

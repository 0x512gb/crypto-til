# Elliptic Curve Cryptography — Basics

## What is an Elliptic Curve?

Equation: y^2 = x^3 + ax + b (Weierstrass form)

The curve must be non-singular (discriminant 4a^3 + 27b^2 != 0).

In crypto, we work over finite fields GF(p) where p is a large prime.

## Group Law

Points on the curve form a group under "addition":

1. **Point Addition** (P + Q):
   - Draw a line through P and Q
   - It intersects the curve at a third point R
   - Reflect R over x-axis to get P + Q

2. **Point Doubling** (P + P):
   - Draw the tangent at P
   - It intersects at R, reflect to get 2P

3. **Identity**: Point at infinity O (neutral element)

## Scalar Multiplication

k * P = P + P + ... + P (k times)

This is the core operation:
- Easy to compute: k * P (double-and-add algorithm, O(log k))
- Hard to reverse: Given P and Q = kP, find k (ECDLP)

## Why ECC?

| Security Level | RSA key | ECC key |
|----------------|---------|---------|
| 128 bits       | 3072    | 256     |
| 192 bits       | 7680    | 384     |
| 256 bits       | 15360   | 512     |

ECC provides the same security with much smaller keys.

## Finite Field Arithmetic

Over GF(p), all operations are mod p:
- Addition: (x1 + x2) mod p
- Multiplication: (x1 * x2) mod p
- Inverse: Extended Euclidean Algorithm

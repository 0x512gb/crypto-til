# Diffie-Hellman Key Exchange

## The Problem

How can two parties agree on a shared secret over an insecure channel?

## Protocol (Classical DH)

1. Agree on public parameters: prime p, generator g
2. Alice picks secret a, sends A = g^a mod p
3. Bob picks secret b, sends B = g^b mod p
4. Alice computes: s = B^a mod p = g^(ab) mod p
5. Bob computes: s = A^b mod p = g^(ab) mod p

Both arrive at the same shared secret s.

## Security

Based on the Discrete Logarithm Problem (DLP):
Given g, p, and g^a mod p, it's hard to find a.

## ECDH (Elliptic Curve DH)

Same concept but on elliptic curves:
- Alice picks secret a, publishes A = a*G (point multiplication)
- Bob picks secret b, publishes B = b*G
- Shared secret: a*B = b*A = ab*G

Much more efficient than classical DH.

## Limitations

- Vulnerable to man-in-the-middle attacks (need authentication)
- No forward secrecy in static DH (use ephemeral keys)

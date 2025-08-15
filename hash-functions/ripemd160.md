# RIPEMD-160

## Why Bitcoin Uses It

Bitcoin addresses use `RIPEMD160(SHA256(pubkey))` — called Hash160.

RIPEMD-160 produces a 160-bit digest (20 bytes = 40 hex chars).
Shorter than SHA-256, which saves space in transaction outputs.

## Design

- Developed by academic researchers in Europe (not NSA like SHA)
- Two parallel computation paths that are combined at the end
- 80 rounds (5 groups of 16)
- Uses different message word ordering in each group

## Hash160 in Bitcoin

```
Hash160(data) = RIPEMD160(SHA256(data))
```

Using two different hash functions provides defense in depth:
if one is broken, the other still provides security.

## Security

- 160-bit output means 2^80 birthday attack complexity
- Considered sufficient for address derivation (not used for PoW)
- Some concerns about aging, but no practical attacks known

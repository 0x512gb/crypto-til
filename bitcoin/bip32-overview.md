# BIP-32: Hierarchical Deterministic Wallets

## The Problem

Managing many key pairs is hard. Users need separate addresses
for privacy, but backing up many private keys is impractical.

## Solution: HD Wallets

Derive an entire tree of key pairs from a single seed.

```
Seed (128-512 bits)
  |
  v
Master Key (m)
  |
  ├── m/0  (account 0)
  │   ├── m/0/0  (external chain)
  │   │   ├── m/0/0/0  (address 0)
  │   │   ├── m/0/0/1  (address 1)
  │   │   └── ...
  │   └── m/0/1  (internal/change chain)
  │       └── ...
  └── m/1  (account 1)
      └── ...
```

## Key Derivation

### Normal (non-hardened) child: index 0 to 2^31-1
```
Child = HMAC-SHA512(parent_chaincode, parent_pubkey || index)
```
Can derive child public keys from parent public key alone.
Useful for watch-only wallets.

### Hardened child: index 2^31 to 2^32-1 (denoted with ')
```
Child = HMAC-SHA512(parent_chaincode, 0x00 || parent_privkey || index)
```
Requires parent private key. More secure — leaked child key
can't compromise parent.

## Extended Keys

Each node has:
- Key (private or public, 32 or 33 bytes)
- Chain code (32 bytes) — entropy for child derivation

Together: "extended key" (xprv / xpub)

## Security Consideration

If an attacker gets a non-hardened child private key AND the parent
chain code, they can derive the parent private key. Always use
hardened derivation for account-level keys.

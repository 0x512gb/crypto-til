# SegWit (Segregated Witness) — BIP-141

## The Problem

1. **Transaction malleability**: Signatures could be modified without
   invalidating the transaction, changing the txid
2. **Block size limit**: 1 MB blocks limiting throughput

## Solution

Move signature data (witness) to a separate structure:
- Witness data is not included in txid calculation
- Introduces "block weight" (max 4 million weight units)
- Effectively increases block capacity to ~2.3 MB

## Benefit: Fixing Malleability

Old: txid = hash(entire_tx including signatures)
New: txid = hash(tx without witness data)

This makes txids immutable, enabling:
- Lightning Network (requires reliable txids)
- More complex smart contracts

## Address Types

| Type | Prefix | Example |
|------|--------|---------|
| P2WPKH | bc1q... | Native SegWit (most common) |
| P2WSH | bc1q... | Native SegWit script |
| P2SH-P2WPKH | 3... | Wrapped SegWit (compatibility) |

## Adoption

- Activated August 2017 (block 481,824)
- ~80% of transactions now use SegWit

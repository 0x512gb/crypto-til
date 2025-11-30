# BIP-39: Mnemonic Code Words

## Overview

Human-readable backup for wallet seeds. Instead of backing up a
256-bit hex string, users write down 12 or 24 English words.

## Generation

1. Generate entropy (128-256 bits)
2. SHA-256 hash the entropy
3. Append first ENT/32 bits of hash as checksum
4. Split into 11-bit groups
5. Map each group to a word from the 2048-word list

| Entropy | Checksum | Total bits | Words |
|---------|----------|------------|-------|
| 128     | 4        | 132        | 12    |
| 160     | 5        | 165        | 15    |
| 192     | 6        | 198        | 18    |
| 224     | 7        | 231        | 21    |
| 256     | 8        | 264        | 24    |

## Mnemonic to Seed

```
seed = PBKDF2(mnemonic_words, "mnemonic" + passphrase, 2048, 64)
```

- 2048 rounds of HMAC-SHA512
- The passphrase is optional (acts as a 25th word)
- Output: 512-bit seed for BIP-32

## Wordlist Properties

- 2048 words (11 bits each)
- First 4 letters are unique (for unambiguous entry)
- No similar-looking words
- Sorted alphabetically (for binary search)

## Important

The checksum means not all word combinations are valid.
If even one word is wrong, the checksum will fail.

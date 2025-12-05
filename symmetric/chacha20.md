# ChaCha20

## Overview

Stream cipher by Daniel Bernstein. An improvement over Salsa20.
Used with Poly1305 MAC as ChaCha20-Poly1305 (AEAD).

## Design (ARX — Add, Rotate, XOR)

Only uses three operations (no S-boxes like AES):
- 32-bit addition
- 32-bit bitwise rotation
- 32-bit XOR

This means:
- Constant-time by default (no table lookups)
- Fast in software (no need for AES-NI hardware)
- Simple implementation

## State Matrix (4x4 of 32-bit words)

```
"expa" "nd 3" "2-by" "te k"   <- constants
 key    key    key    key      <- 256-bit key
 key    key    key    key
 counter nonce  nonce  nonce   <- 32-bit counter + 96-bit nonce
```

20 rounds of quarter-round operations (column rounds + diagonal rounds).

## ChaCha20-Poly1305

- ChaCha20: encryption (stream cipher)
- Poly1305: authentication (MAC)
- Together: AEAD (like AES-GCM but without needing hardware acceleration)

## Used In

- TLS 1.3 (alternative to AES-GCM)
- WireGuard VPN
- Google Chrome (for connections to Google servers)
- SSH (openssh)
- Preferred on devices without AES hardware acceleration

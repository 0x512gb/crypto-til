# PBKDF2

## Purpose

Password-Based Key Derivation Function 2. Derives a cryptographic key from
a password. The key idea: make brute-force attacks slow.

## How It Works

```
DK = PBKDF2(PRF, Password, Salt, c, dkLen)
```

- PRF: Usually HMAC-SHA256 or HMAC-SHA512
- Salt: Random value (prevents rainbow table attacks)
- c: Iteration count (time cost)
- dkLen: Desired key length

## NIST Recommendations

- Minimum 10,000 iterations (NIST SP 800-132)
- OWASP recommends 600,000+ for PBKDF2-SHA256 (as of 2023)
- Salt should be at least 128 bits

## Used In

- BIP-39: Derives seed from mnemonic (2048 iterations of HMAC-SHA512)
- WPA2: Wi-Fi password hashing (4096 iterations)
- .NET: Rfc2898DeriveBytes

## Limitations

- Only CPU cost, no memory cost
- GPU/ASIC attacks are effective
- Modern alternatives: scrypt, Argon2

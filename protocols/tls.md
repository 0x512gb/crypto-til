# TLS (Transport Layer Security)

## TLS 1.3 Handshake (1-RTT)

```
Client                              Server
  |  ClientHello                      |
  |  + key_share                      |
  |  + supported_versions             |
  |  -------------------------------->|
  |                                   |
  |  ServerHello                      |
  |  + key_share                      |
  |  {EncryptedExtensions}            |
  |  {Certificate}                    |
  |  {CertificateVerify}             |
  |  {Finished}                       |
  |  <--------------------------------|
  |                                   |
  |  {Finished}                       |
  |  -------------------------------->|
  |                                   |
  |  [Application Data]              |
```

Only 1 round trip (vs 2 in TLS 1.2).

## Key Improvements in 1.3

- Removed: RSA key exchange, CBC mode, SHA-1, RC4, DES
- Only AEAD ciphers: AES-GCM, ChaCha20-Poly1305
- Only (EC)DHE key exchange (forward secrecy mandatory)
- 0-RTT resumption (optional, has replay risks)

## Cipher Suites (TLS 1.3)

Only 5 cipher suites:
- TLS_AES_128_GCM_SHA256
- TLS_AES_256_GCM_SHA384
- TLS_CHACHA20_POLY1305_SHA256
- TLS_AES_128_CCM_SHA256
- TLS_AES_128_CCM_8_SHA256

## Key Derivation

All keys derived using HKDF:
```
Early Secret -> Handshake Secret -> Master Secret
```

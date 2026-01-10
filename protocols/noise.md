# Noise Protocol Framework

## Overview

A framework for building crypto protocols, by Trevor Perrin (Signal).
Think of it as "build your own TLS" with formal security analysis.

## Core Concepts

### Handshake Patterns

Named like: `XX`, `IK`, `NK`, `KK`, etc.
Letters indicate what each party knows about the other's static key:
- N: No static key
- K: Key is Known to the other party
- X: Key is transmitted
- I: Key is transmitted Immediately

### Example: Noise_XX

Both parties transmit their static keys during the handshake.
Most flexible — neither side needs to know the other's key in advance.

```
-> e            (initiator sends ephemeral key)
<- e, ee, s, es (responder sends ephemeral + static, does DH)
-> s, se        (initiator sends static, does DH)
```

## Used In

- WireGuard VPN (Noise_IK)
- Lightning Network (Noise_XK)
- libp2p
- Matrix/Element (considering)

## vs TLS

| Property | TLS 1.3 | Noise |
|----------|---------|-------|
| Certificates | X.509 PKI | Raw public keys |
| Complexity | High | Low |
| Flexibility | One protocol | Framework |
| Identity hiding | Server only | Configurable |

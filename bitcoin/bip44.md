# BIP-44: Multi-Account Hierarchy

## Path Structure

```
m / purpose' / coin_type' / account' / change / address_index
```

All levels except the last two use hardened derivation (').

## Defined Levels

| Level | Value | Description |
|-------|-------|-------------|
| purpose | 44' | BIP-44 |
| coin_type | 0' = BTC, 60' = ETH | SLIP-44 registry |
| account | 0', 1', ... | User accounts |
| change | 0 = external, 1 = internal | Receiving vs change |
| address_index | 0, 1, 2, ... | Sequential addresses |

## Examples

```
m/44'/0'/0'/0/0   — Bitcoin, account 0, first receiving address
m/44'/0'/0'/1/0   — Bitcoin, account 0, first change address
m/44'/60'/0'/0/0  — Ethereum, account 0, first address
m/44'/60'/1'/0/0  — Ethereum, account 1, first address
```

## Account Discovery

Wallets scan accounts sequentially. If account N has no transactions
on its first 20 addresses, stop scanning (gap limit).

## Other Purpose Values

| BIP | Purpose | Description |
|-----|---------|-------------|
| 44  | 44'     | Standard |
| 49  | 49'     | P2SH-SegWit |
| 84  | 84'     | Native SegWit |
| 86  | 86'     | Taproot |

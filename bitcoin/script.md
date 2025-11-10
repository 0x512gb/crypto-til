# Bitcoin Script

## Overview

Bitcoin's scripting language. Stack-based, not Turing-complete (by design).
Every transaction output has a locking script (scriptPubKey),
and every input has an unlocking script (scriptSig).

## Execution

1. Concatenate: scriptSig || scriptPubKey
2. Execute left to right on a stack
3. If stack top is truthy at the end, transaction is valid

## Common Script Types

### P2PKH (Pay to Public Key Hash)
```
scriptPubKey: OP_DUP OP_HASH160 <pubKeyHash> OP_EQUALVERIFY OP_CHECKSIG
scriptSig:    <sig> <pubKey>
```

### P2SH (Pay to Script Hash)
```
scriptPubKey: OP_HASH160 <scriptHash> OP_EQUAL
scriptSig:    <sig1> <sig2> <redeemScript>
```

### P2WPKH (Pay to Witness Public Key Hash — SegWit)
```
scriptPubKey: OP_0 <20-byte-key-hash>
witness:      <sig> <pubKey>
```

## Key Opcodes

| Opcode | Description |
|--------|-------------|
| OP_DUP | Duplicate top stack item |
| OP_HASH160 | SHA256 then RIPEMD160 |
| OP_CHECKSIG | Verify signature |
| OP_CHECKMULTISIG | M-of-N multisig |
| OP_IF / OP_ELSE | Conditional execution |
| OP_CHECKLOCKTIMEVERIFY | Time locks |

## Limitations

- No loops (prevents infinite execution)
- Limited opcodes (safety over flexibility)
- Max script size: 10,000 bytes

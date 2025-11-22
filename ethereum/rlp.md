# RLP (Recursive Length Prefix)

## Overview

Ethereum's serialization format. Encodes arbitrarily nested arrays of
binary data. Used for transactions, blocks, state trie nodes.

## Encoding Rules

### Single byte
- [0x00, 0x7f]: encoded as itself

### Short string (0-55 bytes)
- 0x80 + length, then data
- Example: "dog" -> [0x83, 'd', 'o', 'g']

### Long string (>55 bytes)
- 0xb7 + length_of_length, then length, then data

### Short list (total payload 0-55 bytes)
- 0xc0 + total_payload_length, then encoded items

### Long list (>55 bytes payload)
- 0xf7 + length_of_total_length, then total length, then items

## Examples

```python
""            -> [0x80]
"a"           -> [0x61]              # single byte, 0x61 < 0x80
"dog"         -> [0x83, 0x64, 0x6f, 0x67]
["dog","cat"] -> [0xc8, 0x83, ...]   # list
[]            -> [0xc0]              # empty list
```

## Important Notes

- RLP only handles structure, not data types
- No schema — decoder must know expected types
- Being replaced by SSZ in Ethereum consensus layer

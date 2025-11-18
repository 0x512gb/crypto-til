# Ethereum ABI Encoding

## Function Selector

First 4 bytes of keccak256 of the function signature:

```
transfer(address,uint256)
keccak256("transfer(address,uint256)") = 0xa9059cbb...
selector = 0xa9059cbb
```

No spaces, no parameter names, use canonical types (uint256 not uint).

## Encoding Rules

### Static Types
Fixed size, encoded inline (32 bytes each):
- uint256, int256, address, bool, bytes32

```
transfer(0xAbC..., 100)
= 0xa9059cbb
  0000000000000000000000000AbC...   <- address (left-padded)
  0000000000000000000000000000...64  <- uint256 (100 = 0x64)
```

### Dynamic Types
Variable size: string, bytes, arrays

Encoded as offset (pointer) + data:
```
offset (32 bytes) -> length (32 bytes) + data (padded to 32 bytes)
```

## abi.encodePacked

Tightly packed, no padding:
```solidity
abi.encode(uint8(1), uint8(2))       // 64 bytes (padded)
abi.encodePacked(uint8(1), uint8(2)) // 2 bytes (packed)
```

Warning: `encodePacked` with multiple dynamic types can cause collisions.

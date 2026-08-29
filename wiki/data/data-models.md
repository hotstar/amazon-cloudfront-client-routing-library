---
title: Data Models
last_reviewed: 2026-08-29
tags: [data, models, schemas]
folder: data
sources:
  - code:src/client_routing_label.rs
  - code:src/ip.rs
  - code:src/errors.rs
agent_routing:
  code_change_relevance: conditional
  task_intents: [api-contract-change]
  applies_to_paths:
    - src/client_routing_label.rs
    - src/ip.rs
  applies_to_symbols: [DecodedClientRoutingLabel, EncodableData, ClientSubnetEncodingData, DecodeLengthError]
---

# Data Models

## `EncodableData`

Represents a single chunk of bit-level data to be encoded or decoded in the client routing label.

| Field | Type | Description |
| --- | --- | --- |
| `value` | `u64` | The actual data value |
| `num_bits` | `u8` | How many bits to encode/decode |

## `ClientRoutingLabel`

The main label structure containing 5 `EncodableData` fields plus an encoding system:

| Index | Field | num_bits | Purpose |
| --- | --- | --- | --- |
| 0 | SDK version | 10 | Client SDK version (currently 1) |
| 1 | Is IPv6 | 1 | Whether the client IP is IPv6 (0 or 1) |
| 2 | Client subnet | 64 | Encoded client subnet (8 bytes) |
| 3 | Subnet mask | 6 | Subnet mask in bits (max 64) |
| 4 | CGID | 64 | Hashed content group ID |

Total bits: 145 (encoded as 29 Base32 characters, because `ceil(145/5) = 29`).

## `DecodedClientRoutingLabel`

The decoded form of a client routing label:

| Field | Type | Description |
| --- | --- | --- |
| `client_sdk_version` | `u16` | SDK version from the label |
| `is_ipv6` | `bool` | Whether the client IP is IPv6 |
| `client_subnet` | `[u8; 8]` | Client subnet as 8 bytes (big-endian) |
| `subnet_mask` | `u8` | Subnet mask in bits |
| `cgid` | `u64` | Decoded content group ID hash |

## `ClientSubnetEncodingData`

Intermediate data for encoding a parsed client IP:

| Field | Type | Description |
| --- | --- | --- |
| `client_subnet` | `u64` | Formatted subnet data |
| `subnet_mask` | `u64` | Subnet mask (24 for IPv4, 48 for IPv6) |
| `is_ipv6` | `u64` | 0 for IPv4, 1 for IPv6 |

## `DecodeLengthError`

Error type for invalid label lengths:

| Field | Type | Description |
| --- | --- | --- |
| `num_chars` | `usize` | Number of characters in the passed label |
| `expected_num_chars` | `usize` | Expected number of characters |

## Source References

- `code:src/client_routing_label.rs` — contributed all data model struct definitions.
- `code:src/ip.rs` — contributed `ClientSubnetEncodingData`.
- `code:src/errors.rs` — contributed `DecodeLengthError`.

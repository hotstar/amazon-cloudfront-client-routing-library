---
title: Public API
last_reviewed: 2026-08-29
tags: [api, public, contract]
folder: api
sources:
  - code:src/lib.rs
  - code:src/client_routing_label.rs
  - code:src/errors.rs
agent_routing:
  code_change_relevance: conditional
  task_intents: [api-contract-change]
  applies_to_paths:
    - src/lib.rs
    - src/client_routing_label.rs
    - src/errors.rs
  applies_to_symbols: [encode_request_data, decode_request_data, DecodedClientRoutingLabel, DecodeLengthError, EncodableData]
---

# Public API

The library provides two primary public functions and several public types.

## Functions

### `encode_request_data`

Takes a client IP address, content group ID, and FQDN. Parses the IP, hashes the CGID, constructs a ClientRoutingLabel, and returns the encoded label prepended as a subdomain to the FQDN.

**Example:**

```rust
let encoded = amazon_cloudfront_client_routing_lib::encode_request_data(
    "1.2.3.4", "", "example.com"
);
// Result: "abacaqdaaaaaaaamaaaaaaaaaaaaa.example.com"
```

### `decode_request_data`

Takes a domain string, extracts the first DNS label, decodes it, and returns a `DecodedClientRoutingLabel` or a `DecodeLengthError`.

**Example:**

```rust
let decoded = amazon_cloudfront_client_routing_lib::decode_request_data(
    "abacaqdaaaaaaaamaaaaaaaaaaaaa.example.com"
).unwrap();
// DecodedClientRoutingLabel {
//     client_sdk_version: 1,
//     is_ipv6: false,
//     client_subnet: [1, 2, 3, 0, 0, 0, 0, 0],
//     subnet_mask: 24,
//     cgid: 0,
// }
```

## Public types

### `DecodedClientRoutingLabel`

Struct with fields: `client_sdk_version: u16`, `is_ipv6: bool`, `client_subnet: [u8; 8]`, `subnet_mask: u8`, `cgid: u64`.

### `DecodeLengthError`

Error struct with fields: `num_chars: usize`, `expected_num_chars: usize`. Implements `Display`, `Debug`, and `std::error::Error`.

### `EncodableData`

Struct for encoding/decoding bit-level data with fields `value: u64` and `num_bits: u8`. Provides `get_next_bits_to_encode`, `has_bits_for_char`, and `add_bits` methods.

### `ClientRoutingLabel`

Struct containing `encodable_data: [EncodableData; 5]` and `encoding_system: Base32`. Provides `set_data`, `encode`, `decode`, and `get_total_num_bits` methods.

## Public modules

- `amazon_cloudfront_client_routing_lib::client_routing_label` — contains `ClientRoutingLabel`, `DecodedClientRoutingLabel`, `EncodableData`
- `amazon_cloudfront_client_routing_lib::encode_decode` — contains `Base32`
- `amazon_cloudfront_client_routing_lib::errors` — contains `DecodeLengthError`
- `amazon_cloudfront_client_routing_lib::hash` — contains `hash_cgid`
- `amazon_cloudfront_client_routing_lib::ip` — contains `parse_client_ip`, `ClientSubnetEncodingData`

## Source References

- `code:src/lib.rs` — contributed public function signatures and doc examples.
- `code:src/client_routing_label.rs` — contributed public data structures.
- `code:src/errors.rs` — contributed error types.

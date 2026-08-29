---
title: Data Flow
last_reviewed: 2026-08-29
tags: [data, flow, encoding, decoding]
folder: data
sources:
  - code:src/lib.rs
  - code:src/client_routing_label.rs
  - code:src/encode_decode.rs
  - code:src/hash.rs
  - code:src/ip.rs
agent_routing:
  code_change_relevance: skip
  task_intents: []
  applies_to_paths: []
  applies_to_symbols: []
---

# Data Flow

## Encoding flow

```
client_ip (string) ──> ip::parse_client_ip() ──> ClientSubnetEncodingData
                                                       │
content_group_id ──> hash::hash_cgid() ──> u64 ───────┤
                                                       │
                                                       v
                                              ClientRoutingLabel::default()
                                                       │
                                              label.set_data(csed, cgid_hash)
                                                       │
                                              label.encode()
                                                       │
                                              Base32::encode() ════════════════> encoded string
                                                       │
                                              format!("{}.{}", encoded, fqdn) ──> final string
```

1. Parse `client_ip` into `ClientSubnetEncodingData` (determines IPv4/IPv6, computes subnet)
2. Hash `content_group_id` into a 64-bit integer using xxHash (returns 0 for empty string)
3. Create default `ClientRoutingLabel` with SDK version = 1 and all other fields = 0
4. Set the client subnet and CGID data into the label
5. Encode via Base32 (lowercase RFC 4648, 5 bits per character)
6. Prepend the encoded label as a subdomain to the FQDN

## Decoding flow

```
domain (string) ──> split on "." ──> first label ──> to lowercase bytes
                                                       │
                                              ClientRoutingLabel::default()
                                                       │
                                              Base32::is_valid_client_routing_label()
                                                       │
                                              (valid?) ════ no ═══> DecodeLengthError
                                                       │
                                                      yes
                                                       │
                                              Base32::decode()
                                                       │
                                              DecodedClientRoutingLabel
```

1. Extract the first DNS label from the domain
2. Convert to lowercase ASCII bytes
3. Validate the label length matches the expected number of Base32 characters
4. Decode via Base32 into the 5 `EncodableData` fields
5. Construct and return a `DecodedClientRoutingLabel`

## Source References

- `code:src/lib.rs` — contributed encoding and decoding pipeline.
- `code:src/client_routing_label.rs` — contributed data setting and label encode/decode.
- `code:src/encode_decode.rs` — contributed Base32 encode/decode/validation.
- `code:src/hash.rs` — contributed CGID hashing.
- `code:src/ip.rs` — contributed IP parsing.

---
title: Entry Points
last_reviewed: 2026-08-29
tags: [architecture, entry-points, api]
folder: architecture
sources:
  - code:src/lib.rs
agent_routing:
  code_change_relevance: conditional
  task_intents: [api-contract-change]
  applies_to_paths:
    - src/lib.rs
  applies_to_symbols: [encode_request_data, decode_request_data]
---

# Entry Points

The library exposes two public functions:

## `encode_request_data`

```rust
pub fn encode_request_data(client_ip: &str, content_group_id: &str, fqdn: &str) -> String
```

Encodes client routing data and returns the FQDN with the encoded label prepended as a subdomain.

**Parameters:**
- `client_ip` — IP address string (IPv4 or IPv6)
- `content_group_id` — content group identifier (set aside for future use; pass empty string)
- `fqdn` — fully qualified domain name

**Returns:** `"{encoded_label}.{fqdn}"`

## `decode_request_data`

```rust
pub fn decode_request_data(domain: &str) -> Result<DecodedClientRoutingLabel, DecodeLengthError>
```

Decodes a client routing label from a domain string.

**Parameters:**
- `domain` — FQDN or just the client routing label

**Returns:**
- `Ok(DecodedClientRoutingLabel)` — decoded label data
- `Err(DecodeLengthError)` — if the label has an invalid length

## Source References

- `code:src/lib.rs` — contributed public API functions with doc examples.

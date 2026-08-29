---
title: Known tradeoffs and rejected alternatives
last_reviewed: 2026-08-29
tags: [readiness-placeholder, tradeoffs-rejected-alternatives]
folder: decisions
sources:
  - code:src/encode_decode.rs
  - code:src/ip.rs
agent_routing:
  code_change_relevance: conditional
  task_intents: [architecture-change]
  applies_to_paths:
    - src/**
  applies_to_symbols: []
---

# Known tradeoffs and rejected alternatives

> Readiness page: generated from repo evidence for `tradeoffs-rejected-alternatives` and still needs human review.

## Identified design decisions from code

### Encoding
- Base32 encoding is used (lowercase RFC 4648 variant) rather than Base64 or other schemes, likely for DNS label compatibility.
- Maximum DNS label size is enforced at 63 characters per DNS standards.
- Extra bits in values beyond `num_bits` are silently masked (only least significant bits retained).

### Error handling
- Invalid characters in decoded labels are treated as 'a' (value 0) instead of returning an error. This is a deliberate efficiency choice documented in the code comments.
- Decode length validation happens before any data extraction.

### IP parsing
- IPv4 subnets use /24 mask; IPv6 subnets use /48 mask.
- Invalid IPs return all-zero data instead of propagating an error.

## Source References

- `code:src/encode_decode.rs` — contributed Base32 encoding choice and invalid character handling.
- `code:src/ip.rs` — contributed subnet mask sizes and invalid IP fallback behavior.

## Suggested Content

- Add ADRs or design documents explaining the choice of xxHash over other hash functions.
- Add rationale for the bit layout of the client routing label.
- Add discussion of DNS label size constraints and tradeoffs.

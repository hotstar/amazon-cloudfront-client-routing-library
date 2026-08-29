---
title: Domain Concepts
last_reviewed: 2026-08-29
tags: [domains, concepts, glossary]
folder: domains
sources:
  - code:src/lib.rs
  - code:src/client_routing_label.rs
  - code:src/encode_decode.rs
  - code:src/ip.rs
  - code:src/hash.rs
agent_routing:
  code_change_relevance: conditional
  task_intents: [domain-behavior-change]
  applies_to_paths:
    - src/**
  applies_to_symbols: []
---

# Domain Concepts

## Client Routing

A CloudFront feature that uses client subnet information encoded in a DNS label to route traffic to CloudFront Points of Presence (POPs) with greater precision.

## Client Routing Label

A specially formatted DNS label that encodes:
- Client SDK version (for backward compatibility)
- Whether the client IP is IPv4 or IPv6
- The client subnet (first 24 bits of IPv4 / first 48 bits of IPv6)
- Subnet mask
- Content group ID hash

The label is Base32-encoded (lowercase RFC 4648 variant) and prepended as a subdomain to the FQDN.

## Encodable Data

A unit of bit-level data consisting of a `value` and `num_bits`. Used for encoding and decoding bit fields within the client routing label.

## Base32

A base-32 encoding scheme using the lowercase RFC 4648 alphabet (`abcdefghijklmnopqrstuvwxyz234567`). Each character encodes 5 bits of data. The maximum DNS label size is 63 characters.

## CGID (Content Group ID)

A content group identifier that is hashed into a 64-bit number using xxHash. Currently set aside for future use; must be passed as an empty string.

## Subnet Mask

- IPv4: /24 (first 3 octets)
- IPv6: /48 (first 6 hextets)

## DecodeLengthError

An error returned when a client routing label has an unexpected length and cannot be decoded.

## Source References

- `code:src/lib.rs` — contributed public API concepts.
- `code:src/client_routing_label.rs` — contributed label and encodable data concepts.
- `code:src/encode_decode.rs` — contributed Base32 encoding concepts.
- `code:src/ip.rs` — contributed IP address concepts.
- `code:src/hash.rs` — contributed hashing concepts.

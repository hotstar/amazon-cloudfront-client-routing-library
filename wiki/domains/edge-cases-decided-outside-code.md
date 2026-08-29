---
title: Edge cases decided outside code
last_reviewed: 2026-08-29
tags: [readiness-placeholder, external-edge-cases]
folder: domains
sources:
  - repo-doc:README.md
  - code:src/lib.rs
  - code:src/hash.rs
  - code:src/ip.rs
agent_routing:
  code_change_relevance: conditional
  task_intents: [domain-behavior-change]
  applies_to_paths:
    - src/**
  applies_to_symbols: []
---

# Edge cases decided outside code

> Readiness page: generated from repo evidence for `external-edge-cases` and still needs human review.

## Known edge cases from code

- The `content_group_id` (CGID) parameter is set aside for future use and must be set to an empty string for now. This is a product decision reflected in the code.
- Empty CGID returns hash 0 instead of calculating xxHash on an empty string.
- Invalid IP addresses (`1.2.a`, `1.2`) result in all-zero client subnet data with mask 0 and is_ipv6=0.
- Invalid characters in DNS labels are treated as 'a' for efficiency rather than rejecting the entire label.
- The decode function only looks at the first DNS label (split by `.`); if the label is not first, decoding returns an error.

## Business rules

- The Client Routing feature requires Route53 and certificate updates as prerequisites (documented in the README as external prerequisites).
- The `client_sdk_version` field is set to `1` and tracks the label format version for backward compatibility.

## Source References

- `repo-doc:README.md` — contributed feature prerequisites and CGID usage guidance.
- `code:src/lib.rs` — contributed edge case handling for invalid IPs and empty CGIDs.
- `code:src/hash.rs` — contributed empty CGID handling returning 0.
- `code:src/ip.rs` — contributed invalid IP parsing returning all zeros.

## Suggested Content

- Add product decisions about CGID future use.
- Add reasoning behind treating invalid chars as 'a'.
- Add any AWS service-level contracts for the Client Routing feature.

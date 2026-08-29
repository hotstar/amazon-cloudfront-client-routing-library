---
title: Dependencies
last_reviewed: 2026-08-29
tags: [architecture, dependencies, external]
folder: architecture
sources:
  - code:Cargo.toml
agent_routing:
  code_change_relevance: skip
  task_intents: []
  applies_to_paths:
    - Cargo.toml
  applies_to_symbols: []
---

# Dependencies

## External dependency

| Crate | Version | Purpose |
| --- | --- | --- |
| `twox-hash` | 1.6.3 | xxHash 64-bit hash implementation, used to hash the content group ID (CGID) into a 64-bit number |

The `twox-hash` crate provides the `XxHash64` hasher used in `src/hash.rs` to compute a deterministic 64-bit hash of the CGID string. When the CGID is empty, hashing is skipped and 0 is returned directly (no xxHash computation on empty string).

## Standard library

The library also uses the Rust standard library `std::net` module for IP address parsing (`IpAddr`, `Ipv4Addr`, `Ipv6Addr`).

## Build dependencies

No build dependencies (no `build.rs`). No test-only dependencies.

## Source References

- `code:Cargo.toml` — contributed dependency list and version.
- `code:src/hash.rs` — contributed xxHash usage.
- `code:src/ip.rs` — contributed std::net usage.

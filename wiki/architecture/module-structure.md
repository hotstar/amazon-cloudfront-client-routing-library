---
title: Module Structure
last_reviewed: 2026-08-29
tags: [architecture, modules, structure]
folder: architecture
sources:
  - code:src/lib.rs
  - code:Cargo.toml
agent_routing:
  code_change_relevance: conditional
  task_intents: [architecture-change]
  applies_to_paths:
    - src/**
  applies_to_symbols: [ClientRoutingLabel, EncodableData, DecodedClientRoutingLabel]
---

# Module Structure

The library is organized into six source modules plus a tests directory.

## Crate type

The crate produces both a Rust library (`lib`) and a C-compatible dynamic library (`cdylib`), making it usable from other Rust crates and from C/C++/FFI callers.

## Module dependency graph

```
lib.rs (public API)
  ├── client_routing_label.rs ──┬── bitwise.rs
  │                             └── encode_decode.rs
  ├── encode_decode.rs ─────────┼── bitwise.rs
  ├── errors.rs
  ├── hash.rs
  └── ip.rs
```

## Module responsibilities

| Module | Responsibility | Dependencies |
| --- | --- | --- |
| `lib.rs` | Public entry points (`encode_request_data`, `decode_request_data`) orchestrate the encoding/decoding pipeline | `client_routing_label`, `errors`, `hash`, `ip` |
| `client_routing_label.rs` | Core data structures for label encoding/decoding: `ClientRoutingLabel`, `DecodedClientRoutingLabel`, `EncodableData` | `bitwise`, `encode_decode`, `errors`, `ip` |
| `encode_decode.rs` | Base32 encoding and decoding implementation (lowercase RFC 4648) | `bitwise`, `errors`, `client_routing_label` (via `EncodableData`) |
| `errors.rs` | Error types for decode validation | std library only |
| `hash.rs` | CGID hashing via xxHash (`twox-hash` crate) | `twox-hash` (external) |
| `ip.rs` | IPv4/IPv6 address parsing and subnet encoding | std library (`std::net`) |
| `bitwise.rs` | Bit mask generation utility | none |

## Source References

- `code:src/lib.rs` — contributed module declarations and public API wiring.
- `code:Cargo.toml` — contributed crate configuration.

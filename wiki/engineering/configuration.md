---
title: Configuration
last_reviewed: 2026-08-29
tags: [engineering, configuration, env-vars]
folder: engineering
sources:
  - code:Cargo.toml
  - code:src/client_routing_label.rs
agent_routing:
  code_change_relevance: skip
  task_intents: []
  applies_to_paths: []
  applies_to_symbols: []
---

# Configuration

## Environment variables

This library has no environment variables. It is a pure computation library with no runtime configuration.

## Constants

The following compile-time constants are defined:

| Constant | Value | Location |
| --- | --- | --- |
| `CLIENT_ROUTING_LABEL_VERSION` | 1 | `src/client_routing_label.rs` |
| `BASE32_ALPHABET` | `abcdefghijklmnopqrstuvwxyz234567` | `src/encode_decode.rs` |
| `BASE32_NUM_BITS_IN_CHAR` | 5 | `src/encode_decode.rs` |
| `MAX_DNS_LABEL_SIZE` | 63 | `src/encode_decode.rs` |

## Feature flags

No Cargo feature flags are defined. The library is built with default features.

## Source References

- `code:Cargo.toml` — confirmed no feature flags.
- `code:src/client_routing_label.rs` — contributed version constant.
- `code:src/encode_decode.rs` — contributed encoding constants.

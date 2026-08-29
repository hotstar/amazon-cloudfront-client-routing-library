---
title: Build, Test, Deploy
last_reviewed: 2026-08-29
tags: [engineering, build, test, deploy, ci]
folder: engineering
sources:
  - code:Cargo.toml
  - code:.github/workflows/ci.yml
agent_routing:
  code_change_relevance: conditional
  task_intents: [repo-onboarding]
  applies_to_paths:
    - Cargo.toml
    - .github/workflows/ci.yml
  applies_to_symbols: []
---

# Build, Test, Deploy

## Build

```bash
cargo build            # debug build
cargo build --release  # release build with optimizations
```

The crate produces a Rust library (`lib`) and a C-compatible dynamic library (`cdylib`).

## Test

```bash
cargo test             # run all unit and integration tests
```

### Unit tests

Located as `#[cfg(test)]` modules within source files:
- `src/encode_decode.rs` — tests for Base32 encode/decode
- `src/errors.rs` — tests for error formatting
- `src/hash.rs` — tests for CGID hashing
- `src/ip.rs` — tests for IP parsing

### Integration tests

Located in `tests/`:
- `tests/encode.rs` — integration tests for `encode_request_data`
- `tests/decode.rs` — integration tests for `decode_request_data`

## CI

The project uses GitHub Actions (`.github/workflows/ci.yml`) for continuous integration.

## Deploy

This is an open-source library published on crates.io. Deployment refers to publishing new versions of the crate.

## Source References

- `code:Cargo.toml` — contributed crate type and build configuration.
- `code:.github/workflows/ci.yml` — contributed CI workflow configuration.

---
title: How to generate hermetic server/build
last_reviewed: 2026-08-29
tags: [readiness-placeholder, hermetic-build]
folder: engineering
sources:
  - repo-doc:Cargo.toml
  - repo-doc:README.md
agent_routing:
  code_change_relevance: conditional
  task_intents: [repo-onboarding]
  applies_to_paths:
    - Cargo.toml
  applies_to_symbols: []
---

# How to generate hermetic server/build

> Readiness page: generated from repo evidence for `hermetic-build` and still needs human review.

## Build process

This is a Rust library crate. Standard Cargo build commands apply:

```bash
cargo build          # debug build
cargo build --release  # release build with optimizations
```

The crate type is `lib` and `cdylib` (produces both a Rust library and a C-compatible dynamic library).

## Build inputs

- Rust edition 2021
- Minimum Rust version 1.63
- Single dependency: `twox-hash = "1.6.3"` (xxHash implementation)
- No build script (`build.rs`)

## Artifacts

- `target/debug/libamazon_cloudfront_client_routing_lib.*` or equivalent
- `target/release/libamazon_cloudfront_client_routing_lib.*` or equivalent

## Source References

- `repo-doc:Cargo.toml` — contributed crate configuration, edition, Rust version, and crate type.
- `repo-doc:README.md` — contributed basic usage description.

## Suggested Content

- Add specific release commands and artifact locations.
- Add signing or checksum generation steps if applicable.
- Add CI/CD pipeline details for publishing to crates.io.

## Execution Verification Notes

- `cargo build`, `cargo build --release` are standard build commands.
- Command verification was skipped because the Rust toolchain (`cargo`) is not available in this environment.

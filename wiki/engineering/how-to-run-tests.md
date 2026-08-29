---
title: How to run tests
last_reviewed: 2026-08-29
tags: [readiness-placeholder, test-commands]
folder: engineering
sources:
  - repo-doc:README.md
  - repo-doc:Cargo.toml
  - code:tests/encode.rs
  - code:tests/decode.rs
agent_routing:
  code_change_relevance: conditional
  task_intents: [repo-onboarding]
  applies_to_paths:
    - tests/**
    - src/**
  applies_to_symbols: []
---

# How to run tests

> Readiness page: generated from repo evidence for `test-commands` and still needs human review.

## Test types

The project has two levels of tests:

1. **Unit tests**: Located as `#[cfg(test)]` modules in source files (`src/encode_decode.rs`, `src/errors.rs`, `src/hash.rs`, `src/ip.rs`). These test individual functions like encoding, decoding, error formatting, IP parsing, and CGID hashing.

2. **Integration tests**: Located in `tests/encode.rs` and `tests/decode.rs`. These test the public API functions `encode_request_data` and `decode_request_data`.

## Running tests

Run all tests (unit + integration):

```bash
cargo test
```

The project has no test dependencies beyond what Cargo provides. No test data, fixtures, or mocked services are needed.

## Test coverage

- Encoding: Tests cover various bit sizes, padding scenarios, empty data, and edge cases like values too large for their bit width.
- Decoding: Tests cover valid labels, labels with and without padding, labels too large or too small, empty labels, and data-already-has-value scenarios.
- IP parsing: Tests cover IPv4, IPv6, abbreviated IPv6, and invalid IP addresses.
- CGID hashing: Tests cover various CGID strings, similar strings returning different hashes, and empty strings returning 0.
- Error formatting: Tests cover error message formatting.
- Integration: Tests cover `encode_request_data` and `decode_request_data` with various inputs.

## Source References

- `code:tests/encode.rs` — contributed integration test for public encode API.
- `code:tests/decode.rs` — contributed integration test for public decode API.
- `code:src/encode_decode.rs` — contributed unit tests for Base32 encode/decode.
- `code:src/ip.rs` — contributed unit tests for IP parsing.
- `code:src/hash.rs` — contributed unit tests for CGID hashing.
- `code:src/errors.rs` — contributed unit tests for error formatting.

## Suggested Content

- Add CI configuration details for test execution.
- Add known failure modes or flaky tests.

## Execution Verification Notes

- `cargo test` is the standard testing command.
- Command verification was skipped because the Rust toolchain (`cargo`) is not available in this environment.

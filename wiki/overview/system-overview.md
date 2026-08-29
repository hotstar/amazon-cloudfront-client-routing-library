---
title: System Overview
last_reviewed: 2026-08-29
tags: [overview, cloudfront, client-routing, dns]
folder: overview
sources:
  - code:src/lib.rs
  - code:Cargo.toml
agent_routing:
  code_change_relevance: conditional
  task_intents: [repo-onboarding]
  applies_to_paths:
    - src/**
  applies_to_symbols: []
---

# System Overview

The Amazon CloudFront Client Routing Library is an open-source Rust library that provides functions to encode and decode DNS labels for Amazon CloudFront's Client Routing feature. This feature uses client subnet information encoded in a DNS label to route traffic to CloudFront Points of Presence (POPs) with greater precision.

## Purpose

This library enables applications using CloudFront Client Routing to:
- **Encode** client IP addresses, content group IDs, and FQDN into a specially formatted DNS label
- **Decode** such DNS labels to extract the original encoded data for verification

## Crate

- **Name**: `amazon-cloudfront-client-routing-lib` (Rust library name: `amazon_cloudfront_client_routing_lib`)
- **Repository**: https://github.com/aws/amazon-cloudfront-client-routing-library
- **License**: Apache-2.0
- **Rust edition**: 2021
- **Minimum Rust version**: 1.63

## Source layout

| Path | Purpose |
| --- | --- |
| `src/lib.rs` | Public API entry points: `encode_request_data` and `decode_request_data` |
| `src/client_routing_label.rs` | Label data structures: `ClientRoutingLabel`, `DecodedClientRoutingLabel`, `EncodableData` |
| `src/encode_decode.rs` | Base32 encoding/decoding implementation |
| `src/errors.rs` | Error types: `DecodeLengthError` |
| `src/hash.rs` | CGID hashing via xxHash |
| `src/ip.rs` | IP address parsing and subnet encoding |
| `src/bitwise.rs` | Bit mask utility functions |
| `tests/encode.rs` | Integration tests for encoding |
| `tests/decode.rs` | Integration tests for decoding |

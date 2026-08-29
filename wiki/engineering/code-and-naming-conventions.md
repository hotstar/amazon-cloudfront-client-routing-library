---
title: Code and naming conventions
last_reviewed: 2026-08-29
tags: [readiness-placeholder, code-and-naming-conventions]
folder: engineering
sources:
  - repo-doc:CONTRIBUTING.md
agent_routing:
  code_change_relevance: conditional
  task_intents: [repo-onboarding]
  applies_to_paths:
    - src/**
    - tests/**
  applies_to_symbols: []
---

# Code and naming conventions

> Readiness page: generated from repo evidence for `code-and-naming-conventions` and still needs human review.

## Coding conventions

- Rust edition 2021
- Code follows standard Rust naming conventions (snake_case for functions/variables, CamelCase for types)
- All source files carry the Amazon copyright header and SPDX license identifier
- Commit messages follow Conventional Commits guidance

## Naming conventions

- Module names: snake_case (e.g., `client_routing_label`, `encode_decode`)
- Struct names: CamelCase (e.g., `ClientRoutingLabel`, `DecodedClientRoutingLabel`, `DecodeLengthError`)
- Public function names: snake_case (e.g., `encode_request_data`, `decode_request_data`, `parse_client_ip`, `hash_cgid`)
- Constants: SCREAMING_SNAKE_CASE (e.g., `CLIENT_ROUTING_LABEL_VERSION`, `BASE32_ALPHABET`, `MAX_DNS_LABEL_SIZE`)

## Source References

- `repo-doc:CONTRIBUTING.md` — contributed contribution process and Conventional Commits guidance.

## Suggested Content

- Add specific code style preferences (e.g., rustfmt settings).
- Add naming convention for tests.
- Add any team-specific conventions beyond standard Rust practices.

---
title: Customer context
last_reviewed: 2026-08-29
tags: [readiness-placeholder, customer-context, agent-context]
folder: domains
sources:
  - repo-doc:README.md
agent_routing:
  code_change_relevance: conditional
  task_intents: [domain-behavior-change]
  applies_to_paths: []
  applies_to_symbols: []
---

# Customer context

> Readiness page: generated as a human-owned customer-context placeholder and still needs human review.

## Agent-critical customer context

This library is used by applications that integrate with Amazon CloudFront's Client Routing feature. The library encodes client subnet information into DNS labels so CloudFront can route traffic to the optimal Point of Presence (POP) for each client.

## Customer journeys

- CloudFront customers use this library to encode their client's IP address and content group ID into a DNS label, which is then prepended to their domain for more precise routing.
- Downstream systems decode these labels to extract the client subnet information and route requests accordingly.

## Callers and entry points

- Applications using CloudFront Client Routing feature
- Requires Route53 and certificate updates as prerequisites

## Customer segments and variants

- All CloudFront customers who need more precise client routing
- Supports both IPv4 and IPv6 client IP addresses

## Customer-visible contracts

- The public API provides two functions: `encode_request_data(client_ip, content_group_id, fqdn)` and `decode_request_data(domain)`
- The encoded label uses Base32 encoding with a lowercase RFC 4648 alphabet
- Invalid characters in labels are treated as 'a' for efficiency

## Business rules and edge cases

- The `content_group_id` parameter is reserved for future use and must be set to an empty string
- An empty CGID returns hash 0
- Invalid IP addresses result in all-zero subnet data
- Invalid labels return a `DecodeLengthError`

## Customer impact of change

- Changes to the encoding or decoding logic could affect DNS label format compatibility across different library versions
- The library is versioned and uses a `client_sdk_version` field in the label for backward compatibility
- Breaking changes to the label format could break client routing for existing deployments

## Source References

- `repo-doc:README.md` — contributed library purpose and API documentation.

## Suggested Content

- Add more details about actual integration patterns and known downstream consumers.
- Add version compatibility matrix.

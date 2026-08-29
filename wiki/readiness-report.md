# LLM-Wiki Readiness Report

Overall score: 40/100 - Not ready

## Summary

This is an open-source Rust library for CloudFront Client Routing DNS label encoding/decoding. The project has basic setup and usage documentation in README.md, standard Rust conventions, and inline code documentation. However, it lacks dedicated documentation for many readiness topics because it is a library crate (not a production service). Execution verification could not be performed because the Rust toolchain (cargo) was not available in this environment.

## Topic Scores

| Topic | Score | Evidence | Gap |
| --- | ---: | --- | --- |
| How to set up the service | 6/12 | wiki/engineering/how-to-set-up-the-service.md, README.md, Cargo.toml | Execution verification skipped (cargo not available); missing local service reset steps |
| How to set up an environment for local testing | 5/10 | wiki/engineering/how-to-set-up-an-environment-for-local-testing.md, README.md, Cargo.toml | Execution verification skipped (cargo not available); no special test env config documented |
| How to run tests | 7/14 | wiki/engineering/how-to-run-tests.md, tests/encode.rs, tests/decode.rs | Execution verification skipped (cargo not available); CI config not documented |
| IaC info | 0/8 | wiki/operations/iac-info.md | No infrastructure-as-code in this repository |
| Production context | 3/12 | wiki/operations/production-context.md, README.md | Not a production service; this is a library crate |
| Customer context | 5/10 | wiki/domains/customer-context.md, README.md | Integration patterns and downstream consumers not documented |
| How to generate hermetic server/build | 5/10 | wiki/engineering/how-to-generate-hermetic-server-build.md, Cargo.toml | Execution verification skipped (cargo not available); release commands not documented |
| Code and naming conventions | 4/8 | wiki/engineering/code-and-naming-conventions.md, CONTRIBUTING.md | Team-specific conventions not documented |
| Secrets and config management rules | 2.5/10 | wiki/engineering/secrets-and-config-management-rules.md | No secrets in this open-source library; only security reporting documented |
| Branching and release conventions | 4/8 | wiki/engineering/branching-and-release-conventions.md, CONTRIBUTING.md | Release process and changelog expectations not documented |
| Edge cases decided outside code | 5/10 | wiki/domains/edge-cases-decided-outside-code.md, README.md, src/lib.rs, src/hash.rs, src/ip.rs | Product decisions and external service contracts not documented |
| Known tradeoffs and rejected alternatives | 2.5/10 | wiki/decisions/known-tradeoffs-and-rejected-alternatives.md, src/encode_decode.rs, src/ip.rs | No ADRs found; design rationale for key decisions not captured |

## Top Gaps

1. Execution verification could not be completed because the Rust toolchain (cargo) is not available in this environment. Topics with `execution_required: true` (service-setup, local-testing-environment, test-commands, hermetic-build) are capped at score 2.
2. IaC info and production context are essentially not applicable for this library crate; topics may be disabled in readiness-config.yaml.
3. Tradeoffs and rejected alternatives lack formal ADRs or design documents.
4. Secrets management is minimal; only the security reporting process from CONTRIBUTING.md was found.

## Suggested Wiki Changes

| Priority | Wiki path | Exact change |
| --- | --- | --- |
| High | `wiki/readiness-config.yaml` | Consider disabling `iac-info` and `production-context` topics for this library crate since they are not applicable. |
| Medium | `wiki/engineering/how-to-set-up-the-service.md` | Add troubleshooting steps for common build failures. |
| Medium | `wiki/engineering/branching-and-release-conventions.md` | Add specific release process and changelog expectations. |

## Repo Docs Migration

| Repo doc | Wiki target | Recommendation | Drift or conflict |
| --- | --- | --- | --- |
| `README.md` | `wiki/engineering/how-to-set-up-the-service.md` | Wiki page populated from this doc; remove or deprecate the repo doc only after the wiki page is reviewed and accepted. | No conflict found. |
| `README.md` | `wiki/engineering/how-to-run-tests.md` | Wiki page populated from this doc. | No conflict found. |
| `CONTRIBUTING.md` | `wiki/engineering/code-and-naming-conventions.md` | Wiki page populated from this doc; remove or deprecate after the wiki page is accepted as canonical. | No conflict found. |
| `CONTRIBUTING.md` | `wiki/engineering/branching-and-release-conventions.md` | Wiki page populated from this doc. | No conflict found. |

## Evidence Notes

- Source files `src/encode_decode.rs`, `src/ip.rs`, `src/hash.rs`, `src/errors.rs` contributed inline test evidence and design decisions.
- Secret-bearing files were not detected; only CONTRIBUTING.md security reporting section was used.
- The Rust toolchain (`cargo`) was not available in this environment; all topics with `execution_required: true` have scores capped at 2 per agentic mode policy.
- Execution verification was skipped for all `execution_required: true` topics at bootstrap time because the required toolchain is not installed.
- IaC info and production-context topics scored low because this is a library crate, not a production service with infrastructure.

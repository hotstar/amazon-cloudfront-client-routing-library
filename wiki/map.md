# Wiki Map

Task-oriented navigation. Find your intent, then follow the links. Pages may appear under more than one heading.

## Understand the system

- [System Overview](overview/system-overview.md) — what the library does and its top-level structure.
- [Module Structure](architecture/module-structure.md) — how the source code is organized and modules relate to each other.
- [Data Flow](data/data-flow.md) — how encoding and decoding flow through the library.
- [Domain Concepts](domains/domain-concepts.md) — glossary of CloudFront Client Routing terms.
- [Customer Context](domains/customer-context.md) — who uses this library and how.

## Change behavior

- [Public API](api/public-api.md) — the contract to honor when changing encoding or decoding logic.
- [Entry Points](architecture/entry-points.md) — function signatures for encode and decode.
- [Data Models](data/data-models.md) — data structures used for label construction.
- [Data Flow](data/data-flow.md) — how data moves through the encoding/decoding pipeline.
- [Edge Cases Decided Outside Code](domains/edge-cases-decided-outside-code.md) — business rules to preserve.
- [Known Tradeoffs and Rejected Alternatives](decisions/known-tradeoffs-and-rejected-alternatives.md) — design rationale before making changes.
- [Code and Naming Conventions](engineering/code-and-naming-conventions.md) — conventions to follow in new code.

## Operate in production

- [Dependencies](architecture/dependencies.md) — external crate dependencies and their roles.
- [Build, Test, Deploy](engineering/build-test-deploy.md) — how to build, test, and publish.
- [Configuration](engineering/configuration.md) — compile-time constants that affect behavior.

## Onboard a new engineer

- [System Overview](overview/system-overview.md) — start here on day one.
- [Domain Concepts](domains/domain-concepts.md) — the vocabulary the project uses.
- [How to Set Up the Service](engineering/how-to-set-up-the-service.md) — get a working development environment.
- [How to Generate Hermetic Server/Build](engineering/how-to-generate-hermetic-server-build.md) — build the library.
- [How to Run Tests](engineering/how-to-run-tests.md) — run unit and integration tests.
- [Branching and Release Conventions](engineering/branching-and-release-conventions.md) — how to contribute and release.

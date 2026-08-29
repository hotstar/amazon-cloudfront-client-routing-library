---
title: Branching and release conventions
last_reviewed: 2026-08-29
tags: [readiness-placeholder, branching-release-conventions]
folder: engineering
sources:
  - repo-doc:CONTRIBUTING.md
agent_routing:
  code_change_relevance: conditional
  task_intents: [repo-onboarding]
  applies_to_paths: []
  applies_to_symbols: []
---

# Branching and release conventions

> Readiness page: generated from repo evidence for `branching-release-conventions` and still needs human review.

## Branch naming

- The default branch is `main`.
- Contributions should work against the latest source on `main`.

## Pull request expectations

- Check existing open and recently merged PRs before submitting.
- Open an issue to discuss significant work first.
- Fork the repository and submit PRs from the fork.
- Focus changes on the specific contribution; avoid reformatting unrelated code.
- Ensure local tests pass before submitting.
- Follow Conventional Commits for commit messages and PR titles.
- Answer default questions in the PR interface.
- Pay attention to CI failures.

## Release process

- The library is versioned at `1.0.0` per `Cargo.toml`.
- Licensed under Apache 2.0.
- Contributors may need to sign a CLA for larger changes.

## Source References

- `repo-doc:CONTRIBUTING.md` — contributed contribution guidelines and PR expectations.
- `repo-doc:Cargo.toml` — contributed version and license information.

## Suggested Content

- Add specific release process details.
- Add changelog expectations.
- Add release cadence information.

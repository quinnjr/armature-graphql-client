# Changelog — `armature-graphql-client`

All notable changes to this crate will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this crate adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Earlier changes are recorded in the workspace [`CHANGELOG.md`](../CHANGELOG.md).

## [Unreleased]

## [0.3.0] - 2026-12-04

### Changed

- Raised the MSRV to Rust 1.100 (`rust-version = "1.100"`); the CI MSRV job now checks on 1.100.0.

### Removed

- Dropped unused dependencies: `async-trait`, `graphql_client`.

## [0.2.4] - 2026-10-29

### Changed

- CI: actions pinned to commit SHAs, a least-privilege `GITHUB_TOKEN`, and Dependabot for actions.

## [0.2.3] - 2026-09-15

### Changed

- Dependencies bumped to their latest releases: `http` 1.4 → 1.5, `tokio` 1.52 → 1.53, `tokio-tungstenite` 0.29 → 0.30, `tokio` 1.52 → 1.53.

## [0.2.2] - 2026-08-04

### Fixed

- Requirements on sibling armature crates name a minor instead of `0`. Under
  Cargo's 0.x rules `version = "0"` matches any release ever made, and edition
  2024 selects the MSRV-aware resolver, so a consumer declaring an older
  `rust-version` was handed the oldest version satisfying it — resolving
  `armature-core = "0"` on Rust 1.89 produced `armature-core 0.2.3` while an
  explicit `armature-core = "0.8"` elsewhere in the same graph pulled 0.8.2.
  Two copies of core, and a build failing on symbols the older one lacks. Each
  0.x minor in this family is a breaking change, so the requirement now names
  one. No API change.

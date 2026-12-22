# Changelog

All notable changes to `pi-sticky-usermessage`. Versions are tag-driven: pushing `vX.Y.Z` triggers CI to publish with OIDC + provenance. Date format: YYYY-MM-DD.

This file ships in the npm tarball on purpose: pi ≥ 1.5.0 reads it after an update and shows entries newer than the last seen version under "Extension Updates" (one line per package when the user turns on `collapseChangelog`).

## [Unreleased]

### Added

- Nothing yet.

## [3.1.2] - 2026-12-22

### Fixed

- **Smaller package**: the npm tarball no longer ships the test file. 3.1.1 contained `src/__tests__/index.test.ts`, because `files` listed all of `src`. It lists `src/index.ts` now.

### Changed

- **The tarball check can fail now.** `Verify packed tarball` ran its negative checks as `! grep …`, which `bash -e` never lets fail the step. Each check is spelled out and reads the tarball's file lines only. A guard fails the step if npm prints no file list.
- **The pattern covers `__tests__/`.** The old one could not match that directory, which is how the test file went unnoticed.

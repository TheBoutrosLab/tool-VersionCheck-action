# Changelog

All notable changes to tool-VersionCheck-action.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2026-12-21

## [2.0.0] - 2026-12-21

### Added

- Add optional `issue-token` input to use a separate token for issues

### Changed

- Authenticate reusable workflow with a GitHub App instead of the `repository_token` secret

## [1.3.1] - 2026-12-16

### Fixed

- Sync default image version in scripts

## [1.3.0] - 2026-12-16

### Changed

- Update VersionCheck tool to `v1.2.0`

## [1.2.1] - 2026-08-20

### Fixed

- Fix issue with last items in lists being dropped in wrapper script

## [1.2.0] - 2026-08-20

### Added

- Add workflow to check for set of tools in single workflow run with matrix jobs

## [1.1.0] - 2026-08-05

### Changed

- Validate that callers use a complete repository checkout with tags at the default path

## [1.0.0] - 2026-08-05

### Added

- Add initial repository for the VersionCheck GitHub Action

[1.0.0]: https://github.com/TheBoutrosLab/tool-VersionCheck-action/releases/tag/v1.0.0
[1.1.0]: https://github.com/TheBoutrosLab/tool-VersionCheck-action/compare/v1.0.0...v1.1.0
[1.2.0]: https://github.com/TheBoutrosLab/tool-VersionCheck-action/compare/v1.1.0...v1.2.0
[1.2.1]: https://github.com/TheBoutrosLab/tool-VersionCheck-action/compare/v1.2.0...v1.2.1
[1.3.0]: https://github.com/TheBoutrosLab/tool-VersionCheck-action/compare/v1.2.1...v1.3.0
[1.3.1]: https://github.com/TheBoutrosLab/tool-VersionCheck-action/compare/v1.3.0...v1.3.1
[2.0.0]: https://github.com/TheBoutrosLab/tool-VersionCheck-action/compare/v2.0.0...v2.0.0
[unreleased]: https://github.com/TheBoutrosLab/tool-VersionCheck-action/compare/v2.0.0...HEAD

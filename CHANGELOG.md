# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [2.0.0] - 2026-12-21

### Changed

- Scripture now requires PHP 8.3–8.5 and Joomla Framework Console, Event and
  Registry 4. DI and Filesystem still support both 3 and 4. This removes the
  dependency on Joomla Application 3, whose Diactoros requirements prevent
  Composer from installing a secure dependency set on PHP 8.2.
- To upgrade from 1.x, check your PHP version and Joomla constraints, then run
  `composer require 'getbible/scripture:^2.0' --with-all-dependencies`.
  The PHP API and snapshot format are unchanged.

### Fixed

- The release ZIP excludes installed dependencies, the generated lock file
  and local build and test output.
- The installation guide and CI use the published `getbible/sword` 0.1.0
  source archive with PIE. Native compatibility remains 0.1.x, tested with
  getBibleSword 0.3.0, C ABI 1, `getbiblesword.ndjson/v1` and SWORD 1.9.0.

## [1.0.0] - 2026-07-26

### Added

- Initial Composer package structure.
- Joomla DI composition root and service provider.
- Native `getbible/sword` engine adapter.
- Independent streaming validator for `getbiblesword.ndjson/v1`.
- Lossless contract and Scripture domain objects.
- Atomic, lazy translation snapshot generation.
- Configurable monthly snapshot rotation and Joomla lifecycle events.
- Explicit provisioning capability discovery.
- Selected/all installation, refresh, and removal contracts.
- Ordered per-module provisioning outcomes.
- Bounded shared/exclusive module-root lifecycle locking.
- Provisioning lifecycle events and atomic process-cache invalidation.
- Durable initialization, refresh, and interval-gated refresh services.
- Per-module maintenance failure isolation and durable failure state.
- Joomla Console initialization, refresh, and status commands.
- Joomla Scheduled Tasks callable integration.
- Production cron, systemd, health-check, and scheduler documentation.
- Interactive, atomic application configuration through `scripture:setup`.
- Read-only runtime and deployment diagnostics through `scripture:doctor`.
- Reader leases, bounded generation retention, stale-staging cleanup, and
  corruption recovery for immutable snapshots.
- Real released-extension integration against a locally compiled Public Domain
  SWORD module, plus retained machine-readable evidence.
- Coverage inventory, lowest-dependency, security-audit, and clean Composer
  distribution checks.
- Validated tag-driven GitHub release automation.
- Product shipping, installation, and deployment documentation.

### Changed

- Project license aligned with the GPL-2.0-only native dependency.
- Native extension compatibility is restricted to the tested `0.1.x` line.
- Runtime configuration can be persisted in a versioned JSON document while
  retaining explicit environment overrides.
- The convenient PIE installation path selects `getbible/sword` `0.1.1` or
  later; an already-installed `0.1.0` runtime remains ABI-compatible.
- Public documentation focuses on supported integration and operational
  constraints.

### Security

- Module identifiers, snapshot pointers, indexes, entry records, and filesystem
  paths receive boundary validation before use.
- Snapshot recovery verifies bound hashes and preserves leased readers before
  activation or cleanup.

[Unreleased]: https://github.com/getbible/scripture/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/getbible/scripture/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/getbible/scripture/releases/tag/v1.0.0

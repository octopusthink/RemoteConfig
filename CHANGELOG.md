# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-03

### Added

- `RemoteConfig.hasEverFetchedRemoteValues`, an observable `Bool` that becomes
  `true` after the first successful remote fetch on a device and stays `true`,
  even when a newer build discards cached overrides. Devices that fetched with
  an earlier version are detected from their stored fetch timestamp.

## [1.1.0] - 2026-12-03

### Added

- `RemoteConfig.lastRefreshed`, the time of the last successful remote fetch
  (restored from cache across launches), or `nil` when only local defaults
  have been loaded.
- `RemoteConfig.hasRemoteValues`, an observable `Bool` that is `true` once valid
  remote values have been fetched for this build (i.e. `lastRefreshed` is not
  `nil`).

### Changed

- When a newer build discards cached overrides, the fetch throttle is reset too,
  so remote values are fetched again right away instead of after
  `minimumFetchInterval`.

## [1.0.0] - 2026-10-24

### Added

- Initial release.

[1.2.0]: https://github.com/octopusthink/RemoteConfig/releases/tag/1.2.0
[1.1.0]: https://github.com/octopusthink/RemoteConfig/releases/tag/1.1.0
[1.0.0]: https://github.com/octopusthink/RemoteConfig/releases/tag/1.0.0

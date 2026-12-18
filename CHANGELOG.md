# Changelog

All notable changes to Pure.Primitives.Switches are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [3.0.0] — 2026-12-18

### Changed

- **Breaking:** `Equals` now throws `NotSupportedException` on every switch,
  as `GetHashCode` and `ToString` already did. Previously, two switches
  selecting equal values could silently compare as different. This also affects:
  - `==` and `!=` between two different instances of the same concrete type:
    compare the underlying values instead, e.g. `a.NumberValue == b.NumberValue`.
  - `x == null` on a non-null variable of a concrete type: use `x is null`
    instead.
  - APIs that call `Equals` internally, such as `List<T>.Contains`.
  - Your own records that hold switches and use the generated `Equals`: give
    them their own `Equals`.
- **Breaking:** `Pure.Primitives` dependency updated from 3.8.0 to 4.1.0, whose
  primitives also throw from `Equals`. Branch selection is unaffected: it
  compares hashes, not instances.

## [2.0.0] — 2026-11-11

### Added

- Added `net11.0` as a target framework.

### Changed

- Updated the `Pure.HashCodes.Abstractions` dependency from 0.2.0 to 1.0.0 (major) and `Pure.Primitives` from 3.7.0 to 3.8.0.
- CI and tests now run on .NET 11.

## [1.2.0] — 2026-10-22

### Changed

- Updated the `Pure.Primitives` dependency from 3.6.5 to 3.7.0.
- `README.md` is now included in the NuGet package.
- Assembly versions are now derived from the release tag.

## [1.1.3] — 2026-06-25

- Maintenance release: dependency and build updates.

## [1.1.2] — 2026-05-20

- Maintenance release: dependency and build updates.

## [1.1.1] — 2026-05-07

- Maintenance release: dependency and build updates.

## [1.1.0] — 2025-12-10

### Changed

- Target frameworks expanded from `net9.0` only to `net7.0`, `net8.0`,
  `net9.0`, and `net10.0`.

## [1.0.0] — 2025-11-01

### Changed

- **Breaking:** the hash-based switch types (`BoolSwitch`, `CharSwitch`,
  `DateSwitch`, `DateTimeSwitch`, `DayOfWeekSwitch`, `GuidSwitch`,
  `NumberSwitch`, `StringSwitch`, `TimeSwitch`) now take their
  `Func<TSelector, IDeterminedHash>` hash-factory delegate using
  `IDeterminedHash` from `Pure.HashCodes.Abstractions` instead of
  `Pure.HashCodes`. Callers must update the hash-factory implementations
  they pass in to use the new package/namespace.

### Added

- Trimming and NativeAOT compatibility analyzers enabled for the package.

## [0.1.0] — 2025-09-02

Initial release.

### Added

- Hash-based switch/case primitives that select a value by matching a
  selector against branch keys via a pluggable hash function, with an
  optional default branch: `BoolSwitch<TSelector>`,
  `CharSwitch<TSelector>`, `DateSwitch<TSelector>`,
  `DateTimeSwitch<TSelector>`, `DayOfWeekSwitch<TSelector>`,
  `GuidSwitch<TSelector>`, `NumberSwitch<TSelector, TNumber>`,
  `StringSwitch<TSelector>`, `TimeSwitch<TSelector>`.

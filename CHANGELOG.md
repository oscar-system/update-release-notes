# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project tries to adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Upcoming]

### Changed
- [#34](https://github.com/oscar-system/update-release-notes/pull/34) Keep all labels of a
  `release notes: use body` entry instead of only the last one. An entry with labels no longer
  inherits the topic and type labels of the PR.

## 1.4 - 2026-10-21

### Changed
- [#25](https://github.com/oscar-system/update-release-notes/pull/25) Fix order of entries with the
  label "release notes: use body".
- [#26](https://github.com/oscar-system/update-release-notes/pull/26) Fix base tag when no version
  is given.
- [#27](https://github.com/oscar-system/update-release-notes/pull/27) Add `version` to action output

## 1.3 - 2026-10-15

### Changed
- [#21](https://github.com/oscar-system/update-release-notes/pull/21) Fix warning about breaking
  changes.
- [#16](https://github.com/oscar-system/update-release-notes/pull/16) Allow PR Body labels to
  override labels inherited from PR in the case of `release notes: use body` label.

## 1.2 - 2026-06-24

### Added

- [#14](https://github.com/oscar-system/update-release-notes/pull/14) Handle releases which may have
  patch versions as direct ancestors.

## 1.1 - 2026-04-08

### Added

- [#9](https://github.com/oscar-system/update-release-notes/pull/9) Allow lists starting with `*` in
  addition to `-` when parsing release notes from PR body.

### Changed

- [#10](https://github.com/oscar-system/update-release-notes/pull/10) Print a useful complaint
  instead of garbage when `release notes` section was not found in a PR tagged with `release notes:
  use body`.
- [#12](https://github.com/oscar-system/update-release-notes/pull/12) OSCAR.jl: Fix bug where no PRs
  would show up for patch releases.

## 1.0 - 2026-01-25

Initial release 🎉

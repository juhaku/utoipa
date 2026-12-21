# Changelog - utoipa-scalar

## Unreleased

### Changed

* Remove the `time` version upper bound so applications can resolve newer `time` 0.3.x releases (https://github.com/juhaku/utoipa/issues/1658)

## 0.4.0 - Sep 23 2025

### Added

* Add `Scalar::title` for customizing the HTML page title (https://github.com/juhaku/utoipa/pull/1515)

### Changed 

* Upgrade to Rust MSRV to 1.88 (https://github.com/juhaku/utoipa/pull/1526)
* Update utoipa to version 6.0.0

## 0.3.0 - Thu 16 2025

### Changed

* Re-release 0.2.1 since axum upgrade is a breaking change (https://github.com/juhaku/utoipa/pull/1295)

## 0.2.1 - Jan 6 2025

### Changed

* Update axum to v0.8 (https://github.com/juhaku/utoipa/pull/1269)

## 0.2.0 - Oct 14 2024

### Added

* Add customization support for Scalar (https://github.com/juhaku/utoipa/pull/1086)
* Add macros feature flag (https://github.com/juhaku/utoipa/pull/1015)
* Add nest `OpenApi` support (https://github.com/juhaku/utoipa/pull/930)

### Fixed

* Fix testing without explicit features (https://github.com/juhaku/utoipa/pull/1041)
* Fix building utoipa-rapidoc & utoipa-scalar (https://github.com/juhaku/utoipa/pull/1039)

### Changed

* Remove commit commit id from changelogs (https://github.com/juhaku/utoipa/pull/1077)
* Update to rc version
* Update next beta versions
* Chore fix clippy lint (https://github.com/juhaku/utoipa/pull/1010)
* Chore update docs and relax `url` version (https://github.com/juhaku/utoipa/pull/1001)
* Update versions
* Update min Rust version and utoipa-swagger-ui version

## 0.1.0 - May 5 2024

### Added

* Add crate for serving Scalar via utoipa (https://github.com/juhaku/utoipa/pull/892)

### Changed

* Update docs and next versions
* Use same licences for scalar as well

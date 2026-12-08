# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Upgraded Gradle wrapper from 7.2 to 8.12.1.
- Configured Java 17 toolchain and target bytecode.
- Migrated dependencies to `gradle/libs.versions.toml` version catalog and enabled Gradle dependency locking.
- Upgraded `okhttp` (4.12.0), `gson` (2.11.0), `junit-jupiter` (5.11.4), and `slf4j-simple` (2.0.16); removed duplicate `gson` test dependency and unused JitPack repository.
- Aligned `build.gradle` version with latest tag (`6.0.0`).
- Added Spotless formatting (`google-java-format`) and Checkstyle linting (`14.5.0`, run with a Java 21 launcher; library toolchain remains 17).
- Added GitHub Actions CI, CodeQL for Java, Dependabot, `CODEOWNERS`, `LICENSE`, and `CHANGELOG.md`.
- Updated `README.md` to reference `MetaMask/fetch-node-details-java` and current install version.

## [6.0.0] - 2026-09-02

### Changed
- Renamed FND constants to match `@toruslabs/constants` 16.x (`FND_SERVER_MAP`, `STORAGE_SERVER_MAP`, `STORAGE_SERVER_SOCKET_URL_MAP`, `LEGACY_METADATA_MAP`, `DASHBOARD_PUBLIC_API_MAP`, `CITADEL_SERVER_MAP`).
- Added `BuildEnv`, `KeyType`, `SigType`, `LegacyNetwork`, and `SapphireNetwork` enums.

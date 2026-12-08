# Fetch-Node-Details-Java

[![](https://jitpack.io/v/MetaMask/fetch-node-details-java.svg)](https://jitpack.io/#MetaMask/fetch-node-details-java)

## Introduction

Use this package to fetch details about Web3Auth / Torus nodes dynamically from the FND service, with local fallback configuration for supported networks.

This utility library serves to find the endpoints and public keys associated with the current set of qualified nodes, which are used for key lookups, key assignments, and key retrievals by other dependent libraries.

## Features
- Multi-network support (Sapphire Mainnet, Sapphire Devnet, and legacy networks)
- Caching
- Follows Kotlin/Java naming conventions
- All APIs return `CompletableFuture`

## Getting Started

Typically your application should depend on release versions of `fetch-node-details-java`.
This project uses [JitPack](https://jitpack.io/docs/) for release management.

Add the relevant dependency to your project:

```groovy
repositories {
    maven { url "https://jitpack.io" }
}
dependencies {
    implementation 'com.github.MetaMask:fetch-node-details-java:6.0.0'
}
```

## Requirements

- Android - API level 24+
- Java 17

## Development

```bash
# Format code
./gradlew spotlessApply

# Build, lint (Spotless + Checkstyle), and run unit tests
./gradlew check

# Update dependency lockfile after changing dependencies
./gradlew dependencies --write-locks
```

## Release Procedure

1. Update `version` in `build.gradle`, `README.md`, and `CHANGELOG.md`.
2. Open a PR and ensure CI (`./gradlew check`) passes.
3. Merge to `master`, create and push a git tag matching `version` (e.g., `git tag 6.0.1 && git push origin 6.0.1`).
4. Create a GitHub Release for the tag so JitPack builds and publishes the artifact.

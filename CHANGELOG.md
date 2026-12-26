# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2026-12-26

### Changed

- **Breaking:** API requests go to https://www.elvesora.com. Remove any override with the old address.
- **Breaking:** `limit`, `used` and `remaining` on `CreditMetadata` and `message` on `EnrichmentResult` are nullable. The API no longer returns balances. `consumedByRequest` is still required on success.

## [1.0.0] - 2026-08-05

### Added

- Self-contained Laravel 12 and 13 client for the Elvesora Company Enrichment API.
- Immutable enrichment results and credit metadata with idempotency replay information.
- Typed authentication, idempotency, validation, usage-limit, API, response, and transport exceptions.
- Auto-discovered service provider, container binding, namespaced facade, and publishable configuration.
- Local validation for header safety, UTF-8 inputs, finite timeouts, and secret-safe debug output.
- Redirect refusal and retry guidance for transient and malformed gateway responses.
- Mocked HTTP contract coverage, Testbench integration tests, PHPStan, Pint, Composer validation, security auditing, and a supported-version CI matrix.

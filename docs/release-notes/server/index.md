---
myst:
  html_meta:
    description: "Release notes for Canonical Livepatch Server, including new features, bug fixes, and changes for machine and Kubernetes deployments."
---

(release-notes-server)=

# Livepatch Server release notes

Deploy Livepatch Server with the [machine charm](https://charmhub.io/canonical-livepatch-server) on machines or the [Kubernetes charm](https://charmhub.io/canonical-livepatch-server-k8s) on Kubernetes. Use the `latest/stable` channel for production deployments.

## v2.7.2

### Updates

- Updated Go to 1.27.4 and refreshed server dependencies.

## v2.7.1

### Bug fixes

- Fixed `livepatch-admin patch download` to count downloaded and failed patch files rather than patch versions. With `--metadata-only`, the output now labels the version count `PatchVersions` instead of `Patches` and omits the patch directory.

## v2.7.0

### New features

- Added patch upload endpoints and `livepatch-admin` commands for listing, downloading, and uploading patches for [offline patch distribution](/server/how-to-guides/patch-management/distribute-patches-offline.md).
- Added the `livepatch-token` and `home` interfaces to the Livepatch Server administration snap.
- The CVE endpoint now reports CVE severity and which vulnerabilities the next boot kernel fixes. The Livepatch Client uses this information to make [kernel upgrade recommendations](/client/explanation/architecture/how-kernel-upgrade-recommendations-work.md).

## v2.6.0

### New features

- Schema upgrades are now safe to run concurrently.

### Bug fixes

- Updated dependencies to fix known vulnerabilities.

## v2.3.0

### New features

- Added support for Public Cloud Stores (AWS S3, Azure Blob Store, Google Cloud Storage, IBM COS, Oracle Cloud Storage) to be used as patch stores.

### Optimizations

- Marked the `comparable_patch_version` function as parallel-safe for faster patch version lookups.

### Deprecations

- Deprecated SSO macaroon issuance, SSO macaroon-based admin authentication, and SSO auth configuration on the server.

## v2.0.0

### New features

- Removed the `/api/auth-tokens` endpoint.
- Ping metrics can now be pushed directly to an OTLP collector.
- Traces can now be pushed directly to an OTLP collector.

### Bug fixes

- Updated dependencies to pull in upstream CVE fixes.

## v1.21.3

### New features

- Added support for new ping types sent by client machines which improves monitoring of client machines.
- Fixed CVE data is now denormalized for faster database lookups.

### Bug Fixes:

- Fixed config parsing logic which caused invalid handling of nested config struct pointers. 

## v1.20.0

### New features

- Excluded CVEs are now returned grouped by LSN ID when client configuration settings block patches. This integration uses the CVE service, which now exposes LSN information.
- Database query optimizations for listing patches.
- More robust input validation rules for API endpoints.

## v1.18.1

### New features

- Scripts for migrating Livepatch Server configuration from the old reactive machine charm format to the new format.
- A new configuration value, `PingBucket`, determines the Influx bucket for patch ping data. If left blank, pings are sent to the bucket specified by the existing `Bucket` value for backwards compatibility. This enables separate retention policies for ping data and server KPI metrics.

### Bug fixes

- Fixed a race condition in PostgreSQL patch storage.

## v1.17.17

### New features

- UX improvements for the patch-delay and cutoff-date features.

### Bug fixes

- Fixed an issue where the patch sync progress indicator incremented incorrectly when patches were skipped due to errors.

## v1.17.12

### New features

- Added caching support for CVE endpoints using hashes and `ETag` and `If-None-Match` headers.
- The timeout for the CVE sync client is now configurable.
- Security events (authentication, authorization, user and system related) are now logged by the Livepatch Server.

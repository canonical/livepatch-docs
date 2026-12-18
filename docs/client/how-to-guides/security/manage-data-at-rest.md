---
myst:
  html_meta:
    description: "How to identify, protect, and manage local data at rest stored by the Livepatch Client, including file permissions, encryption guidance, and data export."
---

(client-how-to-guides-manage-data-at-rest)=

# Manage data at rest

The Livepatch Client does not encrypt its local files. Protecting data at rest requires host-level encryption and access controls.

## Local data and file permissions

The client stores its operational files under `$SNAP_COMMON` (`/var/snap/canonical-livepatch/common`) and `$SNAP_DATA` (`/var/snap/canonical-livepatch/current`):

| Artifact | Location | Permissions | Purpose |
| --- | --- | --- | --- |
| Machine token | `$SNAP_COMMON/livepatch-token/machine-token` | `0600` (dir `0700`) | Client authentication credential |
| Security logs | `$SNAP_COMMON/logs` | `0600` | Structured JSON security event log |
| Configuration and status | `$SNAP_COMMON/config` and `$SNAP_DATA/status` | `0644` | Client configuration and cached patch status |
| Client state and payloads | `$SNAP_COMMON`, `$SNAP_DATA` | `0600` (`umask 077`) | Client ID, client info, directives, and downloaded `.tar.bz2` patches |
| Public Unix socket | `$SNAP_DATA/livepatchd.sock` | `0666` | Read-only status and config queries for local users |
| Private Unix socket | `$SNAP_DATA/livepatchd-priv.sock` | `0600` | Privileged administrative operations (`root` only) |

The `0644` permissions on `$SNAP_COMMON/config` and status files, as well as the `0666` permissions on `livepatchd.sock`, are intentional so unprivileged local users can inspect Livepatch status and non-secret configuration.

## Protect stored data

- **Enable host disk encryption**: Use full-disk encryption (such as LUKS) on hosts running the Livepatch Client to protect `$SNAP_COMMON` and `$SNAP_DATA` at rest.
- **Restrict `root` access**: Only `root` can read `machine-token` and security logs or invoke privileged operations on `livepatchd-priv.sock`.
- **Keep secrets out of configuration**: Because `$SNAP_COMMON/config` is world-readable (`0644`), never store credentials in `http-proxy` or `https-proxy` URLs.

## Export or migrate data

The Livepatch Client stores machine-specific operational state, tokens, and cached patches rather than portable user data, so data export and migration are not applicable. Configuration options can be migrated: to back up or replicate client configuration settings across machines, export the configuration with `canonical-livepatch config` (excluding any sensitive proxy values) and re-enable the client on the target host.

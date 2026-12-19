---
myst:
  html_meta:
    description: "Security overview of the Livepatch Client, including architecture, trust boundaries, security by design, built-in protections, risks, data handling, and support."
---

(client-explanation-security-overview)=

# Security overview

The Livepatch Client (`canonical-livepatch`) runs on Ubuntu machines to periodically check for, download, verify, and apply live kernel patches without requiring a system reboot. It can connect to Canonical's hosted Livepatch service or to an on-premises Livepatch Server.

This document explains the security architecture, built-in protections, default security posture, operational risks, data handling, and security support model of the Livepatch Client.

## System overview

The Livepatch Client is distributed as a strictly confined snap (`canonical-livepatch`) consisting of a privileged background daemon (`canonical-livepatchd`) and a command-line interface (`canonical-livepatch`).

```{figure} /_static/images/client-security-architecture.svg
:alt: Livepatch Client security architecture showing trust boundaries across the host OS, unprivileged user CLI, privileged snap daemon and filesystem, kernel space, external consumer snap, Livepatch Server, and patch storage.
:width: 100%

The Livepatch Client security architecture. Select the diagram to open it at full size.
```

The diagram illustrates the logical security contexts and trust boundaries of the Livepatch Client.

### Components

- **Snap hooks and Host OS files**: Confined snap hooks install, update, and remove host-side scripts (an APT post-invoke hook, a kernel post-install hook, and a MOTD notice) through scoped `system-files` plugs. Those scripts then run on the host. Using `system-files` interfaces, the client reads `grub.cfg` and `dpkg` status to keep or remove reboot notices as needed.
- **Non-root CLI**: Unprivileged local users can invoke `canonical-livepatch` for read-only operations such as checking status or viewing non-secret configuration.
- **Root CLI**: Privileged (`root` or `sudo`) invocations of `canonical-livepatch` perform administrative actions (`enable`, `disable`, `config`, `refresh`) and access sensitive outputs (`canonical-livepatch status --show-secrets`).
- **Livepatch daemon (`canonical-livepatchd`)**: The privileged background service that manages periodic patch checks, communicates with upstream servers, verifies patch integrity and authenticity, loads kernel modules, and writes security logs.
- **Snap filesystem (`$SNAP_COMMON` and `$SNAP_DATA`)**: Stores the machine token, client ID, client state, configuration, downloaded patch payloads, and security logs.
- **Linux kernel**: Receives verified `.ko` Livepatch modules from the daemon. The daemon also monitors kernel state via `sysfs`, Netlink, `/proc/modules`, and `/dev/kmsg`.
- **Consumer snap**: An optional external snap that reads the `machine-token` via a read-only snap content interface (`machine-token` slot).
- **Livepatch Server**: Either Canonical's hosted service (`https://livepatch.canonical.com`) or an operator-managed [on-premises Livepatch Server](/server/index.md). Provides patch metadata, CVE information, and kernel upgrade recommendations, and receives status reports and patch pings.
- **Patch storage host**: Serves `.tar.bz2` patch archives containing the Canonical-signed `.ko` Livepatch kernel module and metadata. The client verifies each archive's integrity by SHA-256 checksum.

### Trust boundaries

- **Host OS to snap**: Confined snap hooks run during lifecycle events and write only the host files allowed by their `system-files` plugs. The host-side scripts they install run unconfined on the host. Host OS files (`grub.cfg`, `dpkg` status) are read through scoped `system-files` plugs.
- **Normal user to daemon**: Unprivileged users communicate with `canonical-livepatchd` over the public Unix socket (`$SNAP_DATA/livepatchd.sock`, mode `0666`). This boundary exposes only read-only endpoints (`GET /status`, `GET /enable`, `GET /config`).
- **Root user to daemon**: Privileged administrative commands communicate over the private Unix socket (`$SNAP_DATA/livepatchd-priv.sock`, mode `0600`), restricting state-changing operations and secret retrieval to `root`.
- **Daemon to Linux kernel**: Applying a livepatch crosses from userspace into kernel space using the `kernel-module-control` snap interface. All patches are cryptographically verified before loading.
- **Snap filesystem to external consumer snap**: The `machine-token` directory (`$SNAP_COMMON/livepatch-token`) is exposed read-only to authorized consumer snaps via a content slot. The directory (`0700`) and token file (`0600`) are owned by `root`, so a consumer snap must run as `root` to read the token.
- **Daemon to external hosts**: Outbound connections to the Livepatch Server and patch storage cross network trust boundaries. The client exposes no inbound network listening ports.

## Security by design

The Livepatch Client uses several protections to limit access to the host, verify patches, and keep patch failures from disrupting the system:

- **Snap confinement**: The strictly confined snap limits the daemon's access to host resources through declared interfaces. The snap's read-only filesystem prevents changes to the installed binaries and bundled scripts.
- **Local administrative access**: The daemon listens on no inbound network ports. Local users can query status and non-secret configuration through a read-only interface, while administrative commands use a separate, root-only Unix socket. The daemon restricts access to sensitive files it creates.
- **Patch verification**: The client compares the downloaded archive with the SHA-256 checksum in the server metadata to detect changes in transit or storage. Before loading the module, the client verifies its PKCS#7 signature against embedded Canonical certificates. With Secure Boot enabled, the kernel also verifies the module signature. See [Cryptography and patch security](/client/reference/security/cryptography-and-patch-security.md).
- **Recovery from faulty patches**: If applying a patch crashes the host, the client uses a lockfile to avoid retrying the patch and causing a crash loop. Patch health reports help identify faulty patches so they can be withdrawn from distribution.
- **Download and monitoring limits**: Timeouts limit how long the daemon waits for a download or a kernel patch transition to complete. Fixed-size buffers limit memory use when the daemon reads kernel events.

## Built-in protections and security by default

Out of the box, the Livepatch Client is configured with secure defaults:

- **Encrypted transport by default**: Connects to Canonical's hosted Livepatch Server (`https://livepatch.canonical.com`) over HTTPS using TLS 1.2 or higher.
- **HTTPS patch downloads by default**: `tls-patch-download` defaults to `true`, enforcing HTTPS for patch downloads.
- **Mandatory patch verification**: SHA-256 integrity checks and PKCS#7 RSA-4096 signature verification are always enabled and cannot be disabled.
- **Automatic patch checks and client updates**: Checks for new kernel patches every 60 minutes (`check-interval: 60`), and `snapd` automatically refreshes the `canonical-livepatch` snap from `latest/stable` four times a day.
- **Protected secrets and security logs**: The machine token (`$SNAP_COMMON/livepatch-token/machine-token`) and structured JSON security logs (`$SNAP_COMMON/logs`) are created with `0600` permissions (owned by `root`).
- **Sensible defaults for operations**: Log level defaults to `warning`, dial timeout to `12s`, and `reboot-notification-policy` to `livepatch-aware`.

Administrators can opt out of specific defaults—for example, by setting `check-interval=0` (manual refresh only), setting `tls-patch-download=false`, configuring `canonical_livepatch_mode` (`no-apply`, `no-refresh`, or `stop`), or holding snap refreshes with `snap refresh --hold`, though doing so introduces operational risk.

## Risks

While the Livepatch Client is designed with security in mind, operators must manage the following inherent and operational risks:

- **Misconfiguring or disabling default controls**: Using unencrypted HTTP for server connections or allowing HTTP patch downloads exposes traffic to interception or tampering. Disabling automatic checks (`check-interval=0`), using `no-apply`/`no-refresh`/`stop` modes, or holding snap refreshes can delay security fixes. See [How to harden and securely operate the Livepatch Client](/client/how-to-guides/security/securely-configure-and-operate-the-client.md).
- **Access control and local information disclosure**: Any user with `root` access can read machine tokens (`status --show-secrets` or `$SNAP_COMMON/livepatch-token/machine-token`), modify configuration, or trigger a manual refresh. By design, `$SNAP_COMMON/config`, status files, and the public Unix socket (`livepatchd.sock`, mode `0666`) are readable by non-root local users so they can inspect Livepatch status and non-secret configuration. Never embed credentials in `http-proxy` or `https-proxy` URLs if untrusted local users have shell access. See [Manage authentication and identity](/client/how-to-guides/security/manage-authentication.md).
- **Incorrect data handling**: The client does not encrypt its data at rest (`$SNAP_COMMON` and `$SNAP_DATA`). Periodic check-ins also transmit a unique machine identifier (derived from `/etc/machine-id`) and system metadata to the configured Livepatch Server. Restrict access to sensitive client files and backups, and use host-level disk encryption to protect the data if the storage is lost or accessed offline. See [Manage data at rest](/client/how-to-guides/security/manage-data-at-rest.md) and [Data sent by the Livepatch Client](/client/reference/networking/data-sent.md).
- **Tampering**: While patch payloads are protected by SHA-256 and PKCS#7 signatures, local configuration, state files, and unencrypted on-premises server connections are not integrity-protected by client signatures. Restrict root access, enable TLS for on-premises servers, and [monitor security logs for unexpected changes](/client/how-to-guides/security/configure-logging-and-monitoring.md#forward-logs-and-configure-alerts).
- **Non-repudiation**: Security events are logged locally in `$SNAP_COMMON/logs`. A privileged user can alter local logs, and use of shared root accounts makes it difficult to attribute actions to individuals. [Forward logs to a central system](/client/how-to-guides/security/configure-logging-and-monitoring.md#forward-logs-and-configure-alerts) and use individual administrator accounts with host audit controls.
- **Vulnerabilities that require a reboot**: Not every kernel vulnerability can be live-patched. When a kernel update fixes vulnerabilities not covered by your live patches, install it and reboot into the updated kernel as soon as possible. To keep receiving live patches, upgrade and reboot before the running kernel's coverage ends. See [Supported kernels](/client/reference/platform/supported-kernels.md) for coverage windows and [When to reboot](/client/explanation/troubleshooting/do-i-need-to-reboot.md) for how to interpret reboot recommendations.
- **Inherent risk of kernel module loading**: Applying live kernel patches modifies a running kernel. While Canonical tests patches across staging tiers before promotion, operators in sensitive environments can mitigate operational risk by using appropriate Livepatch tiers, `patch-delay`, or `cutoff-date`.

## Security of data

### Data collection and storage

The Livepatch Client stores the following data locally on the host:

- **Credentials**: Machine token (`$SNAP_COMMON/livepatch-token/machine-token`, mode `0600`, inside a `0700` directory).
- **Security logs**: Structured JSON events (`$SNAP_COMMON/logs`, mode `0600`).
- **Configuration and status**: The status file (mode `0644`) and the configuration, served through the public socket, are readable by local users by design. The `$SNAP_COMMON/config` file itself is `0600` and only readable by root.
- **Client state and payloads**: Client ID, client info, server directives, and downloaded patch archives under `$SNAP_COMMON` and `$SNAP_DATA`.

During periodic check-ins, the client sends system metadata, kernel/patch status, and a unique machine identifier to the configured Livepatch Server. See [Data sent by the Livepatch Client](/client/reference/networking/data-sent.md) for the complete list.

### Data retention and deletion

Local state, configuration, and security logs persist on the host until removed. Running `canonical-livepatch disable` deregisters the machine (for non-resource tokens) and deletes the machine token, client ID, and client info, but retains configuration, downloaded payloads, and logs. Removing the snap with `sudo snap remove --purge canonical-livepatch` deletes snap data and prevents new 30-day snap snapshots; previously saved snapshots must be forgotten explicitly. Application logs in `systemd-journald` are retained according to the host's `journald` rotation policy. See [How to securely decommission the Livepatch Client](/client/how-to-guides/security/securely-decommission-the-client.md).

Deregistration and local cleanup do not determine when the server deletes previously transmitted registration records or status reports. Those records are subject to the configured Livepatch Server's retention policy.

### Cryptographic mechanisms

| Mechanism | Algorithm | Details |
| --- | --- | --- |
| Patch integrity verification | SHA-256 | Verifies downloaded patch archive against server-provided hash |
| Patch signature verification | PKCS#7 (RSA-4096, SHA-512) | Verifies `.ko` module against embedded Canonical X.509 certificates |
| Transport security | TLS 1.2 or higher | Authenticates the Livepatch Server and patch storage and encrypts traffic when using HTTPS |

For full cryptographic details, package references, and data-at-rest guidance, see [Cryptography and patch security](/client/reference/security/cryptography-and-patch-security.md).

### Data in transit

| Communication path | TLS enforcement |
| --- | --- |
| Client to Canonical hosted Livepatch Server | Always HTTPS (TLS 1.2+, redirects HTTP to HTTPS) |
| Client to patch storage | HTTPS enforced by default (`tls-patch-download: true`) |
| Client to on-premises Livepatch Server | Optional; configure an HTTPS URL and set `ca-certs` if using a private CA |
| CLI to daemon (`livepatchd`) | Local Unix domain sockets only (not network-exposed) |

## Security support

The Livepatch Client does not have a separate end-of-life (EOL) schedule; only the latest release published to the `latest/stable` snap channel is supported with security updates. Releases are issued on an ad-hoc basis, and security fixes for the client or its upstream dependencies are delivered via `latest/stable` and applied automatically by `snapd`.

To report a security vulnerability in the Livepatch Client, see [How to report a Livepatch Client vulnerability](/client/how-to-guides/security/report-client-vulnerability.md).

## Related security documentation

- [Cryptography and patch security](/client/reference/security/cryptography-and-patch-security.md): Cryptographic mechanisms, embedded certificates, and data-at-rest guidance.
- [Logging schema](/client/reference/platform/logging-schema.md): Structured security log fields, event identifiers, and log locations.
- [Harden and securely operate the Livepatch Client](/client/how-to-guides/security/securely-configure-and-operate-the-client.md): Pre-deployment checklist, initial setup, hardening guidelines, and configuration.
- [Manage authentication and identity](/client/how-to-guides/security/manage-authentication.md): Token types, rotation, and secret inspection.
- [Manage data at rest](/client/how-to-guides/security/manage-data-at-rest.md): Local file permissions and host encryption guidance.
- [Integrate securely with other services](/client/how-to-guides/security/integrate-securely.md): On-premises servers, proxies, cloud-init, and consumer snaps.
- [Configure logging and monitoring](/client/how-to-guides/security/configure-logging-and-monitoring.md): Inspecting, forwarding, and alerting on logs.
- [Get security updates](/client/how-to-guides/security/get-security-updates.md): Managing snap refreshes and live kernel patch delivery.
- [How to securely decommission the Livepatch Client](/client/how-to-guides/security/securely-decommission-the-client.md): Deregistering the client and purging snap data and logs.
- [Livepatch Client security lifecycle](/client/explanation/security/security-lifecycle.md): Snap release model and automatic update behavior.
- [How to report a Livepatch Client vulnerability](/client/how-to-guides/security/report-client-vulnerability.md): Vulnerability disclosure process and contacts.

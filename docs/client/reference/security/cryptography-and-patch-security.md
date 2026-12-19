---
myst:
  html_meta:
    description: "Technical reference for Livepatch Client cryptography and patch security, covering SHA-256 checksums, RSA-4096 PKCS#7 signatures, TLS, packages, and data encryption."
---

(client-reference-patch-security)=

# Cryptography and patch security

This document describes how live kernel patches are secured and outlines the cryptographic mechanisms used by and exposed in the Livepatch Client.

## Overview of cryptographic usage

The Livepatch Client uses cryptography for two purposes:

1. **Protecting network communication**: Authenticating upstream servers and encrypting data in transit using TLS 1.2 or higher.
2. **Verifying patch integrity and authenticity**: Checking downloaded patch archives with SHA-256 digests and verifying kernel module signatures using PKCS#7 (RSA-4096 with SHA-512) before loading them into the running kernel.

The Livepatch Client does not encrypt data at rest; see [Encrypting data at rest](#encrypting-data-at-rest) for guidance.

## Cryptographic mechanisms used by the client

### Patch integrity verification

Patches are downloaded in a multi-step process:

1. The client queries the Livepatch Server for available patches.
2. The server returns a SHA-256 checksum of the patch contents and a URL to the patch file.
3. The client downloads the patch archive (`.tar.bz2`) and verifies that its SHA-256 checksum matches the expected value.

This check is mandatory and cannot be disabled.

### Patch signature verification

Patch files are distributed as tarballs containing metadata and a Linux kernel module (`.ko` file). The kernel module modifies the running kernel to patch high and critical vulnerabilities.

All kernel modules are signed by Canonical to verify their authenticity using digital signatures based on asymmetric cryptography:

- **Signature format**: Appended PKCS#7 signature
- **Signature algorithm and key length**: SHA-512 with 4096-bit RSA (`sha512WithRSAEncryption`)

Kernel modules are authenticated before they are installed. When Secure Boot (or kernel module signature enforcement) is enabled, the Linux kernel also verifies the module signature during loading. This ensures the patch was produced by Canonical and protects the client from installing maliciously crafted patches. The public certificates used for signature verification are embedded directly in the Livepatch Client binary at build time and do not require external access.

Signature verification is mandatory and cannot be disabled.

### Transport layer security (TLS)

The Livepatch Client supports HTTPS as its transport protocol, relying on standard TLS communication (minimum TLS 1.2) for outbound communication with the Livepatch Server and patch storage. The client uses certificates from the host machine's CA certificate pool, together with any custom PEM-encoded CA certificates configured via the `ca-certs` configuration option, to verify the authenticity of the Livepatch Server.

The `remote-server` configuration option determines which upstream Livepatch Server the client contacts. There is no client-side enforcement that TLS be used for `remote-server`. An on-premises Livepatch Server may operate without TLS, although this is not recommended. Canonical's hosted Livepatch Server redirects HTTP traffic to HTTPS. When TLS is used, certificate verification cannot be disabled in the client.

The Livepatch Client can connect to the hosted Livepatch Server or an on-premises server through HTTPS proxies. See the [proxy configuration guide](/client/how-to-guides/configuration/configure-proxy.md) for instructions on configuring proxy communication.

The Livepatch Client can also be configured to enforce TLS for all patch downloads via the `tls-patch-download` configuration option (enabled by default). When connecting to Canonical's hosted service, the server always provides an `https` URL, ensuring patch downloads occur over TLS.

See the [Livepatch Client configuration reference](/client/reference/platform/configuration-options.md) for details on `ca-certs` and `tls-patch-download`.

## Cryptographic mechanisms exposed to users

Administrators can configure the following TLS-related options in the Livepatch Client:

- **Custom CA certificates (`ca-certs`)**: Accepts PEM-encoded X.509 root CA certificates, which are appended to the host's trusted CA pool when verifying the Livepatch Server or proxy TLS certificates.
- **HTTPS proxies (`https-proxy`, `http-proxy`, `no-proxy`)**: Routes client traffic through an HTTPS or HTTP proxy.
- **TLS patch downloads (`tls-patch-download`)**: Enabled by default (`true`), enforcing `https://` for patch download URLs.

See [Livepatch Client configuration options](/client/reference/platform/configuration-options.md) and [How to configure proxies](/client/how-to-guides/configuration/configure-proxy.md) for usage details.

## Packages providing cryptographic functionality

The Livepatch Client statically links the following Go packages:

- **Go standard library** (statically linked into the snap binary):
  - [`crypto/sha256`](https://pkg.go.dev/crypto/sha256) : SHA-256 patch integrity hashing
  - [`crypto/tls`](https://pkg.go.dev/crypto/tls) : TLS 1.2+ client transport
  - [`crypto/x509`](https://pkg.go.dev/crypto/x509) : X.509 certificate parsing and chain verification
  - [`encoding/pem`](https://pkg.go.dev/encoding/pem) : Decoding PEM-encoded certificates
- **External Go module**:
  - [`github.com/smallstep/pkcs7`](https://github.com/smallstep/pkcs7) (from the Go module ecosystem, statically linked into the snap binary) : Parsing and verifying PKCS#7 kernel module signatures

## Encrypting data at rest

The Livepatch Client does not encrypt its local files (tokens, configuration, state, downloaded patches, and security logs in `$SNAP_COMMON` and `$SNAP_DATA`). To protect data at rest, enable full-disk encryption (such as LUKS) on the host machine and restrict privileged (`root`) access. See [Manage data at rest](/client/how-to-guides/security/manage-data-at-rest.md).

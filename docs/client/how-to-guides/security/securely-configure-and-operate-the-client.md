---
myst:
  html_meta:
    description: "How to harden and securely operate the Livepatch Client, including the pre-deployment checklist, initial secure configuration, operational best practices, and resetting to defaults."
---


(client-how-to-guides-how-to-securely-configure-and-operate-the-livepatch-client)=

# How to harden and securely operate the Livepatch Client

The Livepatch Client runs inside a strictly confined snap (`canonical-livepatch`), which limits its host access to the specific interfaces defined in its snap manifest. This guide covers the pre-deployment checklist, initial secure configuration, hardening and operational practices, and resetting configuration to defaults.

## Pre-deployment checklist

Before enabling the Livepatch Client on a machine, verify the following:

- **Snap channel**: The `canonical-livepatch` snap is installed from the [latest/stable channel](https://snapcraft.io/canonical-livepatch). See [Use the latest version](#use-the-latest-version).
- **Network access**: Outbound HTTPS (port `443`) is permitted to `livepatch.canonical.com` and `livepatch-files.canonical.com` (and `contracts.canonical.com` for the `pro` client if using Ubuntu Pro), or to your on-premises Livepatch Server over HTTPS. See [Livepatch Client firewall configuration](/client/reference/networking/network-requirements.md).
- **On-premises TLS**: If connecting to an on-premises Livepatch Server, TLS termination is configured on the server frontend and you have its PEM-encoded CA certificate chain ready.
- **Host access controls**: Privileged (`root`/`sudo`) access to the host is restricted, and full-disk encryption is enabled if local data-at-rest protection is required.

## Apply the initial configuration

1. If using an on-premises Livepatch Server with TLS, configure `remote-server`, `ca-certs`, and `tls-patch-download=true` (the default) **before** enabling the client:

   ```shell
   sudo canonical-livepatch config remote-server=https://livepatch.example.com
   sudo canonical-livepatch config ca-certs=@stdin < ca-chain.pem
   sudo canonical-livepatch config tls-patch-download=true
   ```

2. Enable the Livepatch Client using Ubuntu Pro or a standalone authorization token:

   ```shell
   sudo pro attach <PRO_TOKEN>
   sudo pro enable livepatch
   ```

   Or, for standalone/on-premises deployments via `canonical-livepatch enable`:

   ```shell
   sudo canonical-livepatch enable <TOKEN>
   ```

3. Verify the active configuration and client status:

   ```shell
   canonical-livepatch config
   canonical-livepatch status
   ```

## Use the latest version

The Livepatch Client snap must always be installed from the [latest/stable channel](https://snapcraft.io/canonical-livepatch). This channel serves the latest stable release of the snap, and all security updates are made available through this channel.

Use the following commands to check if the latest version of the Livepatch Client snap is installed on the system:

```shell
# Install yq if not already present
sudo snap install yq
# Check the version of canonical-livepatch in the latest/stable channel
snap info canonical-livepatch | yq '.channels.latest/stable' | awk '{print $1}'
# Check the version of canonical-livepatch installed in the system
snap info canonical-livepatch | yq '.installed' | awk '{print $1}'
```

If the versions do not match, update the Livepatch Client snap to the latest version:

```shell
sudo snap refresh canonical-livepatch --channel=latest/stable
```

## Enforce TLS for server and patch connections

- **Canonical hosted service**: Connects to `https://livepatch.canonical.com` over TLS 1.2 or higher by default.
- **On-premises Livepatch Server**: Always configure `remote-server` with an `https://` URL and supply your internal CA chain with `ca-certs`, as shown in [Apply the initial configuration](#apply-the-initial-configuration).

- **Patch downloads**: Keep `tls-patch-download` set to `true` (the default). Setting `tls-patch-download=false` permits unencrypted HTTP patch downloads from on-premises servers, exposing patch transfers to network interception.

## Protect tokens, configuration, and privileged access

- **Restrict `root` access**: Only `root` can modify configuration, trigger `enable`/`disable`/`refresh`, read `$SNAP_COMMON/livepatch-token/machine-token` (`0600`), or run `sudo canonical-livepatch status --show-secrets`.
- **Do not put credentials in proxy URLs**: Any local user can run `canonical-livepatch config` and `canonical-livepatch status` without `sudo`, because the public Unix socket (`$SNAP_DATA/livepatchd.sock`, `0666`) and the status file (`0644`) are accessible to non-root users. This includes the `http-proxy` and `https-proxy` values. Never embed usernames or passwords in those URLs on multi-user systems.
- **Protect attach tokens**: Avoid leaving attach tokens in shell history (`HISTCONTROL=ignorespace` or non-interactive provisioning) and restrict access to cloud-init user-data containing tokens.
- **Encrypt data at rest**: The client does not encrypt `$SNAP_COMMON` or `$SNAP_DATA`. Use host-level full-disk encryption (such as LUKS).

## Maintain timely patching and reboot awareness

- **Keep automatic checks enabled**: Keep `check-interval` at `60` minutes (or higher if required); setting `check-interval=0` disables automatic checks and leaves the running kernel unpatched until a manual `sudo canonical-livepatch refresh`.
- **Assess `patch-delay` and `cutoff-date`**: Using `patch-delay` or `cutoff-date` delays or blocks newer patches, extending CVE exposure.

## Configure the Livepatch Client

See the following how-to guides and configuration references to understand how to configure the Livepatch Client and the configuration options available:

1. [How to configure the Livepatch Client](/client/how-to-guides/configuration/configure-livepatch-client.md)
2. [Livepatch Client configuration options reference](/client/reference/platform/configuration-options.md)

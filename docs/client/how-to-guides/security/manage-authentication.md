---
myst:
  html_meta:
    description: "How to manage Livepatch Client authentication and tokens, including Ubuntu Pro resource tokens, standalone auth tokens, machine tokens, rotation, and token hygiene."
---

(client-how-to-guides-manage-authentication)=

# Manage authentication and identity

The Livepatch Client authenticates with the Livepatch Server using either an Ubuntu Pro resource token or an on-premises authorization token. After registration, the client stores a machine token locally for subsequent requests.

## Enable with Ubuntu Pro (recommended for hosted Livepatch)

On machines attached to Ubuntu Pro, the Ubuntu Pro client obtains a resource token from `contracts.canonical.com` and enables Livepatch automatically:

```shell
sudo pro attach <PRO_TOKEN>
```

If already attached, enable Livepatch with:

```shell
sudo pro enable livepatch
```

## Enable with an authorization token (on-premises or standalone)

For on-premises Livepatch Server deployments, obtain an authorization token from your server administrator and enable the client:

```shell
sudo canonical-livepatch enable <AUTH_TOKEN>
```

## Inspect the machine token

After registration, the client stores the machine token in `$SNAP_COMMON/livepatch-token/machine-token` (directory mode `0700`, file mode `0600`, owned by `root`).

To view the active token via the CLI, `root` privileges are required:

```shell
sudo canonical-livepatch status --show-secrets
```

Accessing `--show-secrets` emits an `authz_admin` (`Handler_status_secrets`) event in `$SNAP_COMMON/logs`.

## Rotate or revoke the machine token

To revoke the current machine token and register with a new token:

1. Disable the client:

   ```shell
   sudo canonical-livepatch disable
   ```

   This deletes the local machine token, client ID, and client info. For authorization-token deployments, it also deregisters the machine on the Livepatch Server. For Ubuntu Pro resource tokens, `sudo canonical-livepatch disable` clears only the local state; to update Ubuntu Pro or revoke the resource token, use `sudo pro disable livepatch` or revoke the contract attachment.

2. Re-enable with the new token:

   ```shell
   sudo canonical-livepatch enable <NEW_TOKEN>
   ```

## Consumer snap access

Authorized consumer snaps can read `$SNAP_COMMON/livepatch-token` through the read-only `machine-token` snap content slot (`canonical-livepatch-machine-token`). The `canonical-livepatch-server-admin` snap connects to this slot automatically because both snaps are published by Canonical. Only connect this interface manually to trusted snaps that require access to the machine token.

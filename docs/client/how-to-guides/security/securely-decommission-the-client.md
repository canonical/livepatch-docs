---
myst:
  html_meta:
    description: "How to securely decommission the client with Livepatch Client."
---


(client-how-to-guides-how-to-securely-decommission-the-livepatch-client)=

# How to securely decommission the Livepatch Client

The `canonical-livepatch` snap holds authentication credentials, configuration, state, downloaded patch payloads, and security logs during its lifecycle. This guide covers how to deregister the client, remove its snap and data, clean up host remnants, and handle logs and kernel state.

## Deregister and disable the client

Before removing the snap, disable the client so it deregisters from the server and deletes local credentials. Run only one of the following commands, depending on how Livepatch was enabled:

- **Livepatch enabled through Ubuntu Pro** (`pro enable livepatch`, or `pro status` lists Livepatch as `enabled`): run `pro disable livepatch`. This runs `canonical-livepatch disable` and also marks Livepatch as disabled in Ubuntu Pro, so the two stay in sync.

  ```shell
  sudo pro disable livepatch
  ```

- **Livepatch enabled with a standalone or on-premises authorization token**: run `canonical-livepatch disable` directly.

  ```shell
  sudo canonical-livepatch disable
  ```

Both commands disable the client, but neither removes the snap. The disable step deletes the local `machine-token`, client ID, and client info, and deregisters non-resource tokens from the Livepatch Server. Configuration, downloaded payloads, and logs remain until the snap is removed. If your deployment uses an on-premises Livepatch Server, also revoke or clean up the machine's registration on the server if required by your retention policy.

Already-applied livepatch kernel modules remain loaded in the running kernel until the system reboots; manually unloading livepatch modules is not recommended. Reboot the machine when convenient to clear them.

## Remove the snap and data snapshots

Decommissioning the snap data requires deleting the snap and any remnant data snapshots that `snapd` has created. The following steps outline how to accomplish this:

1. Remove and delete the snap. Running this command unmounts the snap and removes all snap data under `/var/snap/canonical-livepatch/` (`$SNAP_COMMON` and `$SNAP_DATA`) and `/home/<username>/snap/canonical-livepatch/`. However, **a copy of the snap data is retained as a snapshot for 30 days**. This snapshot can be restored or manually retrieved.

   ```shell
   sudo snap remove canonical-livepatch
   ```

2. To remove and **delete a snap without creating any new data snapshots**, use the `--purge` flag with the `snap remove` command. While this removes the snap data and does not create any new snapshots, previously created snapshots are not deleted.

   ```shell
   sudo snap remove --purge canonical-livepatch
   ```

3. Any remnant data snapshots of the `canonical-livepatch` snap can be found and deleted in a two-step process.

   Find the snapshots:

   ```shell
   sudo snap saved canonical-livepatch
   ```

   If any snapshots exist for the `canonical-livepatch` snap, running the command displays the snapshot IDs under the `Set` column. The snapshot IDs can then be used to delete the snap data snapshots.

   For example, if there are three existing snapshots for the `canonical-livepatch` snap with IDs `1`, `2`, and `3`, run the following command to delete the snapshots:

   ```shell
   printf "%s\n" 1 2 3 | xargs -I {} sudo snap forget {} canonical-livepatch
   ```

## Remove host and provisioning remnants

Check for and remove any host-level configuration created outside the snap:

- Delete `/var/local/canonical_livepatch_mode` if present.
- Remove any `canonical_livepatch_mode` kernel command-line parameter from your bootloader configuration.
- Remove or rotate any attach tokens stored in cloud-init user-data or automation secrets.

## Decommission the snap logs

The `canonical-livepatch` snap produces security logs in `$SNAP_COMMON/logs` and application logs in `systemd-journald`:

- **Security logs** (`$SNAP_COMMON/logs`) are deleted when you remove the snap and forget its snapshots as described above.
- **Application logs** are interleaved with other system logs in `systemd-journald` (inspect with `journalctl --directory=/var/log/journal -u snap.canonical-livepatch.canonical-livepatchd.service`) and cannot be selectively purged without affecting other system logs. They are removed automatically when `journald` rotates and vacuums logs according to your host configuration. See the [journald service](https://man7.org/linux/man-pages/man8/systemd-journald.service.8.html) and [journald configuration](https://man7.org/linux/man-pages/man5/journald.conf.5.html) manpages.

## Data export, third-party retention, and end-of-support impact

- **Data export**: The Livepatch Client stores machine-specific operational state and patch payloads rather than user-authored data, so data export is not applicable.
- **Remote and third-party data**: Machine status reports and registration records transmitted to Canonical's hosted Livepatch service or an on-premises Livepatch Server remain subject to the server's retention policy.
- **Client end-of-support notifications and impact**: Support updates and security notices for the Livepatch Client are published through the `latest/stable` snap channel, [Livepatch Client release notes](/release-notes/client/index.md), and [Livepatch Announcements on Ubuntu Discourse](https://discourse.ubuntu.com/tags/c/project/livepatch/82/announcement/199). Once a machine is decommissioned or its client reaches end of support, it no longer receives client security updates or live kernel patches.
- **Kernel livepatch end-of-support notifications and impact**: Livepatch provides patches for each supported kernel for its 9-13 month support window (see [Kernels covered by Livepatch](/client/reference/platform/supported-kernels.md)). When a running kernel reaches the end of its Livepatch SRU window or kernel-series end of life (EOL), `canonical-livepatch kernel-upgrade-required` and the message of the day (MOTD) display a kernel upgrade and reboot notice (see [Kernel upgrade recommendation](/client/reference/platform/kernel-upgrade-recommendation.md)), and continued protection requires applying standard kernel package updates and rebooting.
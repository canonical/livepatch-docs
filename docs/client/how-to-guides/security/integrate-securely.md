---
myst:
  html_meta:
    description: "How to integrate the Livepatch Client securely with on-premises servers, proxies, cloud-init, and consumer snaps while minimizing network and system interference."
---

(client-how-to-guides-integrate-securely)=

# Integrate the Livepatch Client securely with other services

The Livepatch Client integrates with upstream Livepatch servers, network proxies, provisioning tools, and authorized consumer snaps. Follow these practices to keep integrations secure and avoid disrupting other services.

## Connect supporting services securely

- **On-premises Livepatch Server**: Always configure `remote-server` with an `https://` URL, supply your private CA chain via `ca-certs`, and keep `tls-patch-download` set to `true`. See [Set up TLS for Livepatch on-premises](/server/how-to-guides/security/setup-tls.md#configure-the-livepatch-client-with-tls).
- **HTTP and HTTPS proxies**: Configure `http-proxy`, `https-proxy`, and `no-proxy` instead of relying on global `/etc/environment` changes where isolation is needed. Avoid embedding credentials in proxy URLs. See [How to configure proxies](/client/how-to-guides/configuration/configure-proxy.md).
- **Cloud-init**: When enabling Livepatch via cloud-init, restrict access to instance metadata and user-data so attach tokens are not exposed to unprivileged users. See [How to enable and configure with cloud-init](/client/how-to-guides/configuration/enable-and-configure-the-livepatch-client-with-cloud-init.md).
- **Consumer snaps**: The `canonical-livepatch` snap provides a read-only `machine-token` content slot (`canonical-livepatch-machine-token`). The `canonical-livepatch-server-admin` snap connects to this slot automatically because both snaps are published by Canonical. Only connect this slot manually to trusted snaps that require access to the machine token.

## Minimize interference with other services

- **APT, `unattended-upgrades`, and `update-notifier`**: By default (`reboot-notification-policy=livepatch-aware`), the client installs `/etc/apt/apt.conf.d/20canonical-livepatch` and `/etc/kernel/postinst.d/livepatch-kernel-installed` hooks that remove `/var/run/reboot-required` and `/var/run/reboot-required.pkgs` after kernel upgrades if Livepatch proves the applied patch covers all relevant CVEs fixed by the newly installed kernel (and no other packages require a reboot). Because `unattended-upgrades` (for automatic reboots) and `update-notifier` rely on `/var/run/reboot-required`, set `sudo canonical-livepatch config reboot-notification-policy=livepatch-agnostic` or disconnect the `etc-apt-conf-d`, `etc-kernel-postinst-d`, and `boot-grub` snap plugs, if you want those services to handle reboot notices independently. See [How to configure the reboot notification policy](/client/how-to-guides/configuration/configure-reboot-notification-policy.md).
- **MOTD (`update-motd`)**: The snap installs `/etc/update-motd.d/99-livepatch-kernel-upgrade-required` via the `etc-update-motd-d` plug to display kernel upgrade and Livepatch coverage notices at login. To disable this integration, run `sudo snap disconnect canonical-livepatch:etc-update-motd-d` (or set `reboot-notification-policy=livepatch-agnostic` to suppress coverage-only notices).
- **On-premises server and network load**: The client enforces a minimum non-zero `check-interval` of `60` minutes (`0` enables manual-only refresh). For large fleets sharing an on-premises Livepatch Server or constrained links, increase `check-interval` to reduce concurrent check-in load as required.

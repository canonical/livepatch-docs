---
myst:
  html_meta:
    description: "How to manually trigger, schedule, postpone, and verify security updates for both the Livepatch Client snap and live kernel patches."
---

(client-how-to-guides-get-security-updates)=

# Get security updates

Security updates apply to both the Livepatch Client snap (`canonical-livepatch`) and the live kernel patches delivered to the running kernel.

## Livepatch Client snap updates

By default, `snapd` checks the `latest/stable` channel four times a day and automatically refreshes the `canonical-livepatch` snap when a new release is available.

### Manually update the client snap

```shell
sudo snap refresh canonical-livepatch --channel=latest/stable
```

### Postpone or schedule client snap updates

You can schedule or postpone snap refreshes using `snapd` refresh controls:

- Hold updates temporarily, for example for 24 hours:

  ```shell
  sudo snap refresh --hold=24h canonical-livepatch
  ```

- Hold updates indefinitely:

  ```shell
  sudo snap refresh --hold canonical-livepatch
  ```

- Resume automatic updates:

  ```shell
  sudo snap refresh --unhold canonical-livepatch
  ```

For scheduling options (`refresh.timer`), see the [snap documentation on managing updates](https://snapcraft.io/docs/how-to-guides/manage-snaps/manage-updates/#refresh-update-control).

```{warning}
Postponing or disabling automatic snap refreshes delays security fixes for the Livepatch Client and its dependencies, leaving systems exposed to known vulnerabilities.
```

### Verify a client snap update

Run `snap info canonical-livepatch` and confirm that the `installed:` version matches the `latest/stable` channel version.

## Live kernel patch updates

By default, the Livepatch Client checks for new live kernel patches every 60 minutes (`check-interval: 60`) and applies them automatically.

### Manually trigger a patch check

```shell
sudo canonical-livepatch refresh
```

### Postpone or control patch application

To control when patches are applied:

- [Control when live patches are applied](/client/how-to-guides/configuration/control-when-live-patches-are-applied.md) with a delay (`patch-delay`) or a fixed cut-off date (`cutoff-date`).
- Switch to manual patch checks only by setting `check-interval=0`, or use `canonical_livepatch_mode` (`no-apply` or `no-refresh`). See [How to disable the Livepatch Client](/client/how-to-guides/installation/disable-client.md).

```{warning}
Delaying patches, freezing `cutoff-date`, or disabling automatic checks leaves the running kernel exposed to high and critical CVEs until patches are manually applied or the kernel is upgraded and rebooted.
```

### Verify applied live patches

Run `canonical-livepatch status --verbose` to confirm `patch state: ✓ all applicable live kernel patch modules applied`, inspect the `patch version` (which maps to [Livepatch Security Notices](https://ubuntu.com/security/notices)), and view the list of mitigated CVEs.

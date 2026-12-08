---
myst:
  html_meta:
    description: "How to configure, inspect, forward, and alert on Livepatch Client security and application logs, including opt-out behavior and risks."
---

(client-how-to-guides-configure-logging-and-monitoring)=

# Configure logging and monitoring

The Livepatch Client emits two log streams: structured JSON security events in `$SNAP_COMMON/logs` and operational application logs via `systemd-journald`. See [Logging schema](/client/reference/platform/logging-schema.md) for the security log format and event identifiers.

## Inspect logs locally

- **Security log file** (requires `root` by default):

  ```shell
  sudo tail -f /var/snap/canonical-livepatch/common/logs
  ```

- **Daemon journal** (access depends on the host's journal permissions):

  ```shell
  journalctl -u snap.canonical-livepatch.canonical-livepatchd.service -f
  ```

  The journal normally contains application logs. If the daemon cannot open the security log file, it writes structured security events to the journal instead. The host's journal permissions also apply to those events.

## Configure application log verbosity

Set `log-level` to control the verbosity of application logs sent to `systemd-journald`. Supported values are `debug`, `info`, `notice`, `warning` (default), and `error`:

```shell
sudo canonical-livepatch config log-level=info
```

Application logs can contain sensitive information from URLs or error messages, even at the default log level. Avoid embedding credentials in configuration options, including proxy URLs, and restrict access to both application and security logs.

## Forward logs and configure alerts

Configure your host's log shipper to forward the security log file and the Livepatch daemon's journal entries to a central log aggregator or SIEM. Records that have already reached the destination remain available off-host if the source host is compromised or its disk is lost.

Grant the collector read access to the root-owned `/var/snap/canonical-livepatch/common/logs` file and access to the system journal. Select journal entries from `snap.canonical-livepatch.canonical-livepatchd.service`. Parse JSON records from the security log file and JSON messages with `type: security` from the daemon's journal, so alert rules also work when security events fall back to the journal.

Recommended SIEM alerts on security log `event` values:

- `authn_patch_hash_mismatch`: The downloaded patch archive's SHA-256 checksum did not match the expected value.
- `authn_patch_hash_fail`: The download or verification operation failed, for example because of an HTTP or local file error. Check the application logs for the cause.
- `authn_login_fail` or `authz_fail`: Each event records one failure. Configure a threshold and a time window in your SIEM to alert on repeated failures. An `authz_fail` event can also mean the client was not enabled.
- `authz_admin` with `detail` set to `Handler_admin_disable`, `Handler_updated_config`, or `Handler_status_secrets`: The client was disabled, its configuration changed, or an administrator requested status that includes secrets. The security event does not contain any secrets.

## Opt out of logging and associated risks

- **Security logs**: Structured security logging remains enabled while the daemon runs and is not affected by `log-level`, even when events go to the journal. Filtering out security events in the collector can leave gaps in the audit trail.
- **Application logs**: Raising `log-level` to `error` suppresses `warning`, `notice`, `info`, and `debug` messages. Doing so makes troubleshooting patch failures and detecting operational anomalies harder.

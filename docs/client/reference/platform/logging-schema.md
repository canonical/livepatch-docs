---
myst:
  html_meta:
    description: "Reference for Livepatch Client structured security log fields, event identifiers, log locations, and application logging."
---

(client-reference-logging-schema)=

# Logging schema

The Livepatch Client daemon (`canonical-livepatchd`) writes structured JSON security records to `$SNAP_COMMON/logs` (`/var/snap/canonical-livepatch/common/logs`, mode `0600`). If the daemon cannot open the security log file, it falls back to writing security records to `stdout` (`systemd-journald`).

Separate from the security log, operational application logs are written to `stdout` with `systemd-journald` priority prefixes (`<n>`) and captured by `systemd-journald` under `snap.canonical-livepatch.canonical-livepatchd.service`. Application log verbosity is controlled by the `log-level` configuration option (default `warning`). Neither log stream automatically redacts sensitive values; restrict access to logs and avoid placing credentials in configuration options such as proxy URLs.

## Example security log record

```json
{
  "datetime": "2026-01-01T12:00:00.000000000Z",
  "level": "INFO",
  "msg": "Enabled Daemon Authorized",
  "type": "security",
  "appid": "daemon.Daemon",
  "event": "authn_login_success",
  "detail": "Daemon_enable_success",
  "description": "enabled livepatch daemon with token."
}
```

## Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `datetime` | String | Timestamp in RFC 3339 / ISO 8601 format. |
| `level` | String | Severity (`INFO`, `WARN`, `ERROR`). |
| `msg` | String | Short human-readable summary of the event. |
| `type` | String | Event classification; always `security` for records in `$SNAP_COMMON/logs`. |
| `appid` | String | Emitting component, such as `daemon.Daemon`, `daemon.Handlers`, `livepatch.Patch`, or `monitoring.PatchApplicationMonitor`. |
| `event` | String | Machine-readable event category identifier. |
| `detail` | String | Specific sub-event identifier for the action or failure reason. |
| `description` | String | Human-readable description of what occurred. |

## Security event identifiers

| Event identifier | Representative `detail` values | Meaning |
| --- | --- | --- |
| `authn_login_success` | `Daemon_enable_success`, `Handler_enable_success` | Client registration or token authentication succeeded. |
| `authn_login_fail` | `Daemon_enable_authToken_fail`, `Daemon_enable_machineToken_fail`, `Handler_enable_fail` | Client registration or token validation failed. |
| `authn_token_created` | `Daemon_machineToken_created` | A machine token was created and stored locally. |
| `authn_token_revoked` | `Daemon_disable_success` | The machine token was revoked during disablement. |
| `authn_token_delete` | `Handler_disable_success` | The local machine token was removed on disable. |
| `authn_token_reuse` | `Handler_enable_fail_already_enabled` | An enable request was rejected because the machine is already enabled. |
| `authn_patch_hash_success` | `Daemon_patch_authn_succeeded` | Downloaded patch archive SHA-256 checksum matched. |
| `authn_patch_hash_mismatch` | `Daemon_patch_authn_hash_mismatch` | Downloaded patch archive SHA-256 checksum did not match expected value. |
| `authn_patch_hash_fail` | `Daemon_patch_authn_failed` | Patch archive checksum verification failed. |
| `authz_fail` | `Daemon_refresh_auth_fail`, `Daemon_refresh_auth_patch_fail`, `Daemon_latestPatch_auth_fail`, `Daemon_refresh_client_info_failed`, `Handler_auth_fail`, `Handler_refresh_auth_fail` | An operation was rejected because the client was not enabled or authorized. |
| `authz_patch_download_success` | `Daemon_latestPatch_auth_success` | Client was authorized to download the latest patch. |
| `authz_admin` | `Handler_admin_enable`, `Handler_admin_disable`, `Handler_status_secrets`, `Handler_refresh_authorized`, `Handler_refresh_complete`, `Handler_updated_config`, `Handler_update_config_error` | Privileged administrative action (`enable`, `disable`, `status --show-secrets`, manual `refresh`, or `config` change). |
| `sys_startup` | `daemon_started` | Livepatch daemon started. |
| `sys_shutdown` | `daemon_shutdown_complete`, `context_canceled`, `os_<signal>` | Livepatch daemon stopped or received a shutdown signal. |
| `sys_restart` | `configuration_changed`, `daemon_detected_restart` | Daemon restarted due to configuration change or recovery. |
| `sys_kernel_change` | `daemon_detected_kernel_change` | System booted into a different kernel version. |
| `sys_signal_sighup`, `sys_signal_sigusr1`, `sys_signal_sigusr2` | `os_SIGHUP`, `os_SIGUSR1`, `os_SIGUSR2` | Daemon received a reload, statistics, or memory-profile signal. |
| `sys_monitor_start` | `kernel_log_monitor_started`, `patch_application_monitoring_started` | Kernel log or patch-application monitoring started. |
| `sys_monitor_finish` | `kernel_log_monitor_finished`, `patch_application_monitoring_finished` | Kernel log or patch-application monitoring finished. |
| `loaded_patch_module_confirmed` | `loaded_patch_module_confirmed` | Kernel reported successful insertion of the patch module. |
| `loaded_patch_module_not_confirmed` | `loaded_patch_module_not_confirmed` | Kernel had not yet reported successful insertion after loading. |
| `loaded_patch_caused_bug` | `loaded_patch_caused_bug` | Kernel reported `BUG()` after inserting the patch module. |

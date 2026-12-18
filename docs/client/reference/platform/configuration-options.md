---
myst:
  html_meta:
    description: "Configuration reference for the Livepatch Client, including proxy settings, server URL, check intervals, and TLS enforcement options."
---

(client-reference-livepatch-client-configuration-options)=

# Livepatch Client configuration options

The following configuration options are available for the Livepatch Client. See the [how-to guide on configuring the Livepatch Client](/client/how-to-guides/configuration/configure-livepatch-client.md) for instructions on applying these settings.

| Key | Data type | Description | Default value | Security impact |
| --- | --------- | ----------- | ------------- | --------------- |
| `http-proxy` | string | Value passed as `HTTP_PROXY`. Overrides `/etc/environment`. | Empty | Visible to local users through the public socket (`canonical-livepatch config`); avoid embedding credentials in proxy URLs. |
| `https-proxy` | string | Value passed as `HTTPS_PROXY`. Overrides `/etc/environment`. | Empty | Visible to local users through the public socket (`canonical-livepatch config`); avoid embedding credentials in proxy URLs. |
| `no-proxy` | string | Value passed as `NO_PROXY`. Overrides `/etc/environment`. | Empty | Controls which hosts bypass configured proxies. |
| `remote-server` | string | URL of the Livepatch Server. | `https://livepatch.canonical.com` | Using an `http://` URL for an on-premises server disables TLS encryption in transit. |
| `ca-certs` | string | Custom CA root certificates encoded as PEM. | Empty | Adds trusted root CAs to the client's TLS verification pool for server and proxy connections. |
| `dial-timeout` | string | Timeout for opening TCP connections. Allowed units: `s`, `m`, `h`. | `12s` | Very short timeouts can prevent patch checks and downloads from completing. |
| `check-interval` | integer | Interval in minutes between patch checks. Minimum `60`. Set to `0` to disable automatic checks. | `60` | Setting `0` disables automatic patch checks, leaving the kernel unpatched until manual refresh. |
| `log-level` | string | Log verbosity. One of `debug`, `info`, `notice`, `warning`, `error`. | `warning` | `error` omits warning/info operational logs; `debug` increases verbosity. |
| `tls-patch-download` | boolean | Require TLS (`https://`) for all patch downloads. | `true` | Setting `false` permits unencrypted HTTP patch downloads from on-premises servers. |
| `reboot-notification-policy` | string | Controls whether the client removes a pending reboot notice after a kernel update. `livepatch-aware` removes it when Livepatch covers the next boot kernel's CVEs. `livepatch-agnostic` never removes it. See [how to configure the reboot notification policy](/client/how-to-guides/configuration/configure-reboot-notification-policy.md). | `livepatch-aware` | None |
| `cutoff-date` <sup>1</sup> | string | RFC 3339 date in the past. Patches released after this date are not installed. | Empty | Prevents newer patches from being applied, leaving newer kernel CVEs unpatched. |
| `patch-delay` <sup>1</sup> | string | Duration to wait before a newly released patch is applied. Allowed units: `s`, `m`, `h`, `d`, `w`. | `0` | Delays patch application, extending the window of exposure to newly patched CVEs. |

<sup>1</sup> For Canonical's hosted Livepatch service (`remote-server` unchanged), these options require a paid Ubuntu Pro subscription.

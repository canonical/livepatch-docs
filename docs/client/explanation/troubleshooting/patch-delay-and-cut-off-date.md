---
myst:
  html_meta:
    description: "Understand how patch delay and cut-off dates affect live patch availability and how to identify blocked security fixes."
---

(client-explanation-what-is-patch-cut-off-date)=

# Patch delay and cut-off date

Livepatch can defer new patches to give you time to test them before rolling them out to the rest of your fleet. The two settings differ in when a patch becomes eligible:

- **Patch delay (`patch-delay`)** is a rolling window. Each patch becomes eligible once the configured duration has passed since its release to stable. A 24-hour delay gives you a day to test each release without having to change the setting.
- **Patch cut-off date (`cutoff-date`)** is a fixed limit. Patches released after the configured date remain ineligible for application until you move or clear the date. Patches released on or before that date can still be applied.

The use of these settings is recommended only for groups of systems that require a high level of reproducibility and synchronized updates. Delaying the application of high and critical security patches leaves the exploit window of a known vulnerability open until the patch is applied.

To configure either setting, see [Control when live patches are applied](/client/how-to-guides/configuration/control-when-live-patches-are-applied.md).

## Availability

Both settings require a paid Ubuntu Pro subscription on Canonical's hosted Livepatch service. They are also available with an on-premises Livepatch Server, which requires Livepatch Client version 11.1.1 or later.

The settings were introduced in the following Livepatch Client versions:

- `cutoff-date`: 10.11.0 or later.
- `patch-delay`: 10.11.0 or later.

## Excluded CVE fixes

Livepatch Client version 10.15.0 or later is required to see excluded CVE fixes. When the server reports which settings blocked newer patches and which fixes were excluded, `canonical-livepatch status --verbose` shows a `KERNEL PATCHES BLOCKED` warning. It names the blocking settings and lists the excluded CVEs with their related Livepatch Security Notices (LSNs) and publication times, when available.

Example output when `cutoff-date` blocks newer patches:

```text
[!] KERNEL PATCHES BLOCKED: SECURITY RISK DETECTED
The latest patches for your kernel have been blocked by current configuration.
An older patch has been installed instead.
Run "canonical-livepatch config" and review the values for cutoff-date to check if they are still relevant.
BLOCKED SECURITY UPDATES AS OF 2025-03-27 00:00:00 +0000 UTC:
CVE ID                 Published                      Related LSN
UBUNTU-CVE-2024-26800  2024-12-19 11:12:01 +0000 UTC  LSN-0108-1
UBUNTU-CVE-2024-26921  2024-12-19 11:12:01 +0000 UTC  LSN-0108-1
UBUNTU-CVE-2024-26960  2024-12-19 11:12:01 +0000 UTC  LSN-0108-1
UBUNTU-CVE-2024-27398  2024-12-19 11:12:01 +0000 UTC  LSN-0108-1
UBUNTU-CVE-2024-38630  2024-12-19 11:12:01 +0000 UTC  LSN-0108-1
UBUNTU-CVE-2024-43882  2024-12-19 11:12:01 +0000 UTC  LSN-0108-1
UBUNTU-CVE-2024-50264  2024-12-19 11:12:01 +0000 UTC  LSN-0108-1
UBUNTU-CVE-2024-26800  2025-02-20 10:11:03 +0000 UTC  LSN-0109-1
UBUNTU-CVE-2024-26921  2025-02-20 10:11:03 +0000 UTC  LSN-0109-1
UBUNTU-CVE-2024-38630  2025-02-20 10:11:03 +0000 UTC  LSN-0109-1
UBUNTU-CVE-2024-43882  2025-02-20 10:11:03 +0000 UTC  LSN-0109-1
UBUNTU-CVE-2024-50264  2025-02-20 10:11:03 +0000 UTC  LSN-0109-1
UBUNTU-CVE-2024-53103  2025-02-20 10:11:03 +0000 UTC  LSN-0109-1
UBUNTU-CVE-2023-52880  2025-03-26 09:20:22 +0000 UTC  LSN-0110-1
UBUNTU-CVE-2024-38558  2025-03-26 09:20:22 +0000 UTC  LSN-0110-1
UBUNTU-CVE-2024-53104  2025-03-26 09:20:22 +0000 UTC  LSN-0110-1
UBUNTU-CVE-2024-53140  2025-03-26 09:20:22 +0000 UTC  LSN-0110-1
UBUNTU-CVE-2024-56672  2025-03-26 09:20:22 +0000 UTC  LSN-0110-1
UBUNTU-CVE-2025-0927   2025-03-26 09:20:22 +0000 UTC  LSN-0110-1
```

If the client reports that no patches are available and suggests checking these settings, the settings may be the cause, but it is also possible that no patch exists for the running kernel.

## What happens if a patch has already been applied

Changing either setting does not unload a patch already applied to the running kernel. If the applied patch falls outside the new limit, the client logs a reboot warning. A system reboot is then required to remove an applied patch from the running kernel.

If the patch meets the configured limits, no action is required and it will remain applied.
---
myst:
  html_meta:
    description: "Reference listing the system information transmitted by the Livepatch Client to the configured Livepatch Server during periodic patch status checks."
---

(client-reference-data-sent-to-canonical)=

# Data sent by the Livepatch Client

The Livepatch Client sends periodic status requests to the configured Livepatch Server (Canonical's hosted service by default, or an on-premises server) to check for new patches. These requests are sent at a configurable interval (`check-interval`, every 60 minutes by default) and include the following information:

- System architecture
- CPU model
- Operating system codename (from `lsb-release`)
- Running kernel version and kernel build date
- Installed Ubuntu kernel packages (for example, `linux-image-6.8.0-48-generic`)
- Boot time and uptime
- Unique machine identifier, derived from `/etc/machine-id`
- Version and state of the currently applied live kernel patch, if any
- Time of the last server request
- Livepatch Client version
- Configured `cutoff-date` and `patch-delay` values, if set
- Additional system metadata (such as the hostname, when requested by server directives)

When querying fixed CVEs for kernel upgrade recommendations, the client also sends:

- Livepatch Client version
- Running kernel version
- Installed Ubuntu kernel packages and their source package names
- List of CVEs already mitigated by the currently applied live kernel patch

When a live kernel patch is applied, the client also sends monitoring pings containing:

- Unique machine identifier
- System architecture
- Running kernel version
- Livepatch Client version
- Applied live kernel patch version and state
- Ping type
- Uptime
- Patch application duration
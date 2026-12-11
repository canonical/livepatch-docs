---
myst:
  html_meta:
    description: "Livepatch documentation home. Comprehensive guides for Canonical's live kernel patching solution for Ubuntu."
---

# Livepatch Documentation

Canonical Livepatch patches high and critical Linux kernel vulnerabilities without requiring a system reboot, shrinking the window between the publication of a security fix and its application on running machines. Livepatch is part of the [Ubuntu Pro](https://ubuntu.com/pro) offering.

The Ubuntu Livepatch offering consists of the Livepatch Client, the Livepatch service hosted by Canonical, and an optional on-premises Livepatch Server. The client runs on each registered machine, periodically checks for available patches, and downloads, verifies, and installs them onto the running kernel.

Livepatch is built for critical infrastructure where unscheduled downtime is not acceptable. By applying live kernel patches for high and critical kernel vulnerabilities, upgrades can be scheduled at a convenient time without interrupting services.

Livepatch is used by system administrators, security teams, and platform operators who manage Ubuntu systems at scale. The on-premises server is designed for customers operating machines in network-restricted environments where connecting client instances to external servers is not permitted. It supports staged rollout policies, centralised patch distribution, and integration with air-gapped environments. To jump straight in, follow the tutorial to [enable Livepatch on your machine](https://ubuntu.com/tutorials/enable-the-livepatch-service).

---------

## In this documentation

### Getting started

- **Tutorials**: [Hosted service](https://ubuntu.com/tutorials/enable-the-livepatch-service) • {ref}`Livepatch on-prem <server-tutorial>`

### Deployment

- **Client**: {ref}`Ubuntu <client-how-to-guides-how-to-enable-the-livepatch-client>` • {ref}`Ubuntu Core <client-how-to-guides-how-to-enable-the-livepatch-client-on-ubuntu-core>` • {ref}`cloud-init <client-how-to-guides-how-to-enable-and-configure-the-livepatch-client-with-cloud-init>`
- **On-prem server**: {ref}`LXD <server-tutorial-livepatch-and-lxd>` • {ref}`MicroK8s <server-tutorial-getting-started-with-livepatch-on-prem-and-microk8s>` • {ref}`Snap <server-how-to-guides-getting-started-with-the-livepatch-server-snap>`
- **On-prem requirements**: {ref}`Machine resources <server-reference-machine-resources-for-livepatch-on-prem>` • {ref}`Network access <server-reference-livepatch-on-prem-network-access-requirements>`
- **CVE service**: {ref}`Snap <server-how-to-guides-getting-started-with-the-cve-service-snap>`

### Architecture

- **Kernel live patching**: {ref}`How it works <client-explanation-how-kernel-live-patching-works>` • {ref}`Patch lifecycle <client-explanation-patches-patch-lifecycle-from-cve-to-client-machines>` • {ref}`Patch installation <client-explanation-patches-patch-installation>`
- **On-prem server**: [System overview](/server/explanation/architecture/security-overview.md#system-overview)

### Features

- **Live kernel patches**: {ref}`Updates provided <client-explanation-what-kind-of-updates-will-be-provided-by-the-ubuntu-livepatch-service>` • {ref}`Updates not provided <client-explanation-what-kind-of-updates-are-not-provided-by-the-livepatch-service>` • {ref}`Update timing <client-explanation-when-should-i-expect-new-updates>` • {ref}`Kernels covered <client-reference-kernels-covered-by-livepatch>` • {ref}`Architectures <client-reference-which-are-the-supported-architectures>`
- **Security notices**: {ref}`LSN <client-explanation-livepatch-security-notices>` • [USN](https://ubuntu.com/security/notices) • {ref}`CVE ratings <client-explanation-how-do-you-rate-a-cve>`
- **Kernel upgrade recommendations**: {ref}`How they work <client-explanation-how-kernel-upgrade-recommendations-work>` • {ref}`When to reboot <client-explanation-do-i-need-to-reboot>` • {ref}`Notification policy <client-how-to-guides-how-to-configure-the-reboot-notification-policy>` • {ref}`Messages and status <client-reference-kernel-upgrade-recommendation>`
- **Staged rollout**: {ref}`On-prem tiers <server-reference-managing-patches-in-an-on-prem-livepatch-deployment>` • {ref}`Hosted tiers <client-explanation-what-are-livepatch-tiers>` • {ref}`Cut-off date <client-how-to-guides-how-to-use-a-patch-cut-off-date>`
- **Centralised patch distribution**: {ref}`Fetch patches <server-how-to-guides-how-to-fetch-patches-to-livepatch-on-prem-server>` • {ref}`Connect clients <server-how-to-guides-how-to-use-livepatch-client-with-an-on-prem-server>` • {ref}`Chain on-prem servers <server-how-to-guides-chain-on-prem-servers>` • {ref}`Sync filters <server-reference-patch-sync-filters>`
- **Machine reports**: {ref}`Machine states <server-how-to-guides-how-to-manage-livepatch-on-prem-fleet>` • {ref}`Patch health <server-how-to-guides-how-to-generate-livepatch-on-prem-patch-health-report>` • {ref}`Report settings <server-reference-machine-reports>`

### External integrations

- **Networking**: {ref}`Client firewall <client-reference-livepatch-client-firewall-configuration>` • {ref}`Client proxy <client-how-to-guides-how-to-configure-a-proxy-in-the-livepatch-client>` • {ref}`On-prem network access <server-reference-livepatch-on-prem-network-access-requirements>` • {ref}`On-prem proxy <server-how-to-guides-use-a-proxy-when-fetching-patches>`
- **Patch storage**: {ref}`Backends <server-reference-patch-storage>` • {ref}`AWS S3 <server-reference-livepatch-on-prem-with-aws-s3-patch-storage>` • {ref}`Azure Blob Storage <server-reference-livepatch-on-prem-with-azure-patch-storage>`

### Security

- **Security overview**: {ref}`Client <client-explanation-security-overview>` • {ref}`On-prem server <server-explanation-security-overview>` • {ref}`Patch security <client-reference-patch-security>`
- **Hardening**: {ref}`Client <client-how-to-guides-how-to-securely-configure-and-operate-the-livepatch-client>` • {ref}`On-prem checklist <server-how-to-guides-configure-livepatch-server-securely>` • {ref}`On-prem hardening <server-how-to-guides-harden-your-livepatch-server-deployment>` • {ref}`On-prem TLS <server-how-to-guides-how-to-setup-tls-for-livepatch-on-prem>` • {ref}`On-prem supporting services <server-how-to-guides-integrate-services-securely>`
- **Access control**: {ref}`Machine tokens <server-explanation-access-control>` • {ref}`Authentication <server-reference-livepatch-server-authentication>` • {ref}`Administration tool <server-how-to-guides-how-to-setup-livepatch-on-prem-server-administration-tool>`
- **Security lifecycle**: {ref}`Client <client-explanation-livepatch-client-security-lifecycle>` • {ref}`On-prem server <server-explanation-security-lifecycle>`
- **Data sent to Canonical**: {ref}`Client <client-reference-data-sent-to-canonical>` • {ref}`On-prem server <server-reference-data-sent-to-canonical-servers>`

### Lifecycle management

- **Configuration**: {ref}`Client <client-how-to-guides-how-to-configure-the-livepatch-client>` • {ref}`Client options <client-reference-livepatch-client-configuration-options>` • {ref}`On-prem options <server-reference-configuration>`
- **Upgrades**: {ref}`Client <client-explanation-livepatch-client-security-lifecycle>` • {ref}`On-prem server <server-how-to-guides-how-to-upgrade-a-livepatch-on-prem-deployment>` • {ref}`On-prem security updates <server-how-to-guides-get-security-updates-and-support>`
- **Migration**: {ref}`Snap <server-how-to-guides-migration-from-livepatch-server-reactive-machine-charm-to-the-on-prem-snap>` • {ref}`K8s charm <server-how-to-guides-migrating-from-the-livepatch-machine-charm-to-the-k8s-charm>` • {ref}`Machine charm <server-how-to-guides-migrate-to-the-new-machine-charm>`
- **Scaling**: {ref}`Scale out <server-how-to-guides-how-to-scale-out-a-livepatch-on-prem-deployment>` • {ref}`Chain on-prem servers <server-how-to-guides-chain-on-prem-servers>`
- **Observability**: {ref}`Overview <server-explanation-logging-and-monitoring>` • {ref}`Configure <server-how-to-guides-configure-logging-and-monitoring-for-livepatch-server>` • {ref}`Logging schema <server-reference-logging-schema>`
- **Backup and restore**: {ref}`Data at rest <server-how-to-guides-manage-data-at-rest>` • {ref}`Storage migration <server-reference-migrating-patch-storage>`
- **Troubleshooting**: {ref}`Client status <client-how-to-guides-how-to-check-the-livepatch-client-status>` • {ref}`Client not working <client-explanation-why-isnt-livepatch-working-on-my-machine>` • {ref}`Service access <client-explanation-i-cannot-access-the-livepatch-service>` • {ref}`Missing patches <client-explanation-why-was-there-no-livepatch-for-some-particular-high-or-critical-cve>` • {ref}`Unpatchable problems <client-explanation-what-happens-when-a-problem-occurs-that-cant-be-patched>`
- **Decommission**: {ref}`Client <client-how-to-guides-how-to-disable-the-livepatch-client>` • {ref}`Client data <client-how-to-guides-how-to-securely-decommission-the-livepatch-client>` • {ref}`On-prem server <server-how-to-guides-decommission-livepatch-server-securely>`

### Network-restricted environments

- **Air-gapped deployment**: {ref}`MicroK8s <server-tutorial-airgapped-livepatch-and-microk8s>` • {ref}`Snaps <server-tutorial-airgapped-livepatch-and-snap>`
- **Patches across an air gap**: {ref}`Patch uploader <server-how-to-guides-distribute-patches-offline>` • {ref}`Livepatch Downloader <server-how-to-guides-how-to-use-the-canonical-livepatch-downloader>`

---------

## How the documentation is organised

This documentation uses the [Diátaxis documentation structure](https://diataxis.fr/).

The [In this documentation](#in-this-documentation) section above is organised by topic, such as deployment, security, and lifecycle management. Each topic links to the relevant client and server pages.

The sidebar is organised by component, then by Diátaxis type:

- **{ref}`Client <client>`**: the Livepatch Client, which runs on every patched machine, whether it uses the hosted service or an on-prem server: {ref}`How-to guides <client-how-to-guides>` • {ref}`Reference <client-reference>` • {ref}`Explanation <client-explanation>`
- **{ref}`Server <server>`**: Livepatch on-prem, including air-gapped deployments and the CVE service: {ref}`Tutorial <server-tutorial>` • {ref}`How-to guides <server-how-to-guides>` • {ref}`Reference <server-reference>` • {ref}`Explanation <server-explanation>`

Within each component, tutorials take you step by step through a first deployment, how-to guides give steps for a practical goal, reference holds technical specifications, and explanation discusses background and design.

---------

## Project and community

Livepatch is a member of the Ubuntu family. It welcomes community contributions, suggestions, fixes and constructive feedback.

### Get involved

* [Get support](https://ubuntu.com/support/community-support)
* [Join the Discourse forum](https://discourse.ubuntu.com/c/project/livepatch/82)
* {ref}`Contribute to the documentation <contribute-to-docs>`

### Releases and policies

* {ref}`Release notes <release-notes>`
* [Our Code of Conduct](https://ubuntu.com/community/ethos/code-of-conduct)

### Commercial support

Support is available to customers with an [Ubuntu Pro](https://ubuntu.com/pro) subscription through the [Canonical support portal](https://portal.support.canonical.com/). See the {ref}`support <support>` page for more details. Thinking about using Livepatch for your next project? [Get in touch!](https://ubuntu.com/security/livepatch)

```{toctree}
:hidden:

self
Client <client/index.md>
Server <server/index.md>
```

```{toctree}
:hidden:

Release Notes <release-notes/index.md>
Contribute <contribute/index.md>
Support <support/index.md>
```

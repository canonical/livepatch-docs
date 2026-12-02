---
myst:
  html_meta:
    description: "Reference for Livepatch on-premises server configuration options, covering server, authentication, database, patch storage, sync, telemetry, and machine reporting settings."
---

(server-reference-configuration)=

# Configuration

This document provides the configuration options for the Livepatch Server for both Juju charm and snap deployments.

```{note}
The configuration below applies to the Livepatch Server operator charms and Server snap.
For reactive charm deployments — or if your deployment configuration differs from the options below — see the [migration guide from reactive charm to operator charm](/server/how-to-guides/deployment/migrate-from-reactive-charm-to-operator-charm.md).
```

## Setting configuration

Configuration methods differ depending on whether the Livepatch Server is deployed with Juju and charms, or as a standalone snap.

Default and example values are available on the respective [machine charm](https://charmhub.io/canonical-livepatch-server/configurations?channel=latest/stable) and [K8s charm](https://charmhub.io/canonical-livepatch-server-k8s/configurations?channel=latest/stable) configuration pages.

### Juju

The configuration keys in the table below map directly to the options exposed by the Livepatch charms, unless otherwise noted.

Assuming the Livepatch Server has been deployed with the alias `livepatch`, apply configuration changes with:

```
juju config livepatch <key>=<value>
# Example: enable basic authentication
juju config livepatch auth.basic.enabled=true
```

See the [Juju CLI configuration documentation](https://documentation.ubuntu.com/juju/latest/reference/juju-cli/list-of-juju-cli-commands/config/) for all available methods of applying configuration.

### Snap

The configuration keys in the table below map directly to the values accepted by the Livepatch Server snap. Prepend `lp.` to all keys when setting snap configuration.

Apply configuration changes with:

```
sudo snap set canonical-livepatch-server lp.<key>=<value>
# Example: enable basic authentication
sudo snap set canonical-livepatch-server lp.auth.basic.enabled=true
```

## Configuration options

The following sections describe the available configuration values.

### Server configuration

| Name | Description | Values |
| ---- | ----------- | ------ |
| `server.log-level` | Minimum emitted severity. Default: `info`. Higher thresholds discard security events; see the [logging guide](/server/how-to-guides/operations/configure-logging-and-monitoring.md#configure-the-log-level). | `debug`, `info`, `warn`, `error`, `fatal` |
| `server.redirect_downloads` | Whether to redirect patch download requests to the URL specified in `server.url-template`. | `bool` |
| `server.url-template` | Template URL for redirecting clients for patch downloads. Example: `https://my-file-server.com/{filename}`. | `string` |
| `server.server-address` | Listen address for the server. | `url` |
| `server.concurrency-limit` | Maximum number of requests processed at once. `0` disables request limiting. Default: `1000` for both charms, `200` for the standalone snap. | `integer` |
| `server.burst-limit` | Maximum number of requests being processed or queued. Takes effect only when greater than `server.concurrency-limit`: up to `burst-limit - concurrency-limit` requests then queue for at most 10 seconds. Otherwise, requests over `server.concurrency-limit` are rejected immediately with HTTP 503. Default: `1000` for both charms, `500` for the standalone snap. See [request-limit guidance](/server/how-to-guides/security/harden-your-deployment.md#configure-request-limits). | `integer` |
| `server.is-leader` | In multi-server deployments, determines whether this unit is the leader. Not available for charmed deployments. | `bool` |
| `server.is-hosted` | Enable configuration blocks specific to Canonical's hosted Livepatch configuration. | `bool` |

### Admin authentication

The following values configure authentication to the server's admin endpoints. Ubuntu SSO authentication has been removed; only Basic Auth is supported. The `auth.sso.*` keys below are retained for legacy configuration/migration reference and are ignored by the server.

- Basic Auth configuration accepts a comma-separated list of users. See the [admin tool setup guide](/server/how-to-guides/security/setup-administration-tool.md#password-authentication) for details.
- Basic Auth passwords must be bcrypt hashed.
- For both charms, prefer `auth.basic.users-secret` to keep password hashes out of ordinary Juju configuration output. Restrict secret access as well.

| Name | Description | Values |
| ---- | ----------- | ------ |
| `auth.basic.enabled` | Enable Basic Auth. | `bool` |
| `auth.basic.users` | Comma-separated `username:bcrypt-hash` pairs. For charm deployments, prefer the secret-backed option below. | `<user1>:<bcrypt-hash1>,<user2>:<bcrypt-hash2>` |
| `auth.basic.users-secret` | Juju secret URI for a secret whose `value` key contains the username-and-hash list. Takes precedence over `auth.basic.users` when set. Available for both charms, not the standalone snap. See the [configuration procedure](/server/how-to-guides/security/harden-your-deployment.md#secure-admin-credentials). | Juju secret URI |

#### Ubuntu SSO authentication (removed)

```{note}
Ubuntu SSO authentication has been removed. Use Basic Auth instead.
```

| Name | Description | Values |
| ---- | ----------- | ------ |
| `auth.sso.enabled` | Enable Ubuntu SSO authentication. | `bool` |
| `auth.sso.teams` | SSO authentication configuration listing authorised teams. | `https://launchpad.net/~team-1,https://launchpad.net/~team-2` |
| `auth.sso.url` | URL for SSO authentication. | `login.ubuntu.com` |
| `auth.sso.public-key` | Public key for the authentication server. Accepts a file path or an inline key. | `string` |

### Ubuntu Pro

The following values configure how the server interacts with the Ubuntu Pro backend (also referred to as the contracts server) for client authentication. These are relevant for Canonical's hosted Livepatch Server and airgapped deployments.

| Name | Description | Values |
| ---- | ----------- | ------ |
| `contracts.enabled` | Whether to connect to the contracts service. | `bool` |
| `contracts.url` | URL of the contracts server. | `string` |
| `contracts.user` | Basic Auth username for the contracts service. | `string` |
| `contracts.password` | Basic Auth password for the contracts service. | `string` |

### Database

The following values configure how the server interacts with its PostgreSQL database.

| Name | Description | Values |
| ---- | ----------- | ------ |
| `database.connection-string` | PostgreSQL connection string. Unavailable for charmed deployments (handled through Juju relations). | `string` |
| `database.connection-pool-max` | Maximum number of connections in the pool. | `int` |
| `database.connection-lifetime-max` | Maximum lifetime of a database connection. | `int` |
| `database.work-mem` | Maximum memory in MB available for each query operation. | `int` |

### InfluxDB

The following values configure how the server interacts with InfluxDB for sending aggregated KPIs.

| Name | Description | Values |
| ---- | ----------- | ------ |
| `influx.enabled` | Whether to enable InfluxDB KPI reporting (hosted). | `bool` |
| `influx.url` | URL of the InfluxDB server. | `string` |
| `influx.token` | Authentication token for InfluxDB. | `string` |
| `influx.bucket` | InfluxDB bucket to use. | `string` |
| `influx.ping_bucket` | Bucket for sending patch ping data, for example under a different retention policy. If empty, defaults to the value of `influx.bucket`. | `string` |
| `influx.organization` | InfluxDB organisation containing the bucket. | `string` |

### TimescaleDB

The following values configure how the server interacts with its TimescaleDB instance for storing time-series patch ping metrics. TimescaleDB runs as a PostgreSQL extension on a dedicated PostgreSQL instance, separate from the main database. TimescaleDB can be enabled alongside or as a replacement for InfluxDB for KPI metrics.

| Name | Description | Values |
| ---- | ----------- | ------ |
| `timescale-db.enabled` | Whether to enable the TimescaleDB store for KPI metrics. | `bool` |
| `timescale-db.connection-string` | Connection string for the TimescaleDB PostgreSQL instance. | `string` |
| `timescale-db.connection-pool-max` | Maximum number of connections in the pool (1–1000). | `int` |
| `timescale-db.connection-lifetime-max` | Maximum lifetime of a connection before it is recycled. | `duration` |
| `timescale-db.work-mem` | Maximum memory in MB available for each query operation. | `int` |
| `timescale-db.flush-timeout` | Duration the store waits before flushing buffered writes. Defaults to 1 minute if unset. | `duration` |

### Patch storage

The following values configure how the server manages patch storage. See the [patch storage how-to guide](/server/reference/patch-storage/index.md) for details.

| Name | Description | Values |
| ---- | ----------- | ------ |
| `patch-storage.type` | Storage backend type for on-premises patch synchronisation. | `oneof: filesystem, swift, postgres, s3, gcs, azure, ibm, oracle` |
| `patch-storage.filesystem-path` | Directory path for filesystem storage. | `string` |
| `patch-storage.swift-username` | Swift account username. | `string` |
| `patch-storage.swift-api-key` | Swift API key. | `string` |
| `patch-storage.swift-auth-url` | Swift authentication URL. | `string` |
| `patch-storage.swift-domain` | Swift domain. | `string` |
| `patch-storage.swift-tenant` | Swift tenant. | `string` |
| `patch-storage.swift-container` | Swift container bucket. | `string` |
| `patch-storage.swift-region` | Swift region. | `string` |
| `patch-storage.postgres-connection-string` | PostgreSQL connection string. Can be left blank in charmed deployments to use Juju relations. | `string` |
| `patch-storage.s3-bucket` | S3 bucket for storing patches. | `string` |
| `patch-storage.s3-endpoint` | S3 endpoint URL (only needed for non-AWS S3-compatible services, e.g. MinIO). | `string` |
| `patch-storage.s3-region` | AWS region for S3. | `string` |
| `patch-storage.s3-secure` | Whether to use secure transfers. | `bool` |
| `patch-storage.s3-use-path-style` | Whether to use path-style bucket addressing. Defaults to `false` (virtual-hosted-style); typically needs to be `true` for non-AWS S3-compatible services (e.g. MinIO, Ceph). | `bool` |
| `patch-storage.s3-access-key` | AWS access key (optional; defaults to the VM's ambient credentials, e.g. an EC2 instance role). | `string` |
| `patch-storage.s3-secret-key` | AWS secret key (optional; see `patch-storage.s3-access-key`). | `string` |
| `patch-storage.s3-assume-role-arn` | IAM role ARN to assume via STS, using the resolved credentials above (optional). | `string` |
| `patch-storage.s3-assume-role-duration` | How long an assumed role's STS session stays valid before it must be refreshed; only applies when `patch-storage.s3-assume-role-arn` is set. Defaults to `15m` when unset, which is AWS's minimum for `AssumeRole` (900 seconds). AWS STS rejects requests below this minimum or exceeding the target IAM role's `MaxSessionDuration` (1 hour by default, configurable up to 12 hours). | `string` |
| `patch-storage.gcs-bucket` | Google Cloud Storage bucket for storing patches. | `string` |
| `patch-storage.gcs-credentials-file` | Path to a service account JSON key file (optional; defaults to Application Default Credentials). When using the snap, the file must live inside the snap's common directory, for example `/var/snap/canonical-livepatch-server/common/gcs-key.json`. | `string` |
| `patch-storage.gcs-credentials-json` | Inline service account JSON key (optional; see `patch-storage.gcs-credentials-file`). When using the snap, pass the key JSON as a JSON-encoded string (for example `"$(jq -c . gcs-key.json)"`), since `snap set` otherwise parses it into an object. | `string` |
| `patch-storage.gcs-impersonate-service-account` | Email of a service account to impersonate, using the resolved credentials above (optional). | `string` |
| `patch-storage.azure-container` | Azure Blob Storage container for storing patches. | `string` |
| `patch-storage.azure-account-name` | Azure storage account name. Required in all authentication modes except when `patch-storage.azure-connection-string` is set (which already carries the account name). | `string` |
| `patch-storage.azure-account-key` | Azure storage account key (optional; defaults to a managed identity bound to the VM). | `string` |
| `patch-storage.azure-connection-string` | Azure storage connection string (optional alternative to account name/key). | `string` |
| `patch-storage.azure-tenant-id` | Entra ID tenant ID, for explicit service principal auth (optional; requires `patch-storage.azure-client-id` and `patch-storage.azure-client-secret`). | `string` |
| `patch-storage.azure-client-id` | Entra ID application (client) ID, for explicit service principal auth (optional). | `string` |
| `patch-storage.azure-client-secret` | Entra ID client secret, for explicit service principal auth (optional). | `string` |
| `patch-storage.azure-managed-identity-client-id` | Client ID of a user-assigned managed identity to use instead of the VM's system-assigned identity (optional). | `string` |
| `patch-storage.ibm-bucket` | IBM Cloud Object Storage bucket for storing patches. | `string` |
| `patch-storage.ibm-endpoint` | IBM Cloud Object Storage endpoint. | `string` |
| `patch-storage.ibm-region` | IBM Cloud Object Storage region. | `string` |
| `patch-storage.ibm-api-key` | IBM Cloud IAM API key (optional; defaults to the ambient VPC Instance Metadata Service). | `string` |
| `patch-storage.ibm-service-instance-id` | IBM COS resource instance ID, required when using `patch-storage.ibm-api-key`. | `string` |
| `patch-storage.ibm-trusted-profile-id` | Trusted profile ID to assume via the ambient VPC Instance Metadata Service (optional; defaults to the instance's default trusted profile). | `string` |
| `patch-storage.ibm-upload-trusted-profile-id` | Dedicated IAM Trusted Profile ID to assume when issuing temporary upload credentials for `livepatch-admin patch upload` (optional). Admin-tool-facilitated patch upload is not yet supported for IBM Cloud Object Storage. | `string` |
| `patch-storage.oracle-bucket` | OCI Object Storage bucket for storing patches. | `string` |
| `patch-storage.oracle-namespace` | OCI Object Storage namespace. | `string` |
| `patch-storage.oracle-region` | OCI region. | `string` |
| `patch-storage.oracle-config-file` | Path to an OCI config file (optional; defaults to instance principal authentication). | `string` |
| `patch-storage.oracle-profile` | Profile to use within `patch-storage.oracle-config-file` (optional). | `string` |
| `patch-storage.swift-temp-url-key` | OpenStack Swift account or container TempURL key, used to sign scoped, time-limited upload credentials for `livepatch-admin patch upload`. Because Swift never returns a previously set key, it must be provisioned out-of-band and configured here with the identical secret key (optional). | `string` |
| `patch-storage.upload-credential-ttl` | Duration that temporary, upload-only credentials issued by the server remain valid for cloud storage backends (`s3`, `gcs`, `azure`, `oracle`, `swift`) during `livepatch-admin patch upload` (optional; defaults to `15m`). Has no effect for `filesystem` and `postgres`, which route uploads through the authenticated server API. Admin-tool-facilitated patch upload is not yet supported for `ibm`. Note that GCS issues bearer tokens with a cloud-enforced fixed duration of ~1 hour regardless of this setting. | `string` |

### Patch cache

The following values configure the server's patch cache.

| Name | Description | Values |
| ---- | ----------- | ------ |
| `patch-cache.enabled` | Whether to enable patch caching for faster delivery. | `bool` |
| `patch-cache.cache-ttl` | Time-to-live for cached patches. | `string` |
| `patch-cache.cache-size` | Maximum size of the patch cache. | `int` |

### Patch sync

The following values configure how the server synchronises patches from an upstream server.

| Name | Description | Values |
| ---- | ----------- | ------ |
| `patch-sync.enabled` | Whether patch synchronisation is enabled. | `bool` |
| `patch-sync.id` | Unit ID. Not available in charmed deployments. | `string` |
| `patch-sync.minimum-kernel-version` | Minimum kernel version to download patches for, in `0.0.0` format. Example: `5.4.0` syncs `5.4.0` and above. | `string` |
| `patch-sync.architectures` | Comma-separated list of kernel architectures to download patches for. | `string` |
| `patch-sync.flavors` | Comma-separated list of kernel flavours to download patches for. | `string` |
| `patch-sync.interval` | Automatic synchronisation interval (for example `12h`). | `string` |
| `patch-sync.machine-count-strategy` | Strategy for reporting machine counts: `unit` reports exact counts; `bucket` reports bucketed counts using the following lower bounds: `[1-49]`, `[50-99]`, `[100-499]`, `[500-999]`, `[1000-1999]`, `[2000-4999]`, `[5000-9999]`, `[10000, ∞]`. | `oneof: unit, bucket` |
| `patch-sync.send-machine-reports` | Whether to send machine reports during synchronisation. | `bool` |
| `patch-sync.token` | Token for authenticating with an upstream Livepatch Server. For both charms, prefer `patch-sync.token-secret`. | `string` |
| `patch-sync.token-secret` | Juju secret URI for a secret whose `value` key contains the upstream synchronization token. Takes precedence over `patch-sync.token` when set. Available for both charms, not the standalone snap. | Juju secret URI |
| `patch-sync.upstream-url` | URL of the upstream server to pull patches from. | `string` |
 | `patch-sync.sync-tiers` | Whether to mirror the upstream tier structure and patch-to-tier assignments locally instead of synchronising a single tier. Enabling this removes existing local tiers and disables local tier management. When enabled, `patch-sync.upstream-tier` and `patch-sync.ingress-tier` are ignored. | `bool` |
 | `patch-sync.upstream-tier` | The tier requested from the upstream server when `patch-sync.sync-tiers` is `false`; defaults to `stable` when unset. For on-premises upstream servers, the sync token may restrict the tier that can be retrieved. | `string` |
| `patch-sync.ingress-tier` | The local tier into which synced patches are stored and served. Only used when `patch-sync.sync-tiers` is `false`; defaults to the first locally configured tier (for example `edge` or `stable`) when unset. | `string` |
| `patch-sync.proxy.enabled` | Whether to use a proxy when synchronising patches. | `bool` |
| `patch-sync.proxy.http` | HTTP proxy URL. | `string` |
| `patch-sync.proxy.https` | HTTPS proxy URL. | `string` |
| `patch-sync.proxy.no-proxy` | Comma-separated list of addresses to bypass the proxy. | `string` |

### Blocklist cache

The following values configure the server's patch blocklist cache.

| Name | Description | Values |
| ---- | ----------- | ------ |
| `patch-blocklist.enabled` | Whether to enable the blocklist cache. | `bool` |
| `patch-blocklist.refresh-interval` | Interval for refreshing the blocklist cache. | `string` |

### KPI reports

The following values configure how the server sends KPI reports. KPI reports require InfluxDB to be configured. KPIs include aggregated information on client machines such as client version and patch status.

| Name | Description | Values |
| ---- | ----------- | ------ |
| `kpi-reports.enabled` | Whether to enable KPI reporting. | `bool` |
| `kpi-reports.interval` | Interval for submitting KPI reports. | `string` |

### Machine reports

The following values configure the server's machine report behaviour. Machine reports are stored in PostgreSQL and capture information when clients check in.

| Name | Description | Values |
| ---- | ----------- | ------ |
| `machine-reports.database.enabled` | Whether to store machine reports from connected clients in your server's PostgreSQL database. This does not enable forwarding reports upstream. Default: `false`. | `bool` |
| `machine-reports.database.retention-days` | Number of days used by report cleanup. Default: `10` for the machine and Kubernetes charms; `7` for the standalone snap. Setting `0` disables automatic report cleanup. | `int` |
| `machine-reports.database.cleanup-row-limit` | Maximum number of rows to delete from each report table per cleanup run. Default: `1000`. | `int` |
| `machine-reports.database.cleanup-interval` | Interval for scheduling report cleanup operations. Default: `6h`. | `string` |

Automatic report cleanup runs only on the leader, with database reporting enabled and a nonzero retention period. Cleanup is periodic and batch-limited, so reports can remain beyond the configured retention period if cleanup falls behind or fails. Disabling database reporting stops new report writes and automatic cleanup; it does not purge existing reports. These settings do not control retention of exports, backups, or copies sent to other services.

### Cloud delay (deprecated)

The following values configure the server's cloud delay behaviour.

```{note}
The cloud delay feature is deprecated. Use the `patch-delay` and `cutoff-date` configuration options on the Livepatch Client instead.
```

| Name | Description | Values |
| ---- | ----------- | ------ |
| `cloud-delay.enabled` | Whether to delay patch releases to clients based on their cloud, region, or availability zone. | `bool` |
| `cloud-delay.default-delay-hours` | Default delay in hours for clouds, regions, or availability zones without a specified delay. | `int` |

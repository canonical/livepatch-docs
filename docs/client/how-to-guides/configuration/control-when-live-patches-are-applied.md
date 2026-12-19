---
myst:
  html_meta:
    description: "How to control when live patches are applied using a patch delay or a cut-off date."
---


(client-how-to-guides-how-to-use-a-patch-cut-off-date)=

# Control when live patches are applied

Use `patch-delay` to wait a fixed amount of time after each patch is released to stable. Use `cutoff-date` to exclude patches released after a specific date. For more background, see [Patch delay and cut-off date](/client/explanation/troubleshooting/patch-delay-and-cut-off-date.md).

Both settings require a paid Ubuntu Pro subscription when using Canonical's hosted Livepatch service. They are also available with an on-premises Livepatch Server.

```{warning}
Delaying or excluding patches leaves the running kernel exposed to vulnerabilities those patches fix. Neither setting removes a patch that is already applied.
```

## Check the cut-off date

To check the cut-off date, run the following command:

```bash
sudo canonical-livepatch config cutoff-date --format yaml
cutoff-date: "2024-02-01T00:00:00Z"

sudo canonical-livepatch config cutoff-date --format json
{"cutoff-date": "2024-02-01T00:00:00Z"}
```

## Enable or disable the cut-off date

To enable the cut-off date, run the following command:

```bash
sudo canonical-livepatch config cutoff-date="2024-10-01T12:00:00Z"
```

The argument to `cutoff-date` must be in RFC3339 format. Only times in the past can be set as the cut-off date.

To disable the cut-off date, run the following command:

```bash
sudo canonical-livepatch config cutoff-date=""
```

## Check the patch delay

```bash
sudo canonical-livepatch config patch-delay --format yaml
```

The default is `0`, which means no delay is configured. The command shows an empty value in this case.

## Enable or disable the patch delay

To postpone the application of newly released patches, set the `patch-delay` option. This example sets a 24-hour delay:

```bash
sudo canonical-livepatch config patch-delay=24h
```

The delay starts when a patch is released to stable. After the delay ends, the client can apply the patch on its next check.

Use a whole number followed by one unit: `s` (seconds), `m` (minutes), `h` (hours), `d` (days), or `w` (weeks).

To reset the delay to its default of `0`, run:

```bash
sudo canonical-livepatch config patch-delay=""
```

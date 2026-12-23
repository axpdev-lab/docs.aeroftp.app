---
title: Altare U3 with AeroFTP
description: Connect Altare U3 object storage to AeroFTP with the built-in S3 preset, an access key pair and a bucket created in the Altare console.
---

# Altare U3

<ProviderPlanCard id="altare" />

Altare U3 is S3-compatible object storage in the United States, Europe and Asia, reached through one endpoint. AeroFTP includes a dedicated **Altare U3** preset with the endpoint and path-style addressing already set.

The free tier gives you 10 GB of storage and five buckets, with free egress and no payment card.

<!-- Free tier and API limits checked 2026-12-20 against the provider's own documentation and the AeroFTP 4.3.0 registry. Prices are left out on purpose. -->

::: info Availability
The Altare U3 preset ships in AeroFTP 4.3.0. Version 4.2.9 connects with the generic **S3 Compatible** form and the endpoint `https://u3.altare.global`, but it cannot rename, move or copy files there: 4.3.0 adds that.
:::

## What You Need

- an Altare account, at [altare.gg](https://altare.gg)
- a **bucket**, created in the Altare console. Access keys cannot create buckets
- an **access key ID** (it starts with `GK`) and **secret access key**, from the console under **U3 > Keys**. The secret is shown once, when the key is created

## How to Connect

1. Open AeroFTP.
1. Select **Altare U3** from the S3 providers.
1. Paste the **Access Key ID** and the **Secret Access Key**.
1. Enter the bucket name, or select **Fetch** and pick it.
1. Connect and save the profile.

## Connection Settings

| Field | Value | Notes |
| ----- | ----- | ----- |
| Protocol | S3 | Built-in preset |
| Endpoint | `https://u3.altare.global` | Pre-configured, one endpoint for every location |
| Port | 443 | HTTPS |
| Region | `auto` | Pre-configured |
| Addressing | Path-style | Enabled by default for this preset |
| Access Key ID | Your access key ID | Starts with `GK` |
| Secret Access Key | Your secret | Shown once by Altare |
| Bucket | Your bucket name | Created in the Altare console |

## Features

- **File operations**: upload, download, rename, move, copy and delete
- **Copy and rename**: Altare has no server-side copy, so AeroFTP downloads and uploads the file again. Large files take the time of a full transfer
- **Deletes are permanent**: Altare U3 has no object versioning, so there is no trash to restore from. AeroFTP says so before it deletes
- **Share links**: presigned URLs, valid for up to 7 days
- **AeroSync**: supported

## Troubleshooting

- **Creating a bucket fails**: create it in the Altare console, then connect with its name.
- **The regional addresses do not answer**: use `https://u3.altare.global`, which serves buckets in every location.

## Related Documentation

- [Altare U3 documentation](https://docs.altare.gg/u3)
- [S3-Compatible storage](/protocols/s3)

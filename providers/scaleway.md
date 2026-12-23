---
title: Scaleway Object Storage with AeroFTP
description: Connect Scaleway Object Storage to AeroFTP with the built-in S3 preset, an IAM API key, your bucket and its region.
---

# Scaleway Object Storage

<ProviderPlanCard id="scaleway" />

Scaleway Object Storage is S3-compatible storage with four European regions: Paris, Amsterdam, Warsaw and Milan. AeroFTP includes a dedicated **Scaleway Object Storage** preset: you pick the region, and AeroFTP fills in the endpoint.

New users can start a 90-day trial with 750 GB of storage. It is a time-limited trial, not a free plan, and Scaleway asks for a payment method when you create the account.

<!-- Trial terms, regions, storage classes and API limits checked 2026-12-20 against the provider's own documentation and the AeroFTP 4.3.0 registry. Prices are left out on purpose. -->

::: info Availability
The Scaleway Object Storage preset ships in AeroFTP 4.3.0. On earlier versions, use the generic **S3 Compatible** form with the endpoint `https://s3.<region>.scw.cloud`, the same region code as the region, and your bucket.
:::

## What You Need

- a Scaleway account, at [console.scaleway.com](https://console.scaleway.com/register)
- a **bucket**. To use the trial, create the first bucket in the Scaleway console and tick **Activate 90-day free trial** there: AeroFTP cannot tick it for you
- an **API key** (access key and secret key), from the console under **IAM > API keys**. The secret is shown once, when the key is created

## How to Connect

1. Open AeroFTP.
1. Select **Scaleway Object Storage** from the S3 providers.
1. Paste the access key into **Access Key ID** and the secret key into **Secret Access Key**.
1. Enter the bucket name.
1. Pick the **Region** the bucket was created in.
1. Connect and save the profile.

## Connection Settings

| Field | Value | Notes |
| ----- | ----- | ----- |
| Protocol | S3 | Built-in preset |
| Region | `fr-par` by default | Paris (`fr-par`), Amsterdam (`nl-ams`), Warsaw (`pl-waw`), Milan (`it-mil`) |
| Endpoint | `https://s3.<region>.scw.cloud` | Filled in from the region |
| Port | 443 | HTTPS |
| Addressing | Path-style | Enabled by default for this preset |
| Access Key ID | Your access key | From IAM > API keys |
| Secret Access Key | Your secret key | Shown once by Scaleway |
| Bucket | Your bucket name | Must belong to the selected region |
| Storage Class | Standard by default | Optional: Standard (Multi-AZ), One Zone-IA or Glacier |

## Features

- **File operations**: upload, download, rename, move, copy and delete
- **Trash**: on a bucket with versioning enabled, deleted files can be restored from **Tools > Trash**. Without versioning a delete is permanent, and AeroFTP says so before it deletes
- **Large files**: Scaleway accepts at most 1,000 parts per upload. AeroFTP sizes the parts to stay within that limit
- **Share links**: presigned URLs, valid for a limited time
- **AeroSync**: supported
- **rclone bridge**: profiles import from and export to rclone's `Scaleway` S3 provider

## Troubleshooting

- **A bucket is missing from the list**: the list shows only the buckets of the API key's preferred project, in the selected region. Enter the bucket name by hand, or change the preferred project of the key in the console.
- **A Glacier file does not download**: restore it in the Scaleway console first. Glacier is available in Paris and Amsterdam.

## Related Documentation

- [Scaleway Object Storage documentation](https://www.scaleway.com/en/docs/object-storage/)
- [S3-Compatible storage](/protocols/s3)
- [rclone Bridge](/features/rclone)

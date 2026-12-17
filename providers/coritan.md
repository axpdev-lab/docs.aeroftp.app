---
title: Coritan Object Storage with AeroFTP
description: Connect Coritan Object Storage to AeroFTP with the built-in S3 preset, an access key pair, your bucket and the region it was created in.
---

# Coritan Object Storage

<ProviderPlanCard id="coritan" />

Coritan Object Storage is an S3-compatible object store with six regions. AeroFTP includes a dedicated **Coritan Object Storage** preset: you pick the region, and AeroFTP fills in the endpoint and turns on path-style addressing for you.

The free tier gives you 10 GB of storage and needs no payment card.

<!-- Free tier (10 GB, no card) and the six regions checked 2026-12-17 against the AeroFTP registry and catalog at v4.2.9 (providerPlans.ts). Prices and other figures are left out on purpose. -->

::: info Availability
The Coritan Object Storage preset ships in AeroFTP 4.2.9. On earlier versions, use the generic **S3 Compatible** form with the endpoint `https://s3.<region>.coritan.com:7337` of your bucket's region, the region code (for example `fra`) as the region, path-style addressing on, and your bucket.
:::

## What You Need

- a Coritan account with Object Storage, at [coritan.com](https://www.coritan.com/storage/object-storage)
- an **access key ID** and **secret access key**, from the Coritan dashboard under **Object Storage > Access keys**. The secret is shown once, when the key is created
- your **bucket name**, from **Object Storage > Buckets**
- the **region** the bucket was created in

## How to Connect

1. Open AeroFTP.
1. Select **Coritan Object Storage** from the S3 providers.
1. Paste the **Access Key ID** and the **Secret Access Key**.
1. Enter the bucket name.
1. Pick the **Region** the bucket was created in.
1. Connect and save the profile.

A bucket answers only at the endpoint of its own region. If you pick another region, the connection fails even with valid keys.

## Connection Settings

| Field | Value | Notes |
| ----- | ----- | ----- |
| Protocol | S3 | Built-in preset |
| Region | `fra` by default | Six options: Frankfurt (`fra`), London (`lhr`), Virginia (`iad`), Oregon (`pdx`), Singapore (`sin`), Mumbai (`bom`) |
| Endpoint | `https://s3.<region>.coritan.com:7337` | Filled in from the region |
| Port | 7337 | HTTPS on port 7337, not 443 |
| Addressing | Path-style | Enabled by default for this preset |
| Access Key ID | Your access key ID | From Object Storage > Access keys |
| Secret Access Key | Your secret | Shown once by Coritan |
| Bucket | Your bucket name | Must belong to the selected region |

## Features

- **File operations**: upload, download, rename, move and delete
- **Share links**: presigned URLs, valid for a limited time
- **AeroSync**: supported
- **rclone bridge**: rclone has no Coritan provider token. An rclone S3 remote with a Coritan endpoint is imported as a Coritan profile, with the region read from the endpoint when the remote leaves it blank (a stored non-empty region is used as written), and an export keeps the addressing style stored in the profile

## Troubleshooting

- **Connection times out or is refused**: the endpoint uses port 7337. A firewall or proxy that allows only port 443 blocks it.
- **Bucket not found or access denied with valid keys**: the selected region is not the bucket's region. Pick the region the bucket was created in.
- **Signature errors**: check that the access key ID and the secret belong to the same key pair. The secret cannot be shown again: create a new key if it is lost.

## Related Documentation

- [Coritan Object Storage documentation](https://www.coritan.com/docs/object-storage/)
- [S3-Compatible storage](/protocols/s3)
- [rclone Bridge](/features/rclone)

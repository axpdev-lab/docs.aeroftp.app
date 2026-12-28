---
title: STRG with AeroFTP
description: Connect STRG object storage to AeroFTP with the built-in S3 preset, an access key pair, your bucket and its region.
---

# STRG

<ProviderPlanCard id="strg" />

STRG is S3-compatible object storage with two regions, Amsterdam and Virginia. AeroFTP includes a dedicated **STRG** preset: you pick the region, and AeroFTP fills in the endpoint and turns on path-style addressing.

The free tier gives you 10 GB of storage. STRG asks for a verified payment card before you can create the first bucket.

<!-- Free tier, card requirement, regions and API limits checked 2026-12-20 against the provider's own documentation and the AeroFTP 4.3.0 registry. Prices are left out on purpose. -->

::: info Availability
The STRG preset ships in AeroFTP 4.3.0. On earlier versions, use the generic **S3 Compatible** form with the endpoint `https://s3.<region>.strg.net`, the same region code as the region, path-style addressing on, and your bucket.
:::

## What You Need

- an STRG account, at [app.strg.com](https://app.strg.com), with a verified card on file
- an **access key ID** and **secret access key**, from the STRG dashboard under **Access keys**. The secret is shown once, when the key is created
- your **bucket name** and the **region** it was created in

## How to Connect

1. Open AeroFTP.
1. Select **STRG** from the S3 providers.
1. Paste the **Access Key ID** and the **Secret Access Key**.
1. Enter the bucket name.
1. Pick the **Region** the bucket was created in.
1. Connect and save the profile.

## Connection Settings

| Field | Value | Notes |
| ----- | ----- | ----- |
| Protocol | S3 | Built-in preset |
| Region | `eu-central-1` by default | EU Central, Amsterdam (`eu-central-1`) or US East, Virginia (`us-east-1`) |
| Endpoint | `https://s3.<region>.strg.net` | Filled in from the region |
| Port | 443 | HTTPS |
| Addressing | Path-style | Enabled by default for this preset |
| Access Key ID | Your access key ID | From the dashboard, under Access keys |
| Secret Access Key | Your secret | Shown once by STRG |
| Bucket | Your bucket name | Must belong to the selected region |

## Features

- **File operations**: upload, download, rename, move, copy and delete
- **Trash**: STRG keeps earlier versions of every object, always. A deleted file can be restored with the **View Trash** button of the remote panel
- **Share links**: presigned URLs, valid for a limited time
- **AeroSync**: supported

## Troubleshooting

- **`AuthorizationHeaderMalformed`**: the selected region is not the region of the endpoint. Pick the region the bucket was created in.
- **`AccountProblem` when creating a bucket**: the account has no verified card yet. Add one in the STRG dashboard, under Billing.
- **The bucket list is empty**: enter the bucket name by hand. An access key may open a bucket without being able to list the others.

## Related Documentation

- [STRG S3 API documentation](https://docs.strg.com/s3-api/overview)
- [S3-Compatible storage](/protocols/s3)

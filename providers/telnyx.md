---
title: Telnyx Cloud Storage with AeroFTP
description: Connect Telnyx Cloud Storage to AeroFTP with the built-in S3 preset, your Telnyx API key, your bucket and its home region.
---

# Telnyx Cloud Storage

<ProviderPlanCard id="telnyx" />

Telnyx Cloud Storage is S3-compatible object storage in six regions. It has no separate storage keys: the Telnyx API key of your account signs you in. AeroFTP includes a dedicated **Telnyx Cloud Storage** preset that asks only for that key, the bucket and the region.

The free tier gives you 10 GB of storage in the three US regions. The other regions have no free tier.

<!-- Free tier, regions and API limits checked 2026-12-20 against the provider's own documentation and the AeroFTP 4.3.0 registry. Prices are left out on purpose. -->

::: warning The API key opens your whole Telnyx account
The key is not limited to storage. AeroFTP keeps it as a secret in the vault and never shows it in the server lists. For the same reason it does not create share links for Telnyx: a presigned S3 link would carry the key in its address.
:::

::: info Availability
The Telnyx Cloud Storage preset ships in AeroFTP 4.3.0. Update to 4.3.0 rather than using the generic **S3 Compatible** form of an earlier version: that form treats the access key ID as public, and on Telnyx it is your API key.
:::

## What You Need

- a Telnyx account, at [telnyx.com](https://telnyx.com/sign-up)
- a Telnyx **API key** (it starts with `KEY`), from the Mission Control Portal under **Account Settings > API Keys**. The whole key is shown once, when it is created. The **Key Identifier** in the list is not the key
- your **bucket name** and its **home region**

## How to Connect

1. Open AeroFTP.
1. Select **Telnyx Cloud Storage** from the S3 providers.
1. Paste the **Telnyx API Key**.
1. Select **Fetch** to list your buckets and pick one. AeroFTP sets the region of the bucket for you. You can also type the bucket name and pick the **Region** yourself.
1. Connect and save the profile.

## Connection Settings

| Field | Value | Notes |
| ----- | ----- | ----- |
| Protocol | S3 | Built-in preset |
| Region | `us-central-1` by default | US Central (`us-central-1`), US East (`us-east-1`), US West (`us-west-1`), Europe (`eu-central-1`), Australia (`ap-southeast-1`), Canada (`ca-central-1`) |
| Endpoint | `https://<region>.telnyxcloudstorage.com` | Filled in from the region |
| Port | 443 | HTTPS |
| Addressing | Path-style | Enabled by default for this preset |
| Telnyx API Key | Your account API key | Stored as a secret |
| Bucket | Your bucket name | Answers only in its home region |

## Features

- **File operations**: upload, download, rename, move, copy and delete
- **Copy and rename**: Telnyx has no server-side copy, so AeroFTP downloads and uploads the file again. Large files take the time of a full transfer
- **Europe region**: `eu-central-1` has no multipart upload and no versioning. Every file goes up in one request, up to 5 GB
- **Share links**: not available, because the link would carry your API key
- **AeroSync**: supported

## Troubleshooting

- **Bucket not found, although Fetch lists it**: the list covers every region, but a bucket answers only in its own. Pick the bucket from the list again, or set its region.
- **Authentication fails**: check that you pasted the whole key and not the Key Identifier. A lost key cannot be shown again: create a new one.

## Related Documentation

- [Telnyx Cloud Storage documentation](https://developers.telnyx.com/docs/cloud-storage/get-started)
- [S3-Compatible storage](/protocols/s3)

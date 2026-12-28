---
title: Edge Storage with AeroFTP
description: Connect Edge Storage to AeroFTP with the built-in S3 preset, an access key pair and your bucket name.
---

# Edge Storage

<ProviderPlanCard id="edge-storage" />

Edge Storage is S3-compatible object storage from Edge Network, on one endpoint with no region to pick. AeroFTP includes a dedicated **Edge Storage** preset with the endpoint and path-style addressing already set.

The free tier gives you 5 GB of storage and two buckets. Edge asks for a payment card on file to turn it on.

<!-- Free tier, card requirement and API limits checked 2026-12-20 against the provider's own documentation and the AeroFTP 4.3.0 registry. Prices are left out on purpose. -->

::: info Availability
The Edge Storage preset ships in AeroFTP 4.3.0. On earlier versions, use the generic **S3 Compatible** form with the endpoint `https://storage.edge.network`, the region `us-east-1`, path-style addressing on, and your bucket.
:::

## What You Need

- an Edge account with Storage, at [edge.network](https://edge.network/storage)
- an **access key ID** and **secret access key**, from your Edge account under **Storage > Access keys**. The secret is shown once, when the key is created
- your **bucket name**

## How to Connect

1. Open AeroFTP.
1. Select **Edge Storage** from the S3 providers.
1. Paste the **Access Key ID** and the **Secret Access Key**.
1. Enter the bucket name.
1. Connect and save the profile.

## Connection Settings

| Field | Value | Notes |
| ----- | ----- | ----- |
| Protocol | S3 | Built-in preset |
| Endpoint | `https://storage.edge.network` | Pre-configured |
| Port | 443 | HTTPS |
| Region | `us-east-1` | Pre-configured. Buckets are not tied to a region |
| Addressing | Path-style | Enabled by default for this preset |
| Access Key ID | Your access key ID | From Storage > Access keys |
| Secret Access Key | Your secret | Shown once by Edge |
| Bucket | Your bucket name | No dots or underscores in the name |

## Features

- **File operations**: upload, download, rename, move, copy and delete
- **Share links**: presigned URLs, valid for up to 7 days
- **AeroSync**: supported

## Troubleshooting

- **The bucket list is empty**: enter the bucket name by hand. An access key may open a bucket without being able to list the others.
- **Uploads stop at the free limit**: without a funded balance, Edge pauses new writes when the free storage is full. The files already stored stay readable.
- **The bucket name is refused**: Edge does not accept dots or underscores in bucket names.

## Related Documentation

- [Edge Storage documentation](https://edge.network/docs/storage)
- [S3-Compatible storage](/protocols/s3)

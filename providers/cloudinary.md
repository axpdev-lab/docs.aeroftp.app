---
title: Cloudinary with AeroFTP
description: Connect Cloudinary to AeroFTP using cloudname + API key + secret authentication for image and video CDN with AI media services.
---

# Cloudinary

<ProviderPlanCard id="cloudinary" />

[Cloudinary](https://cloudinary.com) is an image and video CDN with AI-powered media services (auto-tagging, content-aware cropping, format optimization, transformations). AeroFTP connects via the native REST API as a first-class `StorageProvider`. Shipped in **v3.7.4** as the 25th protocol.

## Connection Settings

| Field | Value |
| --- | --- |
| Endpoint | `https://api.cloudinary.com/v1_1/{cloud_name}/` (auto-derived) |
| Cloud Name | From Cloudinary dashboard > Account Details |
| API Key | From the same panel |
| API Secret | From the same panel |
| Auth | HTTP Basic with the API key and secret |

## How to Connect

1. Sign up at [cloudinary.com](https://cloudinary.com) and create a media library.
2. From the dashboard, copy your **Cloud Name**, **API Key**, and **API Secret**.
3. In AeroFTP, open **Discover Services** and pick **Cloudinary** under **Media Services**.
4. Enter the three credentials.
5. Click **Connect**. AeroFTP authenticates and lists your folders.

## Features

- **Dynamic folders**: Cloudinary's native "Asset Folders" appear as standard directories. Create / rename / move with the standard tools.
- **Fixed folders**: On accounts in Cloudinary's older fixed-folder mode, the folders come from the prefix of each asset's `public_id`. AeroFTP detects the mode when it lists.
- **Listing**: Uses `/resources/by_asset_folder` and `/folders` endpoints, falling back to `public_id` prefix listing on accounts in fixed-folder mode.
- **Upload**: Direct upload via `/auto/upload`, where Cloudinary picks the resource type. The transfer queue sends files of 100 MiB or more in 20 MiB chunks. AeroCloud background sync sends every file in a single request.
- **Download**: Direct CDN URLs (`https://res.cloudinary.com/<cloud_name>/...`). Only publicly addressable assets (delivery type `upload`) are supported.
- **No share links**: AeroFTP does not create Cloudinary share links. Copy delivery URLs, with any transformations, from the Cloudinary dashboard.
- **AI media services**: Auto-tagging, content-aware cropping, and format optimization remain accessible from Cloudinary's web dashboard. AeroFTP focuses on the storage layer.

## Free Tier

- 25 GB of managed storage.
- 25 GB of bandwidth per month.
- 25,000 transformations per month.

Heavy CDN traffic counts against the bandwidth quota, not the storage quota. The free tier is generous enough for personal photo libraries or small marketing sites.

## CLI

```bash
aeroftp-cli ls --profile "MyCloudinary"
aeroftp-cli put --profile "MyCloudinary" ./photos/*.jpg /campaigns/
aeroftp-cli get --profile "MyCloudinary" "/campaigns/*" ./local-cache/
aeroftp-cli sync --profile "MyCloudinary" ./marketing /uploads/marketing
```

## Tips

- The **API Secret** is signing material for protected URLs. Keep it in the vault; never embed it in front-end code.
- Cloudinary distinguishes `image`, `video`, and `raw` resource types. AeroFTP uploads with the `auto` type, so Cloudinary chooses one from the file itself.
- Use AeroSync's "skip identical" mode when bulk-uploading marketing assets to avoid burning the upload quota on retries.

## Common Issues

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| `401 Unauthorized` | Wrong cloud name / key / secret | Double-check all three values in the dashboard and reconnect. |
| `420 Rate limited` | Burst upload exceeded plan throughput | Reduce parallel uploads (`--parallel 2`) and retry. |

## Related Documentation

- [ImageKit](/providers/imagekit) - sibling image/video CDN provider
- [Uploadcare](/providers/uploadcare) - sibling EU/GDPR media provider
- [Cloudinary Official Docs](https://cloudinary.com/documentation)

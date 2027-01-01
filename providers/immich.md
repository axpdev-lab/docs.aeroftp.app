---
title: Immich with AeroFTP
description: Connect to Immich or PixelUnion in AeroFTP using the native REST API with API key authentication.
---

# Immich

<ProviderPlanCard id="immich" />

[Immich](https://immich.app) is an open-source (AGPL v3), self-hosted photo and video management platform. AeroFTP connects to any Immich instance via the REST API using API key authentication.

[PixelUnion](https://pixelunion.eu) is an EU-hosted managed Immich service (16 GB free) available as a preset in AeroFTP's Discover panel.

## Connection Settings

| Field | Value |
| --- | --- |
| Server URL | Your Immich instance URL (e.g. `https://photos.example.com`) |
| API Key | Generated in Immich > User Settings > API Keys; see [API key permissions](#api-key-permissions) |
| Port | Taken from the server URL: 443 for `https://` when none is written. Add it if yours differs, for example `http://192.168.1.5:2283` |

For PixelUnion, use `https://yourname.pixelunion.eu` as the server URL.

## How to Connect

1. Select **Immich** (or **PixelUnion**) from Discover Services.
2. Enter your server URL and API key.
3. Click **Connect**.

The form shows the newest Immich version AeroFTP was tried on: 4.0 for AeroFTP 4.3.0.

## API key permissions

When you create the key, Immich lets you choose what it can do. Give it the permissions for the functions you use:

| Function in AeroFTP | Permissions |
| --- | --- |
| Connect and list albums | `album.read`, `user.read` |
| List photos, open albums, search, checksum | `asset.read` |
| Thumbnails | `asset.view` |
| Download | `asset.download` |
| Upload to `[All Assets]` | `asset.upload` |
| Upload to an album | `asset.upload`, `albumAsset.create` |
| Create an album | `album.create` |
| Delete an album (its photos stay in Immich) | `album.delete` |
| Delete photos (they go to the Immich trash) | `asset.delete` |
| Create a share link | `sharedLink.create` |

Always include the first two rows: the other functions rely on them. If a permission is missing, Immich refuses the request and its answer names the one it needs.

## Features

- **Albums as folders**: Each Immich album appears as a directory. Create new albums with "New Folder" from root.
- **Virtual folders**: `[All Assets]` shows all photos/videos, `[Favorites]` shows starred items.
- **Upload**: Drag and drop files into albums or `[All Assets]`. Immich handles duplicate asset responses; AeroFTP also supplies a device asset identifier derived from the filename and size. This is not a SHA-256 content-integrity check.
- **Download**: Download originals with streaming progress.
- **Delete**: Sends items to Immich's soft trash (recoverable from Immich web UI).
- **Share links**: Generate shareable URLs for albums and individual files.
- **Search**: Find files by name from root or within specific albums.
- **Photo sizes**: shown in the list since AeroFTP 4.3.0. A photo whose details Immich has not read yet shows a size of zero.
- **Checksum**: SHA-1 from the asset metadata when Immich provides it.
- **CLI**: Full support via `aeroftp-cli --profile "MyImmich"` for scripting and automation.

## Limitations

- **No rename**: Immich does not support renaming assets via API.
- **No move**: Moving files between albums is not supported.
- **No nested albums**: Albums are flat (one level only).
- **No storage quota**: The API does not expose storage usage. You can type a total in the profile.
- **Two photos with the same name**: Immich allows them in one album. Opening, sharing or deleting one of them is refused with the reason, because the name does not say which photo is meant.
- **Copies**: when Immich does not make a copy you asked for, AeroFTP reports it as refused.

These operations are automatically disabled in AeroFTP's UI when connected to Immich.

## Tips

- A key acts as the user who created it, within the permissions you chose for the key. Use a dedicated key for AeroFTP.
- Immich uses EXIF data to organize photos by date. Uploaded files retain their original timestamps.
- Share links can be created for individual photos or entire albums.
- For self-hosted instances, make sure your Immich server is accessible over HTTPS.
- PixelUnion offers 16 GB free storage with EU data residency (Netherlands).

## Related Documentation

- [Immich Official Docs](https://immich.app/docs/overview/introduction)
- [PixelUnion Help Center](https://pixelunion.eu)

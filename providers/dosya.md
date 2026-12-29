---
title: Dosya with AeroFTP
description: Connect Dosya to AeroFTP through its native API, S3, WebDAV or SFTP, and choose the method that fits your files.
---

# Dosya

<ProviderPlanCard id="dosya" />

Dosya is cloud storage organized in workspaces. AeroFTP connects to it in four ways: the native API, S3, WebDAV and SFTP. All four reach the same files.

The free plan gives you 5 GB of storage and needs no payment card.

<!-- Free plan, endpoints and limits checked 2026-12-20 against the provider's own documentation and the AeroFTP 4.3.0 registry. Prices are left out on purpose. -->

::: info Availability
The four Dosya methods ship in AeroFTP 4.3.0. On earlier versions, use the generic **WebDAV** or **SFTP** form with the settings below.
:::

## Choose a Method

| | Native API | S3 | WebDAV | SFTP |
| --- | --- | --- | --- | --- |
| Status in the app | Stable (Beta in 4.3.0) | Stable | Stable | Stable |
| Sign in with | API key | S3 credentials | Email and API key | Email and API key |
| Largest upload | No limit set by AeroFTP | Large files go up in parts | About 95 MiB per file | 352 MiB per file, no resume |
| Browse and restore the trash | Yes | No | No | No |
| File versions | Yes | No | No | No |
| Share links | Yes | No | No | No |
| Rename a folder | Yes | No | Yes | Yes |

Start with the **native API**: it is the only one with the trash, file versions, share links and storage quota.

## What You Need

- a Dosya account, at [dosya.dev](https://dosya.dev)
- for the native API, WebDAV and SFTP: an **API key** (it starts with `dos_`), from **Profile > API keys**
- for S3: **S3 credentials**, enabled on an API key in the same place

## Native API

1. Open AeroFTP and select **Dosya** from the cloud providers.
1. Paste the **API Key**.
1. Fill in **Workspace ID (optional)** (`ws_...`) only if the key reaches more than one workspace. If it is needed and missing, AeroFTP lists the workspaces to choose from.
1. Connect and save the profile.

A key anchored to a folder does not work here. Use it over WebDAV or S3.

Deleted files go to the Dosya trash. Use the **View Trash** button of the remote panel to restore them, delete them for good or empty the trash. Deleting a folder from the trash for good also deletes the files that were trashed from inside it earlier.

Dosya does not store empty files, so an empty file is refused.

## Deleted Files

Files deleted through S3, WebDAV or SFTP can be restored from the Dosya trash too, but only the native API profile shows it in AeroFTP.

## S3

1. Select **Dosya** from the S3 providers.
1. Paste the **Access Key ID** (it starts with `DOSYA`) and the **Secret Access Key**. The secret is shown once and is not the `dos_` key.
1. Enter your workspace ID (`ws_...`, from **Integrations > S3**) as the bucket.
1. Connect and save the profile.

| Field | Value |
| ----- | ----- |
| Endpoint | `https://api.dosya.dev/s3` |
| Region | `us-east-1` |
| Addressing | Path-style |
| Bucket | Your workspace ID |

Buckets are workspaces, so they cannot be created or deleted over S3. Renaming a folder is refused before anything changes, and after a recursive delete Dosya keeps the empty folders. Use the native API for both.

## WebDAV

1. In Dosya, enable WebDAV on the API key.
1. Select **Dosya (WebDAV)** from the WebDAV providers.
1. Put your workspace in the **WebDAV URL**: `https://api.dosya.dev/webdav/<workspace>/All/`.
1. Enter your account **Email** and paste the **API key**, not the account password.
1. Connect and save the profile.

Only `All` can be written to. The other folders of the workspace (Documents, Videos, Images, Shared, Deleted) are read-only views and refuse uploads.

## SFTP

1. In Dosya, allow SFTP on the API key. The key needs the **Read-only** or **Full** scope, no anchor folder and no IP allowlist.
1. Select **Dosya (SFTP)** from the SFTP presets.
1. Enter your **Account email**, with the same capital letters as in Dosya, and paste the key in **API Key**.
1. On the first connection, compare the fingerprint with the one below, then accept it.
1. Save the profile.

| Field | Value |
| ----- | ----- |
| Server | `sftp.dosya.dev` |
| Port | 2222 |
| Host key (ED25519) | `SHA256:on10rX3hp/rGeg5i9oZ6OUb5+mPgMKmvT/oH1U1k5Mw` |

The top folder lists your workspaces: open one before you upload. SSH keys are not accepted.

## Troubleshooting

- **WebDAV is refused at connect**: the URL has no workspace. Add the workspace ID or name before `/All/`.
- **403 when uploading over WebDAV**: you are in a read-only view. Upload inside `All`.
- **A large file is refused over WebDAV or SFTP**: use the native API or S3.
- **SFTP stops answering after failed sign-ins**: five failed attempts within a minute block your IP address for 15 minutes.

## Related Documentation

- [Dosya developer documentation](https://dosya.dev/developer/)
- [S3-Compatible storage](/protocols/s3)
- [WebDAV](/protocols/webdav)
- [SFTP](/protocols/sftp)

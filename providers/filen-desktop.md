---
title: Filen Desktop bridges with AeroFTP
description: Connect AeroFTP to a logged-in Filen Desktop instance via the local WebDAV (port 1900) or local S3 (port 1800) Network Drive bridges.
---

# Filen Desktop (local bridges)

<ProviderPlanCard id="filen-desktop" />

Filen Desktop ships two **Network Drive** bridges that let any S3-aware or WebDAV-aware client talk to your Filen account through the desktop app's local listener. AeroFTP exposes both as first-class Discover entries.

| Preset | Endpoint | Port | Auth | Notes |
|--------|----------|------|------|-------|
| **Filen Desktop (local WebDAV)** | `local.webdav.filen.io` | `1900` | Basic auth (separate from the Filen account) | HTTP or HTTPS, as set in Filen Desktop. Needs the WebDAV bridge enabled in Filen Desktop. |
| **Filen Desktop (local S3)** | `local.s3.filen.io` | `1800` | Access key + secret (separate from the Filen account) | HTTPS with a self-signed certificate by default, or HTTP. Path-style addressing, region `filen`, one bucket per top-level Filen folder. |

Both bridges run on `127.0.0.1` and require Filen Desktop to be open and signed in. On the default ports AeroFTP detects whether the bridge speaks HTTP or HTTPS when it connects.

> **When to use which**: pick the **WebDAV** bridge if the rest of your tooling already speaks WebDAV; pick the **S3** bridge if you want to use the AeroFTP S3 streaming code path (multi-thread chunk parallel download, prefix listing) against your Filen vault. Both speak the same Filen account; you can switch between them without re-uploading anything.

## Filen Desktop > local WebDAV

### Setup

1. Open Filen Desktop and sign in with your Filen account.
2. Go to **Settings** > **Network Drive** > **WebDAV**.
3. Choose a **username** and **password** for the bridge. These are local credentials, separate from your Filen account.
4. Toggle **Enabled** and pick port **1900** (default) or a custom one.
5. Keep Filen Desktop running while you connect from AeroFTP.

### Connection settings

| Field | Value |
|-------|-------|
| Server | `local.webdav.filen.io` |
| Port | `1900` |
| Scheme | HTTP or HTTPS, detected on port 1900. On a custom port AeroFTP connects over plain HTTP |
| Username | The WebDAV bridge username (set in Filen Desktop) |
| Password | The WebDAV bridge password (set in Filen Desktop) |

The Discover preset ships inline setup steps so the credential fields render with the configuration path you have to walk in Filen Desktop above them.

## Filen Desktop > local S3

### Setup

1. Open Filen Desktop and sign in with your Filen account.
2. Go to **Settings** > **Network Drive** > **S3**.
3. Choose an **access key** and **secret key** for the bridge. These are local credentials, separate from your Filen account. The keys AeroFTP generates for you use only letters and digits, the characters Filen Desktop accepts.
4. Toggle **Enabled** and pick port **1800** (default) or a custom one.
5. The region is `filen`, set by AeroFTP. Every top-level folder of your Filen drive is a bucket: press **Fetch** next to the bucket field and pick one.
6. Keep Filen Desktop running while you connect from AeroFTP.

### Connection settings

| Field | Value |
|-------|-------|
| Endpoint | `https://local.s3.filen.io:1800` (HTTP or HTTPS is detected on port 1800; on a custom port enter the scheme and port Filen Desktop serves) |
| Region | `filen` (literal) |
| Bucket | A top-level folder of your Filen drive. Files directly in the Filen root are not reachable over S3 |
| Path-style addressing | **Required** |
| Access key | The S3 bridge access key (set in Filen Desktop) |
| Secret key | The S3 bridge secret key (set in Filen Desktop) |

## HTTP or HTTPS

Both bridges listen on the loopback interface only. Filen Desktop serves S3 over HTTPS with a self-signed certificate by default, or over plain HTTP if you switched it; the WebDAV bridge follows its HTTP Protocol setting. On the default ports (1900 for WebDAV, 1800 for S3) AeroFTP detects which one is in use, so there is nothing to match in the profile.

On a custom port there is no detection: the WebDAV preset connects over plain HTTP, and for S3 you enter the scheme and port in the **Advanced** section, for example `http://local.s3.filen.io:1801`.

## Tips

- These bridges are not part of the native Filen API integration. Use the [Filen native provider](/providers/filen) when you want metadata-encrypted listings, 2FA-aware authentication, or v3 Argon2id login.
- The bridges are useful for AeroSync (WebDAV) and the multi-thread chunk download path (S3). They do not provide native Filen sharing or trash controls. AeroFTP 4.2.5 also disables share-link creation through the native Filen provider; see [native Filen sharing](/providers/filen#sharing).
- If the bridge looks unreachable, confirm Filen Desktop is foregrounded - the listeners are tied to the app process, not to a system service.

## Related

- [Filen native provider](/providers/filen) - the direct API path with end-to-end encryption.
- [WebDAV protocol](/protocols/webdav)
- [S3-Compatible protocol](/protocols/s3)

---
title: Puter with AeroFTP
description: Connect Puter cloud storage to AeroFTP with the built-in WebDAV preset, your Puter username and an API token.
---

# Puter

<ProviderPlanCard id="puter" />

Puter is a cloud platform whose storage is reachable over WebDAV. AeroFTP includes a dedicated **Puter** preset with the endpoint pre-configured, so you only enter your Puter username and an API token.

The free plan gives you 200 MB of storage in total and needs no card. It is small: use it to try and evaluate Puter, not for a backup library. A paid Puter plan adds storage.

<!-- Free plan (200 MB, no card required) as Puter publishes it on puter.com/pricing, checked 2026-11-26 (app catalog, providerCatalog.ts). Prices and other figures are left out on purpose. -->

::: info Availability
The Puter preset ships in AeroFTP 4.2.8. Since AeroFTP 4.2.9 it signs in with an API token instead of the account password. On earlier versions, use the generic **WebDAV** form with the server `https://dav.puter.com/<your-username>` and port 443.
:::

::: warning Profiles saved in 4.2.8
A Puter profile saved in AeroFTP 4.2.8 with the account password is refused by Puter. Open the profile, paste an API token into the **API token** field (see [Create an API token](#create-an-api-token)) and save. The sign-in error in 4.2.9 says so. Profiles that already used a token keep working.
:::

## What You Need

- a Puter account at [puter.com](https://puter.com)
- your Puter **username** (not your email)
- a Puter **API token**

## Create an API token

1. Sign in at [puter.com](https://puter.com).
1. Open **Settings > Account > API Token** and create a token.
1. Copy it: it is shown when created. Store it securely.

## How to Connect

1. Open AeroFTP.
1. Select **Puter** from the WebDAV providers.
1. Enter your Puter **username**, the one under Settings > Account > Username in Puter, not your email.
1. Paste the token into **API token**.
1. Connect and verify the directory listing.

The server URL `https://dav.puter.com/{username}` is configured automatically: the `{username}` placeholder is replaced with the username you enter. Your Puter password is not used.

## Connection Settings

| Field | Value | Notes |
| ----- | ----- | ----- |
| Protocol | WebDAV | Built-in preset |
| Server | `https://dav.puter.com/{username}` | Auto-configured from the username |
| Port | 443 | HTTPS |
| Username | Your Puter username | Not your email: the username names your drive in the URL |
| API token | A token from Settings > Account > API Token | Replaces the password |

## Features

- **File operations**: upload, download, rename, move, and delete files and folders
- **AeroSync**: supported with size + modification time compare mode
- **Share links**: not available through WebDAV

## Related Documentation

- [Puter documentation](https://docs.puter.com)
- [WebDAV](/protocols/webdav)

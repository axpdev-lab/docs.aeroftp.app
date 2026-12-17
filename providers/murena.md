---
title: Murena Workspace with AeroFTP
description: Connect Murena Workspace to AeroFTP with the built-in WebDAV preset, your Murena user name and an app password.
---

# Murena Workspace

<ProviderPlanCard id="murena" />

Murena Workspace is a Nextcloud-based cloud hosted in the EU. AeroFTP includes a dedicated **Murena Workspace** preset with the WebDAV endpoint pre-configured, so you only enter your Murena user name and an app password.

The free plan gives you 1 GB of storage and needs no card.

<!-- Free plan (1 GB, no card) checked 2026-12-17 against the AeroFTP registry and catalog at v4.2.9 (providerPlans.ts). Prices and other figures are left out on purpose. -->

::: info Availability
The Murena Workspace preset ships in AeroFTP 4.2.9. On earlier versions, use the generic **WebDAV** form with the server `https://murena.io/remote.php/dav/files/<username>/`, port 443, your Murena user name and an app password.
:::

## What You Need

- a Murena account, at [murena.io](https://murena.io/signup)
- your Murena **user name**: the part of your address before `@murena.io` (for a legacy `@e.email` account, enter the full address, for example `user@e.email`)
- a Murena **app password**

## Create an App Password

1. Sign in to Murena Workspace in a browser.
1. Open **Settings > Security > Devices & sessions**.
1. Select **Create new app password** and copy it. Store it securely.

## How to Connect

1. Open AeroFTP.
1. Select **Murena Workspace** from the WebDAV providers.
1. Enter your Murena **user name**, without `@murena.io`.
1. Paste the app password into **App password**.
1. Connect and save the profile.

The server URL `https://murena.io/remote.php/dav/files/{username}/` is configured automatically: the `{username}` placeholder is replaced with the user name you enter, and the profile starts at the root of your files.

## Connection Settings

| Field | Value | Notes |
| ----- | ----- | ----- |
| Protocol | WebDAV | Built-in preset |
| Server | `https://murena.io/remote.php/dav/files/{username}/` | Auto-configured from the user name |
| Port | 443 | HTTPS |
| Username | Your Murena user name | The part before `@murena.io` |
| App password | An app password from Settings > Security > Devices & sessions | Use it instead of the account password |

## Features

- **File operations**: upload, download, rename, move and delete files and folders
- **Share links**: Nextcloud share links, with a generated password and an expiry
- **Trash**: browse, restore and empty the Murena trash bin
- **AeroSync**: supported
- **File versions**: not available, because Murena does not expose the Nextcloud versions endpoint

## Troubleshooting

- **`401 Unauthorized`**: check the user name (without `@murena.io`) and use an app password, not the account password.
- **`404 Not Found`**: the user name in the server URL does not match your account. Re-enter the user name exactly as Murena shows it.

## Related Documentation

- [Murena Workspace documentation](https://doc.e.foundation/workspace/)
- [Nextcloud](/providers/nextcloud)
- [WebDAV](/protocols/webdav)

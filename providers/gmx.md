---
title: GMX cloud storage with AeroFTP
description: Connect GMX cloud storage to AeroFTP with the built-in WebDAV preset, your email address and an application-specific password.
---

# GMX

<ProviderPlanCard id="gmx" />

Every GMX mail account comes with cloud storage that can be opened over WebDAV. AeroFTP includes a dedicated **GMX (WebDAV)** preset with the server already set, so you only enter your email address and an application-specific password.

A free account gives you 2 GB of storage.

<!-- Free storage, server address and sign-in method checked 2026-12-20 against the provider's own documentation and the AeroFTP 4.3.0 registry. Prices are left out on purpose. -->

::: warning Beta
This preset follows GMX's own instructions, but it has not been tested on a live account yet. If something does not work, please [open an issue](https://github.com/axpdev-lab/aeroftp/issues).
:::

::: info Availability
The GMX preset ships in AeroFTP 4.3.0. On earlier versions, use the generic **WebDAV** form with the server `https://storage-file-eu.gmx.com`, port 443, your full email address and an application-specific password.
:::

::: tip GMX international only
The preset is for accounts of [gmx.com](https://www.gmx.com). The German service at gmx.net uses a different server.
:::

## What You Need

- a GMX account, at [signup.gmx.com](https://signup.gmx.com)
- an **application-specific password**, created in your account under **Security Options > Manage application-specific passwords**. The password of your mailbox does not work here

## How to Connect

1. Open AeroFTP.
1. Select **GMX (WebDAV)** from the WebDAV providers.
1. Enter your full **email** address, for example `name@gmx.com`.
1. Paste the application-specific password into **App password**.
1. Connect and save the profile.

## Connection Settings

| Field | Value | Notes |
| ----- | ----- | ----- |
| Protocol | WebDAV | Built-in preset |
| Server | `https://storage-file-eu.gmx.com` | Pre-configured |
| Port | 443 | HTTPS |
| Email | Your full email address | For example `name@gmx.com` |
| App password | An application-specific password | Not your mailbox password |

## Keep a Free Account Active

Sign in to GMX on the web at least once every six months. A free account that nobody signs in to for six months can lose its files.

## Features

- **File operations**: upload, download, rename, move and delete files and folders
- **AeroSync**: supported
- **Share links**: not available over WebDAV

## Troubleshooting

- **Authentication fails**: use the full email address, and an application-specific password instead of the mailbox password.

## Related Documentation

- [GMX network drive help](https://support.gmx.com/cloud/network-drive/index.html)
- [WebDAV](/protocols/webdav)

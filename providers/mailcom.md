---
title: mail.com cloud storage with AeroFTP
description: Connect mail.com cloud storage to AeroFTP with the built-in WebDAV preset, your email address and an application-specific password.
---

# mail.com

<ProviderPlanCard id="mailcom" />

Every mail.com mail account comes with cloud storage that can be opened over WebDAV. AeroFTP includes a dedicated **mail.com (WebDAV)** preset with the server already set, so you only enter your email address and an application-specific password.

A free account gives you 2 GB of storage.

<!-- Free storage, server address and sign-in method checked 2026-12-20 against the provider's own documentation and the AeroFTP 4.3.0 registry. Prices are left out on purpose. -->

::: warning Beta
This preset follows mail.com's own instructions, but it has not been tested on a live account yet. If something does not work, please [open an issue](https://github.com/axpdev-lab/aeroftp/issues).
:::

::: info Availability
The mail.com preset ships in AeroFTP 4.3.0. On earlier versions, use the generic **WebDAV** form with the server `https://storage-file-us.mail.com`, port 443, your full email address and an application-specific password.
:::

## What You Need

- a mail.com account, at [signup.mail.com](https://signup.mail.com)
- an **application-specific password**, created in your account under **Security Options > Manage application-specific passwords**. The password of your mailbox does not work here

## How to Connect

1. Open AeroFTP.
1. Select **mail.com (WebDAV)** from the WebDAV providers.
1. Enter your full **email** address, for example `name@mail.com`.
1. Paste the application-specific password into **App password**.
1. Connect and save the profile.

## Connection Settings

| Field | Value | Notes |
| ----- | ----- | ----- |
| Protocol | WebDAV | Built-in preset |
| Server | `https://storage-file-us.mail.com` | Pre-configured |
| Port | 443 | HTTPS |
| Email | Your full email address | For example `name@mail.com` |
| App password | An application-specific password | Not your mailbox password |

## Keep a Free Account Active

Sign in to mail.com on the web at least once every six months. A free account that nobody signs in to for six months can lose its files.

## Features

- **File operations**: upload, download, rename, move and delete files and folders
- **AeroSync**: supported
- **Share links**: not available over WebDAV

## Troubleshooting

- **Authentication fails**: use the full email address, and an application-specific password instead of the mailbox password.

## Related Documentation

- [mail.com network drive help](https://support.mail.com/cloud/network-drive/mac.html)
- [WebDAV](/protocols/webdav)

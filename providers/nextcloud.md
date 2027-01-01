---
title: Nextcloud with AeroFTP
description: Connect Nextcloud to AeroFTP using the built-in WebDAV preset, automatic path, and app-password friendly setup.
---

# Nextcloud

<ProviderPlanCard id="nextcloud" />

Nextcloud is one of the most common WebDAV-based storage and collaboration platforms. AeroFTP includes a dedicated **Nextcloud preset** that fills the expected WebDAV path automatically.

## Why Use AeroFTP with Nextcloud

- Desktop file management for self-hosted or managed Nextcloud instances
- Dual-pane browsing, transfer queue, and saved profiles
- No need to manually remember the standard WebDAV path every time
- Good fit for self-hosted file access without relying on a browser UI

## Standard Nextcloud WebDAV Path

The usual Nextcloud WebDAV path is:

```text
/remote.php/dav/files/USERNAME/
```

You do not need to type it: enter the address you use to open Nextcloud in your browser, and AeroFTP adds the path with your username.

## How to Connect

1. Open AeroFTP.
2. Open the **Add Service** tab and choose **Nextcloud**.
3. In **Endpoint URL**, enter the address of your server, for example `https://cloud.example.com`.
4. Enter your Nextcloud username in **Username**.
5. Enter a password or, preferably, an app password in **Password or App Token**.
6. Click **Save**, then connect from the new card in **My Servers**.

## Recommended Defaults

- protocol: WebDAV over HTTPS
- address: your server only, for example `https://cloud.example.com`; the path is automatic
- use an app password if your server has 2FA enabled

## Transfer behavior in v4.2.5

AeroFTP detects Nextcloud capabilities from the connection and server responses, including configurations entered as a bare origin. Suitable uploads use Nextcloud chunked upload v2; retryable chunk failures are retried in place. Parallel file and chunk work still obeys the live session and resource limits. The WebDAV transfer pool advertises a ceiling of up to eight parallel file transfers, not eight requests for every operation. Multipart chunk concurrency is a separate limit within the provider's resource budget.

Replacing a file uses the provider's guarded replacement path rather than assuming that an overwriting WebDAV `MOVE` preserves the old destination until success. See [WebDAV](/protocols/webdav) for the transport behavior and [DAG engine](/architecture/dag-transfer-engine) for the selected runner.

Since AeroFTP 4.3.0 you can type a path that starts from your files, such as `/Documents`, in the address bar: the long `/remote.php/dav/files/USERNAME/` part is not needed.

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| 401 Unauthorized | Wrong username or password | Check the username, and create a new app password if needed |
| 404 Not Found | The WebDAV path does not match your account, for example when you sign in with an email address | Copy the WebDAV address from the settings of the Files app in Nextcloud and paste it in **Endpoint URL** |
| 2FA login fails | Main password used instead of app password | Generate an app password in Nextcloud security settings |

## Related Documentation

- [WebDAV](/protocols/webdav)
- [Quick Start](/getting-started/quick-start)

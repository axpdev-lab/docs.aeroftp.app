---
title: Blomp with AeroFTP
description: Connect Blomp to AeroFTP over OpenStack Swift with 40 GB free storage. Production-ready, live-verified against a real account.
---

# Blomp

<ProviderPlanCard id="blomp" />

[Blomp](https://blomp.com) is a cloud storage provider offering **40 GB free**, plus 40 GB for every referral who stays active, up to 400 GB. It is built on an OpenStack Swift backend, and AeroFTP connects to it through its **native Swift provider**, not through S3.

::: tip Status: production
Blomp graduated to production once its Swift backend was verified against a live account. Log in with your Blomp email and password and the container is discovered for you.
:::

## Connection Settings

You normally only supply the username and password; the preset fills in the rest.

| Field | Value |
| --- | --- |
| Protocol | OpenStack Swift (**not** S3) |
| Auth endpoint | `https://authenticate.blomp.com` (Keystone v2) |
| Username | Your Blomp login **email** |
| Password | Your Blomp account password |
| Tenant name | `storage`: fixed, identical for every Blomp account |
| Container | Named after your login email; AeroFTP resolves it automatically |

## Files Larger Than 5 GiB

OpenStack Swift caps a single object at 5 GiB, and Blomp inherits that limit. **AeroFTP handles it for you.** Above 5 GiB the upload switches automatically to Swift **Static Large Objects**: the file is split into 1 GiB segments stored under `.file-segments/{object}/`, then a manifest is written at the real object path. You upload a 40 GB file the same way you upload a 40 KB one.

Two things worth knowing:

- The segments live in the same container under `.file-segments/`. Deleting that folder by hand breaks the large objects that reference it.
- This is native Swift SLO, not a client-side chunking overlay. The object is a normal Swift large object, so other Swift clients read it correctly, you are not locked into AeroFTP to get your data back.

::: info The 403 on account listing is expected
Blomp forbids the account-level container listing that Swift normally offers, and answers `403` even for a correctly authenticated session. This is **by design on Blomp's side, not an error in your configuration and not an outage**. AeroFTP handles it by falling back to the deterministic container named after your username, so browsing and transfers work normally. If you have read older notes describing this as an unresolved upstream bug, they are out of date.
:::

## Why Use AeroFTP with Blomp

- 40 GB free storage, reaching 400 GB through referrals
- one client for Blomp alongside S3, WebDAV, SFTP, FTP and 30+ other backends
- saved profile in the encrypted vault, no plaintext credentials on disk
- AeroSync, AeroVault overlay, and the CLI all work against Blomp like any other backend

## How to Connect

1. Sign up at [blomp.com](https://www.blomp.com/).
2. In AeroFTP 4.3.1 or newer, click **Add Service**, then **Cloud Storage**, and pick **Blomp**.
3. Enter your Blomp email and password, and a profile name. Leave the rest empty.
4. Click **Save**, then open the new profile from **My Servers**.

No S3 key is needed. Blomp has its own step-by-step guide with screenshots: [How to use AeroFTP with Blomp](https://www.blomp.com/apps/aeroftp/). Questions are welcome in the [AeroFTP topic on the Blomp forum](https://support.blomp.com/viewtopic.php?t=8235).

## Current Limitations

- Each Blomp account has one container, named after the login email. Blomp does not allow creating others, so all files and folders live inside it.
- Blomp's own tests of AeroFTP 4.3.1 were done on Linux.

## Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| `403 Forbidden` when connecting | Versions before 4.3.1 can stop at the account-level listing, which Blomp forbids by design | Update AeroFTP to 4.3.1 or newer |
| Invalid credentials | Wrong Blomp email or password | Check them by signing in to the Blomp dashboard, then enter them again in AeroFTP |

## Related Documentation

- [S3-Compatible](/protocols/s3) - protocol-level technical reference
- [MinIO](/providers/minio) - reliable self-hosted S3 alternative
- [Wasabi](/providers/wasabi) - paid S3-compatible alternative with no egress fees
- [Blomp Website](https://blomp.com)

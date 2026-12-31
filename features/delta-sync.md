---
description: "On eligible SFTP sessions, send only the blocks that changed and see the savings in the sync view."
---

# Delta Sync

Delta sync is AeroFTP's bandwidth-saving transfer path for eligible SFTP sessions. Instead of re-sending an entire file after a small edit, AeroFTP can transfer only the changed blocks and show the savings directly in the sync UI.

This page is intentionally strict about scope. Delta sync is not a generic "all protocols" optimization today. It is a real, measured capability with specific requirements.

> **What's under the hood**: since v3.6.1, AeroFTP runs delta sync through **[AeroRsync](/features/aerorsync)** - a native rsync wire-protocol implementation written entirely in Rust. No client-side `rsync` binary, no `rsync.exe` bundle on Windows, no WSL requirement. The user-facing UI described below is the same on every platform.

## What You Will See In AeroFTP

When delta sync is active, AeroSync can show:

- a `delta` badge on files that actually used the delta path
- a delta savings card summarizing files optimized, bytes saved, and effective speedup
- a `classic` badge with tooltip when AeroFTP attempted delta first and then fell back to the normal transfer path

If a transfer never attempted delta at all, AeroFTP does not show the `classic` badge. That keeps the UI honest and avoids noise.

For the full sync workflow around these indicators, see [AeroSync](/features/aerosync).

## When Delta Sync Works

Today, the supported happy path is:

- protocol: `SFTP`
- authentication: an SSH key, or a password saved in the profile
- remote requirement: stock `rsync` server reachable via SSH on the remote host
- client requirement: **none** - AeroFTP ships [AeroRsync](/features/aerorsync), a native rsync protocol 31 implementation in pure Rust. No `rsync` binary needed on Linux/macOS/Windows
- product path: AeroSync / sync tree flows that request delta policy
- validation scope: Linux + macOS + Windows (cross-OS first-class as of v3.6.1, byte-identical to stock rsync 3.2.7 in CI - see [AeroRsync](/features/aerorsync) for which fixture carries which version)

When those conditions are met, AeroFTP can use the real rsync-over-SSH delta path and report the savings in the UI.

### S3 delta uploads (v4.2.0)

`aeroftp-cli put --delta` on an S3 profile sends only the changed parts of a file larger than 200 MiB, when the object was uploaded by this client before. AeroFTP keeps a local record of per-part digests of what it uploaded, compares the local file against it without reading the object back, and rebuilds the object with a multipart upload whose unchanged parts are server-side copies pinned to the object's ETag. Anything else (no record, a changed object, an archive storage class, an endpoint without ranged copy, a crypt overlay) falls back to a normal upload.

## When Delta Sync Does Not Activate

Delta sync does not activate in these cases:

- SFTP sessions with no host key fingerprint pinned from the session
- FTP / FTPS
- WebDAV / WebDAVS
- S3-compatible storage, except the S3 delta upload described above
- OAuth cloud APIs such as Google Drive, Dropbox, OneDrive, Box, pCloud, and similar providers

Those transfers still work normally. They just use the classic transfer path instead of delta.

## Current Validation Matrix

This is the current documented validation state as of April 23, 2026:

| Target / class | Delta status | Validation state | Notes |
| --- | --- | --- | --- |
| Generic SFTP with SSH key auth + remote `rsync` | Supported | Validated | Confirmed on the live Docker SFTP fixture using the real product path |
| SFTP password-only sessions | Classic only | Superseded (May 2026): eligible when the password is saved in the profile | Confirmed on the password-only Docker fixture |
| WD MyCloud HD (`SSH MyCloud HD`) | Classic only | Validated | Real saved profile; password-auth makes the session non-eligible by design |
| Synology DSM | Expected to be eligible if configured with key auth + `rsync` | Pending wider validation | Not yet available in the current workspace matrix |
| TrueNAS SCALE | Expected to be eligible if configured with key auth + `rsync` | Pending wider validation | Not yet available in the current workspace matrix |
| Hetzner Storage Box | Expected to be eligible if configured with key auth + `rsync` | Pending wider validation | Not yet available in the current workspace matrix |
| OVH Public Cloud | Expected to be eligible if configured with key auth + `rsync` | Pending wider validation | Not yet available in the current workspace matrix |

This table is intentionally conservative. AeroFTP only claims validation where we already have live evidence.

## Why You May See The `classic` Badge

The `classic` badge means:

- AeroFTP did try the delta route first
- the session or remote endpoint could not complete that path
- the transfer then completed safely through the normal classic path

Typical causes include:

- remote `rsync` not installed
- remote `rsync` not executable for that account
- session not delta-eligible
- remote capability mismatch discovered during the probe

The tooltip explains the sanitized fallback reason when one is available.

## Why You May Not See Any Delta Badge

Check these points in order:

1. Make sure the server is an SFTP target (or, for a large upload, an S3 object this client uploaded before).
2. Make sure the SFTP session has a pinned host key and either an SSH key or a saved password.
3. Make sure `rsync` is installed on the remote host and available to the same user AeroFTP logs in with.
4. Make sure the sync flow is actually running with delta policy enabled.
5. If the transfer completed with no badge at all, AeroFTP likely stayed on the classic path from the beginning.

## Is Fallback Safe?

Yes. Fallback to the classic path is the normal non-eligible behavior.

Two important details:

- non-eligible or capability-mismatch cases can fall back to classic cleanly
- security-critical failures such as SSH host-key problems are treated as hard errors and are not silently downgraded

That separation is deliberate: AeroFTP does not hide security failures behind a successful classic retry.

## Power User Checklist

If you want delta sync to work reliably:

- use SFTP with an SSH key, or a password saved in the profile
- verify `rsync --version` on the remote host
- keep the same account and remote path stable between runs
- prefer servers with predictable Unix tooling and standard OpenSSH behavior

If your server is a NAS appliance, the deciding factor is usually not the brand. It is whether your saved profile holds an SSH key or a saved password, and whether the box exposes a usable `rsync` binary to that SSH account.

## Developer Notes

At the engineering level, the current contract distinguishes three outcomes:

- `used_delta`
- `fallback_reason`
- `hard_error`

That distinction is what allows AeroFTP to show `delta` and `classic` honestly without conflating non-eligibility with security failures.

For the public implementation scope, protocol compatibility and dated validation evidence, see [AeroRsync](/features/aerorsync) and the [DAG transfer engine](/architecture/dag-transfer-engine).

## Related Pages

- [AeroRsync](/features/aerorsync) - the native rsync engine that powers this feature
- [AeroSync](/features/aerosync)
- [SFTP](/protocols/sftp)
- [Hetzner Storage Box](/providers/hetzner-storage-box)

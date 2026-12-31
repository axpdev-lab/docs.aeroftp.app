---
title: Backblaze B2 Native API
description: "Connect AeroFTP to Backblaze B2 with the native v4 API for first-class behavior: proper folder semantics, non-atomic server-side copy/delete renames, file versioning, and 24-hour token reauthorization."
---

# Backblaze B2

> The native B2 API is Backblaze's own HTTP API for B2 buckets. It is a different protocol from the S3-compatible API on the same service. Backblaze announced it on 22 September 2015, opened a public beta in December 2015, and made it generally available on 28 June 2016.
>
> The client exchanges an application key for a token that lasts about a day, then calls named operations such as `b2_list_file_names` and `b2_upload_file`. A large file is a start, parts, then finish sequence. In AeroFTP the native v4 API is the recommended new connection. The [S3 preset](/protocols/s3) remains for a config that already speaks S3.

Backblaze B2 has been one of AeroFTP's object stores since v1.0, first through that S3 preset. The native API is the path that has prefix folders, non-atomic server-side copy/delete renames, and file versions.

Both options remain available. The native backend is recommended for new connections and for any workflow that uses folders, renames, or versions; the S3-compatible preset stays useful for tools that already standardize on S3 (e.g. shared rclone configs).

## Native vs S3-Compatible

| Capability | Native B2 v4 | S3-compatible |
| ---------- | ------------ | ------------- |
| Auth | `applicationKeyId` + `applicationKey` | Access Key + Secret Key (S3-style) |
| Folders | Real prefix + delimiter listing, `.bzEmpty` placeholders | Emulated via `/` prefix |
| Rename (non-atomic) | Server-side copy, then source deletion; chunked copy for large files | Copy + delete, no native rename |
| Large uploads | `start_large_file` workflow (5 MB-5 GB parts, 10 000 part cap) | S3 multipart |
| File versioning | First-class (`b2_list_file_versions`, restore via server-side `b2_copy_file`) | First-class (S3 versioning) |
| Share links | Presigned URL for one file (1 second to 7 days, read-only) | S3 presigned URLs |
| Unfinished upload cleanup | `b2_list_unfinished_large_files` + `b2_cancel_large_file` | S3 abort multipart uploads |
| Token lifecycle | 24-hour token, auto-reauthorized on expiry | Per-request signing, no session token |
| Throughput limits | Up to ~1 GB/s per file with chunked uploads | Same; multipart limits apply |
| Cost surface | Dashboard storage + download bytes | Same |

The native backend gives you a properly typed view of B2: when you list `/photos/` you get back the entries that actually live under that prefix, not whatever S3-emulation layer the gateway happens to materialize. Renames copy the object server-side, then delete the source version. These are separate, non-atomic phases: if source deletion fails, AeroFTP reports an error and both names can remain. No file payload needs to pass through the client for this server-side copy.

The S3-compatible preset is unchanged, it continues to dispatch through AeroFTP's S3 stack and benefits from the same multi-tab, multipart, and retry hardening as AWS S3.

## Connection Settings (Native)

| Field | Value | Notes |
| ----- | ----- | ----- |
| Application Key ID | The `keyID` shown next to your application key in the B2 dashboard | Stored encrypted in the Universal Credential Vault |
| Application Key | The `applicationKey` value (only shown once at creation) | Stored encrypted in the Universal Credential Vault |
| Bucket | The bucket name (not the bucket ID) | AeroFTP resolves the bucket ID on connect |

There is **no endpoint field**. The native backend calls `b2_authorize_account`, which returns the regional `apiUrl` and `downloadUrl` for your account; AeroFTP routes every subsequent call through those URLs automatically.

To create an Application Key:

1. Sign in at the [Backblaze B2 dashboard](https://secure.backblaze.com/b2_buckets.htm).
2. Open **Application Keys** under the App Keys menu (`https://secure.backblaze.com/app_keys.htm`).
3. Click **Add a New Application Key**.
4. Give the key a name, scope it to a single bucket if possible, and select the permission set that matches your workflow (read, read+write, etc.).
5. Copy the `keyID` and `applicationKey` immediately: the application key is shown only once.
6. In AeroFTP, choose **Backblaze B2 (Native)** from the protocol selector and paste the values into the Application Key ID, Application Key, and Bucket fields.

Permissions tip: AeroFTP needs `listFiles`, `readFiles`, and (for upload, delete, rename) `writeFiles` and `deleteFiles`. Share links also need `shareFiles`.

## Folder Semantics

B2 itself does not have folders, every object is identified by its full file name. The native backend follows the convention used by the official Backblaze tooling:

- A "folder" is rendered as a delimiter-listed prefix (e.g. `photos/2024/`).
- An empty folder is materialized as a placeholder file named `.bzEmpty` inside that prefix. AeroFTP creates this on `mkdir` and hides it on `rmdir`, which refuses a folder that still has files.
- `rmdir_recursive` walks the prefix with no delimiter, hiding every file underneath. This is destructive: there is no soft-delete confirmation step.

`.bzEmpty` placeholders are filtered out of directory listings so they don't pollute your folder view, and they don't count against the 10 000-cap-per-listing pagination because they are tiny.

## Uploads

The native backend chooses an upload strategy based on file size:

- **≤ 200 MB**: single-shot `b2_upload_file` POST to a freshly minted `b2_get_upload_url` endpoint. Includes the `x-bz-content-sha1` header for end-to-end integrity, and propagates the local file's modification time via `x-bz-info-src_last_modified_millis`.
- **> 200 MB**: chunked workflow: `b2_start_large_file` → `b2_get_upload_part_url` → repeated `b2_upload_part` (100 MB recommended part size, 5 MB minimum except for the last part) → `b2_finish_large_file`. The implementation enforces B2's 10 000-part hard limit; with 100 MB parts that is a 1 TB ceiling per file.

AeroFTP reads the local file part by part and sends up to four parts at a time, so a large upload uses up to about 400 MB of memory. The source modification time is recorded only on single-shot uploads. Each part carries its own SHA-1 checksum for integrity.

## Downloads

Downloads stream from the regional `downloadUrl` returned by `b2_authorize_account`. AeroFTP writes incoming bytes to a `<target>.aerotmp` companion file and renames it atomically on success, partial downloads can never replace a finished local copy. If a download is interrupted, the temp file remains and gets cleaned up on the next attempt; no zero-byte target file is ever produced.

The in-memory variant (`download_to_bytes`, used by previews) issues a `Range: bytes=0-N` request capped to AeroFTP's `MAX_DOWNLOAD_TO_BYTES` budget. Anything larger should go through the streaming path.

## Renames and Server-Side Copy

`rename` performs a server-side copy followed by source deletion; it is not atomic, and both names can exist between these phases. The client does not stream the payload. The implementation picks the right B2 endpoint automatically:

- **≤ 5 GB**: single-shot `b2_copy_file` + `b2_delete_file_version` on the source. One round trip per phase.
- **> 5 GB**: chunked `b2_copy_part` workflow: `b2_start_large_file` → loop of `b2_copy_part` with `Range: bytes=N-M` headers (one part per 100 MiB chunk by default) → `b2_finish_large_file` with the part SHA-1 array → `b2_delete_file_version` on the source. The 10 000-part cap and the 5 MB minimum-part rule from upload also apply here, giving an effective ceiling of ~1 TB. B2's hard ceiling on single files is 10 TB.

If the chunked workflow fails mid-way, AeroFTP issues `b2_cancel_large_file` to release the parts already copied so they don't accrue storage charges.

If source deletion fails after the copy, AeroFTP returns an error and both names can remain. Check both paths before retrying or removing either copy.

The `contentSha1` field returned by `b2_copy_part` is the literal string `"none"` whenever the source was itself a chunked-uploaded large file (B2 has no whole-file hash to copy). `b2_finish_large_file` accepts `"none"` entries in `partSha1Array` and AeroFTP rounds them through unchanged.

## Versioning

B2 keeps every version of every file by default, uploading the same key twice produces two `fileId`s with distinct `uploadTimestamp`s. AeroFTP exposes this through the standard versioning API:

- `list_versions(path)` walks `b2_list_file_versions` paginated by `(nextFileName, nextFileId)`, filters to entries matching the requested key, and returns one `FileVersion` per version. Hide markers (B2's soft-delete tombstones) are surfaced with `size = 0` so the UI can render them as `"deleted at <time>"` rows.
- `download_version(_, version_id, local_path)` streams `b2_download_file_by_id` straight to disk via the same atomic `.aerotmp` rename used by regular downloads.
- `restore_version(path, version_id)` replays the chosen version through `b2_copy_file` so it becomes the new latest version under the original `fileName`: no client byte transfer.

There is no time limit on B2 versioning beyond what the bucket lifecycle rule allows. If your bucket is configured to "Keep only the last version", older versions are pruned by B2's lifecycle process and disappear from `list_versions` accordingly.

## Share Links

A share link is a presigned URL (Signature Version 4) on Backblaze's S3-compatible endpoint. It opens one file, read-only, and carries no application key.

| Capability | Supported | Notes |
| ---------- | --------- | ----- |
| Custom expiration | Yes | 1 second to 7 days (604,800s); default 24h. Out-of-range values are clamped, and a link never outlives the application key's own expiry. |
| Password | No | B2 has no password layer; expiration is the only access control. |
| Permission tiers | No | Links are read-only. |
| Folders | No | Files only. |
| List existing links | No | B2 keeps no list of signed URLs. |
| Revoke | No | A single link cannot be revoked; it expires on schedule. |

The application key needs the `shareFiles` and `readFiles` capabilities. Without them AeroFTP refuses to make the link and names the missing capability.

## Cleanup of Unfinished Uploads

When a chunked upload starts via `b2_start_large_file` and never finishes (network drop, process kill, app crash), the parts already uploaded continue to count toward stored bytes (and toward your bill) until the session is explicitly cancelled. The backend has two B2-specific helpers for this housekeeping:

- `B2Provider::list_unfinished_uploads()` walks `b2_list_unfinished_large_files` to exhaustion and returns one `B2UnfinishedUpload` per session, with the original `fileId`, `fileName`, `uploadTimestamp`, and `contentType`.
- `B2Provider::cancel_unfinished_upload(file_id)` invokes `b2_cancel_large_file` to release the parts. Idempotent at the API level: a 404 means the session was already finalized or cancelled.

These are library functions: no GUI or CLI command calls them. The CLI `cleanup` command removes orphaned `.aerotmp` files only. To remove abandoned large uploads, set a lifecycle rule on the bucket or cancel them with Backblaze's own tools.

## Auth Token Lifecycle

The token returned by `b2_authorize_account` is valid for 24 hours. Every native operation transparently retries once on `expired_auth_token` / `bad_auth_token`: the first failure triggers a single re-authorize call, then the original operation is replayed against the refreshed token. If reauthorization fails, the original error is surfaced unchanged. The retry policy applies to listing, navigation, downloads, uploads (small and large bootstrap), folder operations, renames, and stat: see `is_b2_token_failure` and the per-method wiring in [`src-tauri/src/providers/b2.rs`](https://github.com/axpdev-lab/aeroftp/blob/v4.3.1/src-tauri/src/providers/b2.rs).

The implementation explicitly does **not** retry on:

- Permission denials (mapped to `PermissionDenied`).
- Server-side errors (`5xx`, mapped to `ServerError`).
- Range failures (`416`, mapped to `InvalidConfig`).
- Generic auth-parse errors (e.g. malformed JSON in the token response).

Retrying those would burn HTTP round-trips without changing the outcome.

## Pagination

B2 listings are paginated via `nextFileName`. The native backend follows the cursor until exhaustion with `maxFileCount = 1000` per page, which matches B2's recommended page size. Because the master auth token is refreshed on the first round if needed, multi-page listings of millions of files do not need to plan for token expiry mid-walk.

## CLI Usage

The native backend uses the saved connection profile's bucket and application key:

```bash
aeroftp-cli ls --profile "My B2 Native" / --json
aeroftp-cli put --profile "My B2 Native" ./backup.tar.gz /backups/2026/backup.tar.gz
aeroftp-cli get --profile "My B2 Native" /backups/2026/backup.tar.gz ./backup-copy.tar.gz
aeroftp-cli mv --profile "My B2 Native" /reports/draft.pdf /reports/final.pdf
aeroftp-cli sync --profile "My B2 Native" ./local/ /remote/ --direction upload --dry-run --json
```

Listing the result confirms its presence, not full byte integrity. Verify a downloaded copy against the source when validating a backup. Review the dry-run before executing sync. The isolated integration harness is documented in [`integration_b2.rs`](https://github.com/axpdev-lab/aeroftp/blob/a6d3a126e83b5359f9dbeb1f85f021f5e0386368/src-tauri/tests/integration_b2.rs).

## Common Issues

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| `Bucket '<name>' not found or not accessible` | Application Key is restricted to a different bucket, or the name is misspelled | Verify the bucket name in the B2 dashboard; check the key's bucket scope |
| `applicationKeyId required` / `applicationKey cannot be empty` | Empty value submitted | All three fields (keyID, key, bucket) are required |
| `file name + metadata exceed B2 header budget (7000 bytes)` | The composed file name plus URL-encoded metadata is too large | Shorten the file name or reduce custom metadata; the limit is set by B2's header size cap, and it is 2048 bytes on buckets with server-side encryption or Object Lock |
| `source file is N bytes; B2 caps single files at 10 TB` | Tried to rename or upload a file above B2's hard 10 TB ceiling | This is a B2 limit; split the file or store it in a different bucket as multiple objects |
| `rename would require N parts, exceeding B2's 10 000 cap` | File > ~1 TB at default 100 MiB part size | The part size is fixed at 100 MiB, so a larger file cannot be renamed from AeroFTP |
| `exceeded B2 limit of 10000 parts` | Very large file with too-small a part size | The 100 MB recommended part size handles up to 1 TB; this only triggers on pathological inputs |
| `token expired/invalid` followed by a successful retry (in logs) | Normal 24-hour token rotation | This is expected: AeroFTP reauthorized transparently; no action needed |

## Tips

- Use a dedicated bucket per workflow (backups, builds, dataset shipments). B2 charges by stored bytes regardless of bucket count, and per-bucket Application Keys give you tight scoping.
- B2's free tier covers 10 GB stored and 1 GB of downloads per day. The integration test suite uses ~250 MB in transient storage, well within the free quota.
- The native backend records B2's `contentLength` as size and `uploadTimestamp` as `RemoteEntry.modified`. This timestamp is upload time, not the source file's modification time: listings do not read `src_last_modified_millis`, even when an upload wrote that metadata. Where sync falls back to size and timestamps, it therefore compares against remote upload time. B2 exposes SHA-1 rather than a digest comparable to the local SHA-256; CLI `check --checksum` and `reconcile --checksum` use their documented size fallback when no comparable digest is available. For full content validation, explicitly compute the same algorithm on both objects with `hashsum`; a remote hash can require a full download.
- If you previously connected via the S3-compatible preset and want to migrate, save a new profile against the native backend; existing servers in the registry are renamed "Backblaze B2 (S3-compat)" with a legacy disclaimer but continue to work indefinitely.

## Related Documentation

- [Backblaze B2 setup guide](/providers/backblaze-b2): quick walkthrough for first-time users.
- [S3-Compatible Storage](/protocols/s3): the legacy path through AeroFTP's S3 stack.
- [Provider Reference](/advanced/provider-reference): feature matrix across the protocols and providers documented there.

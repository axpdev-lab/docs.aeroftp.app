# Provider Reference

Technical reference for the storage protocols and providers documented on this page, grouped by connection type. This page is a selection, not the catalogue: Blomp, GitLab, native Backblaze B2, Dosya, Immich and Drime are supported too and have their own pages.

AeroFTP v4.3.1 supports **8 transport protocols**, **27 native provider integrations** and **65 pre-configured presets**, reaching **72 providers** over **89 connection methods**. Add Services shows **98 tiles**, counting the blank forms and the AeroShare tile as well. Those figures are generated from the code into [`docs/PROVIDER-INVENTORY.json`](https://github.com/axpdev-lab/aeroftp/blob/v4.3.1/docs/PROVIDER-INVENTORY.json) at the `v4.3.1` tag, and CI fails when they drift, so quote them from there rather than counting the tables on this page.

## Server Protocols

Direct server connections using standard protocols.

| Protocol | Rust Crate | Auth Method | Default Port | TLS |
|----------|-----------|-------------|-------------|-----|
| FTP | suppaftp 13.1.0 | Username/Password | 21 | Optional (FTPS) |
| FTPS | suppaftp 13.1.0 | Username/Password | 21 / 990 | Explicit / Implicit |
| SFTP | russh 0.67.1 | Password / Key | 22 | SSH (built-in) |
| SCP | russh 0.67.1 | Password / Key | 22 | SSH (built-in) |
| WebDAV | reqwest 0.13 | Username/Password | 443 | HTTPS |
| S3-Compatible | reqwest 0.13 | Access Key + Secret (HMAC-SHA256) | 443 | HTTPS |

### FTP / FTPS

| Feature | Details |
|---------|---------|
| API | RFC 959 (FTP), RFC 4217 (FTPS) |
| Commands | MLSD, MLST, FEAT, PASV, EPSV |
| TLS modes | None, Explicit (AUTH TLS), Implicit, ExplicitIfAvailable |
| Upload | Streaming via `STOR` |
| Special | A failed explicit TLS upgrade stops the connection. Plaintext is the None mode |

### SFTP

| Feature | Details |
|---------|---------|
| API | SSH File Transfer Protocol v3 |
| Auth | Password, private key (RSA/Ed25519/ECDSA) |
| Upload | Streaming |
| Special | TOFU host key verification (PuTTY-style dialog), symlink directory detection. Falls back to SCP when the server has no SFTP subsystem, unless the profile disables that. |

### SCP

| Feature | Details |
|---------|---------|
| API | Legacy `scp -t` / `scp -f`, plus a POSIX shell for listings |
| Auth | The same SSH login as SFTP |
| Upload | Whole file. An interrupted upload restarts. A download can resume. |
| Special | For SSH servers without SFTP, including stock OpenWrt. See [SCP](/protocols/scp). |

### WebDAV

| Feature | Details |
|---------|---------|
| API | RFC 4918 |
| XML parser | quick-xml 0.43 (event-based) |
| Upload | Streaming `PUT` |
| Presets | Nextcloud, Seafile, CloudMe, Mail.ru Cloud (v4.2.1), custom |
| Special | Root boundary enforcement (`initial_path`) |

### S3-Compatible

| Feature | Details |
|---------|---------|
| API | AWS S3 REST API |
| Auth | AWS Signature v4 (HMAC-SHA256) |
| Upload | Multipart; part sizing follows the transfer path and object size |
| Pagination | `continuation-token` loop |
| Presets | AWS, Wasabi, DigitalOcean Spaces, Backblaze B2, Cloudflare R2, Storj, Alibaba OSS, Tencent COS, Yandex Object Storage, MinIO, IBM Cloud Object Storage (v4.2.1), custom |
| Special | R2 Account ID field with auto-computed endpoint |

## OAuth Cloud Providers

Cloud storage services using OAuth2 for authentication.

| Provider | Auth | Free Tier | API Base URL |
|----------|------|-----------|-------------|
| Google Drive | OAuth2 PKCE | 15 GB | `https://www.googleapis.com/drive/v3` |
| Dropbox | OAuth2 PKCE | 2 GB | `https://api.dropboxapi.com/2` |
| OneDrive | OAuth2 PKCE | 5 GB | `https://graph.microsoft.com/v1.0` |
| Box | OAuth2 PKCE | 10 GB | `https://api.box.com/2.0` |
| pCloud | OAuth2 PKCE | 10 GB | `https://api.pcloud.com` / `https://eapi.pcloud.com` |
| Zoho WorkDrive | OAuth2 | 5 GB | `https://www.zohoapis.{region}/workdrive/api/v1` |
| Koofr | Email + app password | 10 GB | `https://app.koofr.net/api/v2.1` |
| Yandex Disk | OAuth2 | 5 GB | `https://cloud-api.yandex.net/v1/disk` |

### Google Drive

| Feature | Details |
|---------|---------|
| Upload | Resumable (multipart for small files) |
| Trash | Full lifecycle (list, restore, permanent delete) |
| Versions | List, download, restore |
| Share links | Viewer/editor permissions |
| Special | Starring, comments |
| Rate limit | 12,000 queries / 100 seconds |

### Dropbox

| Feature | Details |
|---------|---------|
| Upload | Chunked sessions for files >150 MB |
| Trash | List, restore, permanent delete |
| Special | Content hash |
| Rate limit | App-based, burst-friendly |

### OneDrive

| Feature | Details |
|---------|---------|
| Upload | Resumable for files >4 MB (auto-threshold) |
| Trash | Recycle bin with restore and permanent delete |
| Versions | List, download, restore |
| Share links | View/edit, expiry date |
| Rate limit | Throttled via `Retry-After` header |

### Box

| Feature | Details |
|---------|---------|
| Upload | Chunked for files >50 MB |
| Trash | Full lifecycle |
| Special | Comments, collaborations, tags (inline chips), watermark (Enterprise), folder locks (Enterprise), PRO badge system |
| Rate limit | 1,000 API calls / minute |

### pCloud

| Feature | Details |
|---------|---------|
| Upload | Single request; the transfer queue uses a chunked session from 4 GiB. AeroCloud background sync always sends a single request |
| Regions | US (`api.pcloud.com`) and EU (`eapi.pcloud.com`) |
| Share links | Download links with optional expiry |
| Quota | Storage quota reporting |

### Zoho WorkDrive

| Feature | Details |
|---------|---------|
| Regions | US, EU, IN, AU, JP, UK, CA, SA (8 endpoints) |
| Upload | Multipart |
| Trash | Restore and permanent delete |
| Versions | List, download, restore/promote |
| Special | Team ID auto-detection |

### Koofr

| Feature | Details |
|---------|---------|
| Upload | Multipart |
| Auth | Email + app password |
| Trash | List, restore, empty |
| Special | EU-based (Slovenia), 10 GB free |

### Yandex Disk

| Feature | Details |
|---------|---------|
| Upload | URL-based (get upload URL, then PUT) |
| Trash | List, restore, permanent delete, empty |
| Share links | Public links |
| Special | OAuth client ID/Secret configurable in Settings |

## API Key / Token Providers

Cloud storage services using API keys, bearer tokens, or session-based authentication.

| Provider | Auth | Free Tier | API Base URL |
|----------|------|-----------|-------------|
| Proton Drive | Browser sign-in, encrypted native session; optional official CLI | 5 GB | `https://drive-api.proton.me` |
| MEGA | Email/Password (AES-ECB) | 20 GB | `https://g.api.mega.co.nz` |
| 4shared | OAuth 1.0 (HMAC-SHA1) | 15 GB | `https://api.4shared.com/v1_2` |
| Filen | Email/Password | 10 GB | `https://gateway.filen.io` |
| Internxt | Email/Password + optional 2FA | 1 GB | `https://gateway.internxt.com` |
| FileLu | API Key | 1 GB at signup (+ bonus programs) | `https://filelu.com/api` |
| OpenDrive | Session (login) | 5 GB | `https://dev.opendrive.com/api/v1` |
| kDrive | Personal API token | See provider page | `https://api.infomaniak.com/3/drive/{drive_id}` |
| Jottacloud | Personal Login Token, then OIDC refresh token | See provider page | `https://jfs.jottacloud.com` |

### kDrive

| Feature | Details |
|---------|---------|
| Upload | Multipart |
| Pagination | Cursor-based |
| Special | Drive ID required, Infomaniak account |

### MEGA

| Feature | Details |
|---------|---------|
| Auth | Email + password-derived AES key (AES-128-ECB) |
| Upload | Direct encrypted upload |
| Encryption | Client-side E2E encryption |
| Special | Obfuscated file/folder IDs |

### 4shared

| Feature | Details |
|---------|---------|
| Auth | OAuth 1.0 (HMAC-SHA1, RFC 5849) |
| Rust module | `oauth1.rs` (reusable) |
| Upload | Multipart |
| Pagination | ID-based |
| Special | Custom `string_or_i64` deserializer for Long IDs |

### Filen

| Feature | Details |
|---------|---------|
| Auth | Email/Password + optional 2FA |
| Encryption | Client-side E2E encryption |
| Upload | Chunked encrypted upload |
| 2FA | Always sends `twoFactorCode` field (`"XXXXXX"` default when not set) |

### Internxt

| Feature | Details |
|---------|---------|
| Auth | Email/Password + optional 2FA |
| Encryption | Zero-knowledge E2E |
| Upload | Encrypted chunks |
| Special | Native encrypted provider integration |

### FileLu

| Feature | Details |
|---------|---------|
| Auth | API Key |
| Upload | Multipart |
| Trash | List deleted, restore file/folder, permanent delete |
| Special | 10 extra commands: `set_file_password`, `set_file_privacy`, `clone_file`, `set_folder_password`, `set_folder_settings`, `list_deleted_files`, `restore_deleted_file`, `restore_deleted_folder`, `permanent_delete_file`, `remote_url_upload` |
| Presets | Also accessible via FTP, FTPS, WebDAV, S3 |

### OpenDrive

| Feature | Details |
|---------|---------|
| Auth | Session-based (login endpoint) |
| Upload | Direct upload |
| Trash | List, restore, permanent delete |
| Checksums | No server-side checksum exposed by this backend |
| Compression | zlib |
| Share links | Expiring public links |
| Special | Native session-backed provider integration |

### Jottacloud

| Feature | Details |
|---------|---------|
| Auth | Personal Login Token, then OIDC refresh token |
| Upload | JFS upload allocation and streamed content |
| Special | Native JFS API, quota and dedicated trash management; no share links or versions |

## Special Protocols

| Provider | Auth | API Base URL | Purpose |
|----------|------|-------------|---------|
| Azure Blob | Shared Key / SAS Token | `https://{account}.blob.core.windows.net` | Enterprise blob storage |
| GitHub | Device sign-in, Personal Access Token or GitHub App key | `https://api.github.com` | Repository file access |

### Azure Blob Storage

| Feature | Details |
|---------|---------|
| Auth | Shared Key (HMAC-SHA256) or Shared Access Signature (SAS) |
| XML parser | quick-xml 0.43 (event-based) |
| Upload | Block blobs (PUT) |
| Pagination | `NextMarker` loop |
| Special | Container-level access |

### GitHub

| Feature | Details |
|---------|---------|
| Auth | Device sign-in, Personal Access Token (PAT) or GitHub App `.pem` key |
| API | GitHub REST API v3 |
| Upload | Base64-encoded content via Contents API |
| Special | Repository and branch selection, commit-based versioning |

## StorageProvider Trait

All protocols implement a unified `StorageProvider` trait. Its core operations include:

| Method | Description |
|--------|-------------|
| `connect()` | Establish connection |
| `disconnect()` | Close connection |
| `list()` | List directory contents |
| `cd()` / `cd_up()` | Navigate directories |
| `mkdir()` | Create directory |
| `delete()` / `rmdir()` | Delete file / directory |
| `rename()` | Rename or move entry |
| `download()` | Download with progress |
| `upload()` | Upload with progress |
| `stat()` | Get file metadata |
| `find()` | Search for files |
| `delete_permanent()` | Delete without keeping a trash copy, where supported |
| `create_share_link()` | Generate sharing link |
| `storage_info()` | Query storage usage |
| `list_versions()` / `download_version()` / `restore_version()` | Version management |

## Dependency Summary

| Crate | Version | Used By |
|-------|---------|---------|
| suppaftp | 13.1.0 (pinned fork) | FTP, FTPS |
| russh | 0.67.1 | SFTP, SCP and the terminal's SSH shell |
| ssh2 | 0.9 (vendored OpenSSL) | Transport of [AeroRsync](/features/aerorsync) delta sessions |
| reqwest | 0.13 | All HTTP-based protocols |
| quick-xml | 0.43 | WebDAV, Azure Blob, S3 |
| tokio-util | 0.7 | Streaming I/O |
| secrecy | 0.10 | All credential handling |

::: info FTP dependency
AeroFTP v4.3.1 uses suppaftp 13.1.0 pinned to a reviewed fork revision in `src-tauri/Cargo.toml`. The FTP control-reply bound and implicit-FTPS protected data connections are retained. For exact dependency revisions, use the release's `Cargo.lock` and manifest.
:::

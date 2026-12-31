# Protocol Overview

> Verified against AeroFTP v4.3.1, tag `v4.3.1`, inventory [`docs/PROVIDER-INVENTORY.json`](https://github.com/axpdev-lab/aeroftp/blob/v4.3.1/docs/PROVIDER-INVENTORY.json). Provider plan figures are snapshots; confirm current terms with the provider.

The total is **89 connection methods** across **72 providers**. One company on two protocols counts twice. Add Services shows **98 tiles**: that screen also includes the blank forms and the AeroShare tile. The three lines under the total are not a sum of it.

1. **8 transport protocols** - FTP, FTPS, SFTP, SCP, WebDAV, S3, Azure Blob, OpenStack Swift. Native wire-level support, implemented in Rust with full streaming.
2. **27 native provider integrations** - dedicated OAuth2 / API key / SDK code paths per provider (Backblaze B2, Box, Cloudinary, Dosya, Drime Cloud, Dropbox, FileLu, Filen, 4shared, GitHub, GitLab, Google Drive, ImageKit, Immich, Internxt, Jottacloud, kDrive, Koofr, MEGA, OneDrive, OpenDrive, pCloud, Proton Drive, Twake Drive, Uploadcare, Yandex Disk, Zoho WorkDrive). Available sharing, server-side copy, chunking and sync capabilities depend on the backend and selected connection mode.
3. **65 pre-configured presets** - server URL, port, base path, password-generation deep-link auto-filled for compatible services on top of the protocols above. Visible in the Discover catalog (S3-compatible endpoints, WebDAV-compatible servers, Swift services such as Blomp, SourceForge, etc.).

Each transport page opens with a short introduction: what the protocol is, when it was first published, who designed it, and how a transfer works.

AeroFTP-managed credentials are encrypted in the Universal Vault; its passphrase protection depends on the selected [key mode](/security/credentials). Externally managed sessions, including official Proton CLI sessions, remain in the external client's own credential storage. The GUI, CLI, AeroAgent and MCP reuse the `StorageProvider` abstraction. A shared trait does not make every provider feature available on every surface.

## Protocol Comparison

### Transport Protocols (8)

| # | Protocol | Auth Method | Encryption | Free Storage |
|---|----------|-------------|------------|-------------|
| 1 | [FTP](ftp.md) | Password | None | N/A (self-hosted) |
| 2 | [FTPS](ftp.md) | Password | TLS/SSL (Explicit/Implicit) | N/A (self-hosted) |
| 3 | [SFTP](sftp.md) | Password / SSH Key | SSH | N/A (self-hosted) |
| 4 | [SCP](scp.md) | Password / SSH Key | SSH | N/A (self-hosted) |
| 5 | [WebDAV](webdav.md) | Password (Basic + Digest) | HTTPS | Varies by provider |
| 6 | [S3-Compatible](s3.md) | Access Key + Secret | HTTPS + SSE | Varies by provider |
| 7 | [Azure Blob](azure.md) | HMAC / SAS Token | HTTPS + SSE | Pay-as-you-go |
| 8 | [OpenStack Swift](swift.md) | Username + Password (Keystone v2 or TempAuth v1; v3 is not supported) | HTTPS (Blomp storage: plain HTTP) | Varies by provider |

### Native Provider Integrations (Browser Authorization)

These integrations use provider authorization or an existing authorized token, as identified in each row. For browser-based flows, AeroFTP opens the provider's authorization page and stores the resulting credentials in the encrypted vault.

| Provider | Auth Method | Encryption | Free Storage |
|----------|-------------|------------|-------------|
| [Google Drive](/providers/google-drive) | OAuth2 PKCE | HTTPS + at-rest | 15 GB |
| [Dropbox](/providers/dropbox) | OAuth2 PKCE | HTTPS + at-rest | 2 GB |
| [OneDrive](/providers/onedrive) | OAuth2 PKCE | HTTPS + at-rest | 5 GB |
| [Box](/providers/box) | OAuth2 PKCE | HTTPS + at-rest | 10 GB |
| [pCloud Drive](/providers/pcloud) | OAuth2 PKCE | HTTPS + at-rest | 2 GB at signup, up to 10 GB |
| [Zoho WorkDrive](/providers/zoho) | OAuth2 PKCE (8 regional endpoints) | HTTPS + at-rest | 5 GB |
| [Yandex Disk](/providers/yandex) | OAuth2 token; optional browser PKCE with your own client | HTTPS | 5 GB |
| [4shared](/providers/4shared) | OAuth 1.0 (HMAC-SHA1) | HTTPS | 15 GB |
| [Twake Drive](/providers/twake) | OAuth2 PKCE on your own instance | HTTPS | 5 GB (Discovery plan) |

### Native Provider Integrations (API Key / Token / Session)

Authentication via passwords, API keys, session tokens or personal access tokens, with provider-specific sign-in. Proton native mode uses browser sign-in; official CLI mode uses the session managed by that external client.

| Provider | Auth Method | Encryption | Free Storage |
|----------|-------------|------------|-------------|
| [Proton Drive](/providers/proton-drive) | Browser sign-in (native), or official CLI session | Client-side encryption | See provider page |
| [MEGA](/providers/mega) | Password (Native API or MEGAcmd) | Client-side AES | 20 GB |
| [Filen](/providers/filen) | Account password + optional 2FA (auth v1/v2/v3) | Client-side AES-256-GCM | 10 GB |
| [Internxt](/providers/internxt) | Account password + optional 2FA | Client-side AES-256-CTR (file contents) | 1 GB |
| [Koofr](/providers/koofr) | Email + app password | HTTPS + at-rest | 10 GB |
| [kDrive](/providers/kdrive) | API Token (Bearer) | HTTPS | 15 GB |
| [Jottacloud](/providers/jottacloud) | Personal Login Token (auto-refresh 60s pre-expiry) | HTTPS | 5 GB |
| [Drime Cloud](/providers/drime) | API Token (Bearer) | HTTPS | 20 GB |
| [FileLu](/providers/filelu) | API Key | HTTPS | 1 GB |
| [Dosya](/providers/dosya) | API Key | HTTPS | 5 GB |
| [OpenDrive](/providers/opendrive) | Session Auth (user/pass) | HTTPS | 5 GB |

### Native Provider Integrations (Developer Platforms)

| Provider | Auth Method | Encryption | Notes |
|----------|-------------|------------|-------|
| [GitHub](/providers/github) | OAuth2 / PAT / App `.pem` (vaulted, AES-256-GCM) | HTTPS | Repository as filesystem; every upload/delete is a real Git commit |
| [GitLab](/providers/gitlab) | PAT | HTTPS | Repository as filesystem |
| [Immich](/providers/immich) | API Key (`x-api-key`) | HTTPS | Self-hosted photo library; media-only writes |

The three native-provider comparison tables above are selected examples, not the complete provider catalog. They omit integrations such as Backblaze B2, Cloudinary and Uploadcare; the exact inventory at the top of this page and each provider guide define the full supported set.

## Protocol Categories

### Transport Protocols (Self-Hosted)

These connect to servers or buckets you control. You provide the hostname, port, and credentials.

- **FTP** - Traditional unencrypted file transfer. Suitable for legacy servers and shared hosting on trusted networks.
- **FTPS** - FTP secured with TLS/SSL. Supports both Explicit (STARTTLS on port 21) and Implicit (port 990) modes. If an explicit TLS upgrade fails, the connection stops. Plain FTP is the None mode.
- **SFTP** - Secure file transfer over SSH. The recommended choice for self-hosted servers. Supports password and SSH key authentication with TOFU host key verification. Eligible for **delta sync** via [AeroRsync](/features/aerorsync) when key authentication or a saved password, remote `rsync`, and a pinned SSH host-key fingerprint are available. See the [complete delta prerequisites](/features/aerorsync).
- **SCP** - The legacy SSH copy protocol, for a server that has no SFTP subsystem (a stock OpenWrt router is the usual case). Same login and host-key check as SFTP. An SFTP profile falls back to it by default. No delta sync. [AeroCloud setup](/features/aerocloud) does not offer it yet.
- **WebDAV** - HTTP-based file access over HTTPS. Used by Nextcloud, Seafile, and many NAS devices. Supports Basic and Digest authentication.
- **S3** - Object storage using the S3 API. Works with AWS, Wasabi, Backblaze B2, and any S3-compatible endpoint.
- **Azure Blob** - Enterprise object storage with HMAC signing or SAS tokens.
- **OpenStack Swift** - Object storage using the OpenStack Swift API. See the [Swift page](swift.md). Works with Blomp, OVH, Rackspace, and any Swift-compatible endpoint, with one condition since v4.1.8: if authentication used HTTPS, a catalog that points object storage at a plain-HTTP host is refused rather than followed silently, because the storage endpoint carries the account's bearer token. Blomp connects because its preset declares that exception. Authenticates via Keystone v2 or TempAuth v1 (Keystone v3 is not supported).

### Native Provider Integrations

Each native provider has a dedicated implementation. Consult its page and runtime capabilities for sharing, server-side copy, chunking, trash, versioning and labels. Delta via rsync is an SFTP capability, not a universal native-provider feature.

**OAuth2 PKCE flow:** Google Drive, Dropbox, OneDrive, Box, pCloud, Zoho WorkDrive, Yandex Disk, Twake Drive.
**Yandex Disk:** accepts an OAuth access token; the optional browser flow uses the shared PKCE implementation with your configured client ID and secret.
**OAuth 1.0 (HMAC-SHA1):** 4shared (RFC 5849).
**Direct auth (password / API key / token / session):** MEGA, Filen, Internxt, Koofr, kDrive, Jottacloud, Drime Cloud, FileLu, Dosya, OpenDrive.
**Developer platforms:** GitHub, GitLab, Immich.

**SourceForge** uses an existing FTP/SFTP transport preset rather than a native provider integration.

Highlights:

- **MEGA** - Zero-knowledge E2E encryption with client-side AES.
- **Filen** - E2E encrypted with PBKDF2 key derivation and AES-256-GCM. Optional 2FA.
- **Internxt** - E2E encrypted with PBKDF2 + BIP39 mnemonic and AES-256-CTR.
- **Drime Cloud** - 20 GB secure cloud storage with file versioning, server-side copy, and share links.
- **FileLu** - File/folder password protection, privacy controls, server-side clone, trash management, remote URL upload.
- **GitHub** - Repository as filesystem - every upload/delete is a real Git commit. PAT keys are encrypted (AES-256-GCM) in the vault on import. Token expiry badges and protected-branch PR creation.

## WebDAV Presets

AeroFTP includes WebDAV presets for hosted and self-hosted services (Nextcloud, Seafile, CloudMe, Jianguoyun, InfiniCLOUD, Murena Workspace, Dosya, GMX, mail.com and others). A preset fills in the endpoint path and port, so you provide the server name where needed and your credentials. The list with endpoints is on the [WebDAV page](/protocols/webdav#presets), and each service has its own guide under [Integrations](/providers/) (for example [Jianguoyun](/providers/jianguoyun) and [InfiniCLOUD](/providers/infinicloud)).

## S3-Compatible Presets

AeroFTP supports any S3-compatible service. Built-in presets fill in the endpoint, region and addressing style; see the [S3 provider presets](/protocols/s3#provider-presets) and the guide for each service under [Integrations](/providers/).

## Feature Matrix

### Trash Management

Not all providers expose a trash/recycle bin API. The following table shows which protocols support trash operations in AeroFTP:

| Protocol | List Trash | Restore | Permanent Delete | Empty Trash |
|----------|-----------|---------|-----------------|-------------|
| Google Drive | Yes | Yes | Yes | No |
| Dropbox | Yes | Yes | Business accounts only | Business accounts only |
| OneDrive | Yes | Yes | Yes | No |
| Box | Yes | Yes | Yes | No |
| Zoho WorkDrive | Yes | Yes | Yes | No |
| Koofr | Yes | Yes | No | Yes |
| MEGA | Yes | Yes | Yes | No |
| kDrive | Yes | Yes | Yes | Yes |
| Jottacloud | Yes | Yes | Yes | Yes |
| Internxt | Yes | No | No | No |
| FileLu | Yes | Yes | Yes | One by one, with [`trash empty`](/cli/commands#trash) in the CLI |
| Dosya (native API) | Yes | Yes | Yes | Yes |
| S3 (buckets with versioning) | Yes | Yes | With Empty Trash | Yes |
| Azure Blob (soft delete enabled) | Yes | Yes | No | No |
| Nextcloud (WebDAV) | Yes | Yes | Yes | Yes |
| Yandex Disk | Yes | Yes | Yes | Yes |
| OpenDrive | Yes | Yes | Yes | Yes |
| All others | No | No | No | No |

### File Versioning

| Protocol | List Versions | Download Version | Restore Version |
|----------|--------------|-----------------|-----------------|
| Google Drive | Yes | Yes | Yes |
| Dropbox | Yes | Yes | Yes |
| OneDrive | Yes | Yes | Yes |
| Box | Yes | Yes | Yes |
| Zoho WorkDrive | Yes | Yes | Yes |
| Koofr | Yes | Yes | Yes |
| Filen | Yes | Yes | Yes |
| Backblaze B2 (native API) | Yes | Yes | Yes |
| Nextcloud (WebDAV, with the Versions app) | Yes | Yes | Yes |
| MEGA through MEGAcmd | Yes | Yes | No |
| kDrive | Yes | Yes | Yes |
| Drime Cloud | Yes | Yes | Yes |
| S3-Compatible | Yes (if bucket versioning enabled; not on Fastly Object Storage, Filebase, MEGA S4 and Neon; Altare U3 has no versions either) | Yes | Yes |
| FileLu | Yes | Yes | Yes |
| Dosya (native API) | Yes | Yes | Yes |
| All others | No | No | No |

### Share Links

| Protocol | Create Share Link | Expiring Links | Password-Protected |
|----------|------------------|----------------|-------------------|
| Google Drive | Yes | No | No |
| Dropbox | Yes | Yes (Pro) | Yes (Pro) |
| OneDrive | Yes | Yes | Yes (personal accounts) |
| Box | Yes | Yes (paid) | Yes (paid) |
| pCloud | Yes | Yes (Premium) | Yes (Premium) |
| Zoho WorkDrive | Yes | Yes | Yes |
| Koofr | Yes | No | No |
| kDrive | Yes | Yes (paid) | Yes (paid) |
| Drime Cloud | Yes | Yes | Yes |
| FileLu | Yes | No | No (a file password is set separately) |
| Immich | Yes | Yes | Yes |
| Proton Drive (official CLI mode only) | Yes | Yes | Yes |
| Backblaze B2 (native API) | Yes | Yes (up to 7 days) | No |
| Dosya (native API) | Yes | Yes | Yes |
| Yandex Disk | Yes | No | No |
| OpenDrive | Yes | Yes (expiring) | No |
| S3-Compatible (not Telnyx) | Pre-signed URLs | Yes (up to 7 days) | No |
| Azure Blob | SAS tokens | Yes (time-limited) | No |
| MEGA | Yes | No | No |
| WebDAV (Nextcloud) | Yes | Yes | Yes |
| GitHub | Permalink URLs | No | No |
| All others | No | No | No |

### Tags and Labels

| Protocol | Add Tags | Remove Tags | List Tags |
|----------|---------|------------|-----------|
| Box | Yes | Yes | Yes |
| S3 object tags (not on MEGA S4, Filebase and Fastly) | Yes | Yes | Yes |
| All others | No | No | No |

## Integration Compatibility

### AeroSync

AeroSync reuses provider operations for synchronization; available modes and behavior depend on the provider and the selected GUI or CLI path. AeroCloud background sync classifies providers by reliability through maturity badges visible in the setup wizard.

The following features have provider and command-path limits:

- Bidirectional and unidirectional sync (Mirror, Two-Way, Backup, Pull, Remote Backup)
- Conflict resolution (keep local, keep remote, keep newer, skip, rename)
- Transfer journal with checkpoint/resume
- Post-transfer verification uses the metadata and comparable checksums the provider exposes; SHA-256 is not universally available. See [checksum capabilities](/protocols/checksums).
- Configurable retry with exponential backoff
- Bandwidth throttling
- Dry-run mode with JSON / CSV export
- **Delta sync via [AeroRsync](/features/aerorsync)** - eligible SFTP sessions only, with authentication, remote `rsync` and a pinned host key; other providers use their supported full-file paths.

### CLI support

Saved profiles let the CLI resolve supported server and provider credentials internally:

```bash
aeroftp-cli profiles --json
aeroftp-cli ls --profile "My SFTP" /path/ --json
aeroftp-cli get --profile "My S3" /file.txt ./file.txt
aeroftp-cli put --profile "My FTPS" ./local-file.txt /upload/local-file.txt
aeroftp-cli sync --profile "My FTPS" ./local-dir/ /remote-dir/ --direction upload --dry-run --json
aeroftp-cli tree --profile "My Nextcloud" / -d 3
```

The command catalog, batch `.aeroftp-script` format, JSON output and semantic exit statuses are documented in [CLI Commands](/cli/commands) and [Batch scripting](/cli/batch-scripting). Run `aeroftp-cli agent-info --json` for discovery from the installed version.

### AeroAgent saved-server operations

`server_exec` resolves saved profiles in Rust and exposes the read operations `ls`, `cat`, `stat`, `find` and `df`. Saved browser-authorized providers can work once their supported session exists in the vault; browser authorization is not a blanket ban on using them headlessly afterward. Reauthorization can still need the human.

Use dedicated remote upload, download, rename, mkdir and delete tools for their supported mutations, and inspect the approval policy for that entry point. See [AeroAgent](/features/aeroagent), [Agent orchestration](/features/agent-orchestration) and [MCP](/mcp/overview).

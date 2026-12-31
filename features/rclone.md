---
description: "Import and export server profiles with rclone through the shared rclone.conf format."
---

# rclone Bridge

> AeroFTP stands on the shoulders of a giant. [rclone](https://rclone.org) is the gold standard in file transfer and cloud synchronization - a project that has redefined what a command-line tool can do. With 70+ backends, a thriving community, and over a decade of relentless development, rclone has set the bar for every tool in this space, including ours.
>
> This integration is our way of building a bridge, not a wall. If you use rclone, AeroFTP welcomes you with open arms. Your configuration, your remotes, your workflow - bring it all.

## What this does

AeroFTP and rclone are fully interoperable. Import and export server profiles freely between the two tools through the shared `rclone.conf` format.

This bridge page covers profile interoperability through `rclone.conf`. If you need compatibility guidance for existing encrypted `rclone crypt` remotes, see [rclone crypt interoperability](/features/rclone-crypt).

### Import (rclone to AeroFTP)

- Reads your `rclone.conf` directly (auto-detected or manually selected)
- Maps rclone remote types to AeroFTP protocols
- **Upgrades credential security**: rclone stores passwords using reversible obfuscation (AES-256-CTR with a published key). AeroFTP de-obfuscates them and stores them in an AES-256-GCM encrypted vault with Argon2id key derivation - a significant security improvement with zero effort on your part
- Available in the GUI (Settings > Export / Import > Bridge > Import from another app) and CLI (`aeroftp-cli import rclone`)

### Export (AeroFTP to rclone)

- Exports your server profiles to a standard `rclone.conf` file
- Passwords are obfuscated using rclone's own scheme for full compatibility
- **OAuth profiles are exported too**, for every provider with a matching rclone backend: Google Drive, Dropbox, OneDrive, Box, pCloud, Yandex Disk, Zoho WorkDrive and Jottacloud. Each remote is written with its `client_id`, `client_secret` and `token`, so it is usable and refreshable without re-authorising
- Use it to share configurations, set up rclone on a server, or simply keep a portable backup
- Available in the GUI (Settings > Export / Import > Bridge > Export to another app) and CLI (`aeroftp-cli export rclone`)
- S3 remotes are written with `directory_markers = true`, so that rclone recognises the empty folders AeroFTP creates. rclone keeps this option off by default. With it on, rclone sends about one more request per uploaded file, which slows down many small files. Keep it on in the file: without it, `rclone purge` can fail on such a folder or report success and leave it behind. For a faster upload, add `--s3-directory-markers=false` to that command

Use **rclone 1.76.0 or newer** with exported configurations. Earlier releases can disclose OpenStack Swift credentials on redirects ([GHSA-m97j-7x65-wh93](https://github.com/rclone/rclone/security/advisories/GHSA-m97j-7x65-wh93)) and have authentication-proxy flaws when an exported remote is exposed through `rclone serve ... --auth-proxy` ([GHSA-66qv-66mg-9h74](https://github.com/rclone/rclone/security/advisories/GHSA-66qv-66mg-9h74), [GHSA-vmgx-g9c5-669p](https://github.com/rclone/rclone/security/advisories/GHSA-vmgx-g9c5-669p)). The recommendation does not block import or export, and older rclone versions still read the configuration.

The OAuth export needs all three credentials in the vault, which is the case for a profile you authorised in AeroFTP with your own OAuth app. When one of them is missing, the remote is still written and a comment tells you to run `rclone config reconnect <remote>:` before use, rather than emitting a silently broken half-remote. Jottacloud is the one exception in shape: it carries an OIDC refresh token that rclone exchanges on first use, so no interactive re-login is needed there either.

Keep in mind that AeroFTP and rclone use different redirect URIs. Register both under the same app in the provider's developer console so one `client_id` and `client_secret` pair works in both tools.

Since v4.2.1 the export also covers **Internxt** (email + obscured password; rclone derives the rest on `rclone config reconnect <remote>:` - note that some Internxt plans, the free one included, do not allow rclone access), and **Drime and Cloudinary** export to and import from `rclone.conf` in both directions. **ImageKit** imports from `rclone.conf` and exports to it only when the account public key is known: a profile created in AeroFTP does not hold it, so its export is skipped with an explanation (see the table below). Providers without rclone export include 4shared and FileLu; FileLu requires the separate FileLu Rclone key rather than the Developer API key AeroFTP holds. **Proton Drive native sessions can be imported and exported since v4.2.4**, as described below. **kDrive profiles are imported and exported since v4.2.9** through rclone's `kdrive` backend.

### Proton Drive Sessions

The `protondrive` backend maps to AeroFTP's [native Proton Drive client](/providers/proton-drive). A complete cached session imports its UID, access token, refresh token and key password into AeroFTP's encrypted vault. The Proton account password, mailbox password and 2FA seed are never imported. If the remote has no complete session, sign in through Proton's browser page after importing it.

Export carries the same cached session from an unlocked vault. Native profiles without a recoverable session and profiles using the official Proton CLI are skipped with an explanation. Builds without the native client import a CLI-mode profile instead and require `proton-drive auth login`.

The session is then shared between the tools. Proton rotates refresh tokens, so when one tool refreshes, the other may lose access. If AeroFTP needs a new session, sign in from its API tab or with `aeroftp-cli proton sign-in`. If rclone rejects a password-free cached session, export a fresh session from AeroFTP and replace the stale remote; that export has no account password for rclone to fall back to. Configure rclone with its own sign-in if you need independent sessions.

An exported config contains credentials for the account. Keep it private before and during encryption, and select that exported file explicitly:

```bash
rclone --config /path/to/exported.conf config encryption set
```

::: warning Re-import profiles imported before v4.2.1
Before v4.2.1, keys rclone writes in plain text (S3, Azure Blob, Swift and B2 keys, and the Drime, Cloudinary and ImageKit secrets) went through the reveal codec on import, and a small share was stored corrupted. Since v4.2.1 they are imported exactly as written. **A profile imported from rclone that fails to sign in should be imported again.**
:::

## Supported rclone backends

| rclone type | AeroFTP protocol | Credentials | Notes |
|---|---|---|---|
| `ftp` | FTP / FTPS | Password (revealed + vault stored) | `tls = true` mapped to FTPS |
| `sftp` | SFTP | Password (revealed + vault stored) | The `key_file` path and its passphrase are imported too |
| `s3` (AWS) | S3 | Access Key + Secret (vault stored) | Region, endpoint, bucket preserved |
| `s3` (Cloudflare R2) | S3 | Access Key + Secret (vault stored) | Mapped to Cloudflare R2 provider |
| `s3` (Backblaze B2) | S3 | Access Key + Secret (vault stored) | Mapped to Backblaze B2 provider |
| `s3` (DigitalOcean) | S3 | Access Key + Secret (vault stored) | Mapped to DigitalOcean Spaces |
| `s3` (Wasabi) | S3 | Access Key + Secret (vault stored) | Mapped to Wasabi provider |
| `s3` (MinIO) | S3 | Access Key + Secret (vault stored) | Path-style access enabled |
| `s3` (other) | S3 | Access Key + Secret (vault stored) | Generic S3-compatible |
| `webdav` | WebDAV | Password (revealed + vault stored) | Nextcloud/ownCloud vendor detected |
| `drive` | Google Drive | OAuth token (vault stored) | Sign in again if the remote has no usable token |
| `dropbox` | Dropbox | OAuth token (vault stored) | Sign in again if the remote has no usable token |
| `onedrive` | OneDrive | OAuth token (vault stored) | Sign in again if the remote has no usable token |
| `mega` | MEGA | Password (revealed + vault stored) | Native API mode |
| `protondrive` | Proton Drive | Cached native session (vault stored) | No account password; sign in if the session is incomplete |
| `box` | Box | OAuth token (vault stored) | Sign in again if the remote has no usable token |
| `pcloud` | pCloud | OAuth token (vault stored) | Sign in again if the remote has no usable token |
| `azureblob` | Azure Blob Storage | Account Key (vault stored) | Container name preserved |
| `swift` | OpenStack Swift | Password/Key (vault stored) | Auth URL, region, tenant preserved |
| `yandex` | Yandex Disk | OAuth token (vault stored) | Sign in again if the remote has no usable token |
| `koofr` | Koofr | Password (vault stored) | Endpoint preserved |
| `jottacloud` | Jottacloud | OAuth token (vault stored) | Sign in again if the remote has no usable token |
| `b2` | Backblaze B2 | Account Key (vault stored) | Mapped to the native B2 integration |
| `opendrive` | OpenDrive | Password (vault stored) | Username + password |
| `internxt` | Internxt | Password (revealed + vault stored) | Also exported by AeroFTP; needs one `rclone config reconnect` before use |
| `filen` | Filen | Password + CLI API key (vault stored) | Native API mode |
| `zoho` | Zoho WorkDrive | OAuth token (vault stored) | Sign in again if the remote has no usable token |
| `drime` | Drime Cloud | API token (as written) | Remotes pinned to a workspace or root folder id are skipped with the reason |
| `cloudinary` | Cloudinary | Cloud name + API key + secret (as written) | Remotes on a regional `upload_prefix` are skipped with the reason |
| `imagekit` | ImageKit | URL endpoint + public key + private key (as written) | Export needs the public key, which a profile created in AeroFTP does not hold |
| `kdrive` | kDrive | API token + Drive ID (vault stored) | Static Bearer token only; the remote must set `root_folder_id = 1`, because without it rclone opens the Private folder and the import refuses it; also exported by AeroFTP, with `root_folder_id = 1` |
| `dosya` | Dosya (native API) | API key (vault stored) | Workspace kept; also exported by AeroFTP since 4.3.0 |

The table covers server protocols and native cloud backends, including Proton Drive's session bridge. The CLI import (`aeroftp-cli import rclone`) reads the same list; `kdrive` there needs the drive's API token and `root_folder_id = 1` in the remote, because without it rclone opens the Private folder.

## What about unsupported backends?

Remotes with unsupported types (e.g., `fichier`, `compress`, `union`, `chunker`) are listed in the import dialog with their type name so you know exactly what was skipped and why.

The bridge works both ways, though. AeroFTP natively supports several providers that rclone does not integrate, including **GitHub** and **GitLab** (repository and release browsing) and **4shared**. We are also the first file manager to offer native integration with **[Immich](https://immich.app)**, the open-source, self-hosted photo and video management platform. As a fellow open-source project, supporting Immich felt like a natural fit. These providers are exclusive to AeroFTP and are not part of the rclone import/export mapping.

We are actively adding support for more backends. If your favorite rclone remote type is missing, [open an issue](https://github.com/axpdev-lab/aeroftp/issues) and we will prioritize it.

## GUI usage

1. Open **Settings > Export / Import**
2. In the **Bridge** section, click **Import from another app** and select **rclone**
3. AeroFTP looks for your `rclone.conf`. If it finds the file, click **Scan configuration**. Otherwise click **Choose file...**: the file you select is scanned at once
4. Review the list of detected remotes, deselect any you don't need
5. Click **Import** - credentials are stored in your encrypted vault

For export, click **Export to another app**, select **rclone**, choose which servers to include, and save the `.conf` file.

## CLI usage

```bash
# Auto-detect rclone.conf and scan
aeroftp-cli import rclone

# Write the profiles and their credentials to the vault (the default is a preview)
aeroftp-cli import rclone --apply

# Specify path explicitly
aeroftp-cli import rclone ~/.config/rclone/rclone.conf

# JSON output for scripting and automation
aeroftp-cli import rclone --json
```

## Filter file conversion

Beyond the server profiles in `rclone.conf`, rclone users often maintain `--filter-from` files with `+`/`-` rules that drive `rclone copy` / `rclone sync` operations. AeroFTP can convert those files into `.aeroignore` (gitignore syntax) so the same rules apply to `aeroftp-cli sync`, `copy`, and AeroCloud:

```bash
# Convert and inspect on stdout
aeroftp-cli import rclone-filter ~/.config/rclone/filter.txt

# Write to .aeroignore in your project root
aeroftp-cli import rclone-filter filter.txt -o /project/.aeroignore

# Pipe-friendly (read filter from stdin)
cat my-filter.txt | aeroftp-cli import rclone-filter -

# Machine-readable (status + warnings)
aeroftp-cli import rclone-filter filter.txt --json
```

The converter handles the **first-match-wins → last-match-wins** semantic gap automatically by reversing the rule order: a rule that appeared first in the rclone filter file ends up last in the generated `.aeroignore`, where it wins under gitignore's last-match-wins rule. `+ pattern` includes become `!pattern` re-includes.

Two non-fatal warnings may be reported:

- **`! ` reset directive**: rclone clears all rules above the reset at runtime; the converter keeps them and surfaces a warning so you can prune them manually if needed.
- **`{a,b}` brace alternation**: gitignore does not support brace expansion. The pattern is preserved as-is; expand manually if needed.

See the [import rclone-filter](/cli/commands.html#import-rclone-filter) reference for full options, JSON envelope, and exit codes.

## Security comparison

| Aspect | rclone | AeroFTP |
|---|---|---|
| Password storage | AES-256-CTR with published key (reversible) | AES-256-GCM + Argon2id vault (authenticated encryption) |
| Config file permissions | User responsibility | Automatic 0600 + encrypted at rest |
| OAuth tokens | Stored in rclone.conf (plaintext JSON) | Stored in encrypted vault |
| Master password | Not available | Optional Argon2id-protected vault lock |
| Memory zeroization | Not guaranteed | Passwords cleared from RAM after use |

When you import from rclone, your credentials are automatically upgraded to the stronger security model. No extra steps needed.

---

*rclone is a trademark of Nick Craig-Wood. AeroFTP is not affiliated with or endorsed by the rclone project. We are simply grateful users who built a bridge.*

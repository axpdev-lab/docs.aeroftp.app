# CLI Commands

Command reference for AeroFTP 4.3.1. The binary has 99 subcommands: this page covers the ones used most, and [`inventory`](#inventory-generated-command-catalog) prints the whole list of the version you run. The sections on transfers, trash, AeroCloud, checks and the agent were checked against the 4.3.0 source; the others stay as published for 4.2.9. The CLI shares the same Rust backend as the desktop app, with direct URL support for core protocols, saved-profile access for GUI-authorized providers, structured JSON output, and Unix pipeline compatibility.

> **Coverage**: 8 transport protocols (FTP, FTPS, SFTP, SCP, WebDAV, S3, Azure Blob, OpenStack Swift), 27 native provider integrations, and 65 presets. The total is 89 connection methods across 72 providers. See [Protocol Overview](/protocols/overview).

## Connection Methods

### URL Format

Prefer saved profiles or an interactive password prompt to inline passwords.

```
protocol://user@host:port/path
```

One table of URL schemes serves the CLI and the desktop app: `aeroftp-cli ls <url>` and `aeroftp <url>` (also a link handed to the running app) accept the same schemes and read them the same way, except that a link handed over by the operating system reads no secret (see the exceptions below). The desktop app opens a URL from its command line since AeroFTP 4.2.8; links handed over by the system and File > Connect to URL arrived in 4.2.9. A URL never has to carry a secret: each scheme reads it from its environment variable, then `AEROFTP_PASSWORD` (for `s3://` the order is the other way round: `AEROFTP_PASSWORD` comes before the AWS variables, see [the AWS chain](#s3-credentials-the-aws-chain)) (the CLI also takes `--password-stdin` and `--token`). A password written in a URL on the command line still works for tools that pass a single argument. AeroFTP masks it in its own logs, but the shell history, the process list and the logs of the program that started AeroFTP can still keep it, so prefer the environment. Two exceptions: a link opened from the system reads no secret at all, neither a password written in it nor an environment variable nor the AWS chain (see [Links from your system](#links-from-your-system)), and Yandex Disk takes `--token` in the CLI or a saved profile in the app.

| Protocol | URL form | Secret from the environment |
|----------|----------|-----------------------------|
| FTP | `ftp://user@host/path` | `FTP_PASSWORD` |
| FTP, explicit TLS | `ftpes://user@host/path` | `FTP_PASSWORD` |
| FTPS, implicit TLS | `ftps://user@host/path` | `FTP_PASSWORD` |
| SFTP | `sftp://user@host:22/path` (`ssh://` too) | `SFTP_PASSWORD`, or `--key` |
| SCP | `scp://user@host/path` | `SFTP_PASSWORD`, or `--key` |
| WebDAV | `webdav://user@host/path` (HTTP), `webdavs://user@host/path` (HTTPS); `dav://` (HTTP), `davs://` (HTTPS), `http://` and `https://` work too | `WEBDAV_PASSWORD` |
| S3 and S3-compatible | `s3://ACCESS_KEY@endpoint/path?bucket=name&region=eu-central-1` (also `endpoint=`, `path_style=true`) | The AWS chain below |
| Azure Blob | `azure://account@account.blob.core.windows.net/path?container=name` | `AZURE_STORAGE_KEY` |
| Backblaze B2 | `backblaze://KEY_ID@bucket/path` (`b2://` too) | `B2_APPLICATION_KEY`; key id also from `B2_APPLICATION_KEY_ID` |
| OpenStack Swift | `swift://user@auth-host/path` | `ST_KEY`, `OS_PASSWORD` |
| MEGA | `mega://you%40example.com@mega.nz/path` | `AEROFTP_PASSWORD` |
| Proton Drive | `proton://you%40proton.me@drive.proton.me/path` (also `protondrive://`) | `AEROFTP_PASSWORD` |
| Filen | `filen://you%40example.com@gateway.filen.io/path` | `AEROFTP_PASSWORD` |
| Internxt | `internxt://you%40example.com@drive.internxt.com/path` | `AEROFTP_PASSWORD` |
| Jottacloud | `jottacloud://user@jfs.jottacloud.com/path` | `AEROFTP_PASSWORD` |
| FileLu | `filelu://filelu.com/path` (the API key never goes in the URL) | `AEROFTP_PASSWORD` |
| Koofr | `koofr://you%40example.com@app.koofr.net/path` | `AEROFTP_PASSWORD` |
| OpenDrive | `opendrive://user@dev.opendrive.com/path` | `AEROFTP_PASSWORD` |
| kDrive | `kdrive://DRIVE_ID/path` | `KDRIVE_TOKEN` |
| Drime | `drime:///path` | `DRIME_TOKEN` |
| Dosya | `dosya:///path` (`?workspace=ws_...` when the key reaches more than one workspace) | `DOSYA_API_KEY` |
| Immich | `immich://host:2283/path` (`?scheme=http` for a plain-HTTP server) | `IMMICH_API_KEY` |
| ImageKit | `imagekit://IMAGEKIT_ID/path` | `IMAGEKIT_PRIVATE_KEY` |
| Uploadcare | `uploadcare://PUBLIC_KEY/path` | `UPLOADCARE_SECRET_KEY` |
| Cloudinary | `cloudinary://API_KEY@cloud_name/path` | `CLOUDINARY_API_SECRET` |
| GitHub | `github://owner/repo[@branch]`; `?branch=` names the branch too | `AEROFTP_PASSWORD`, or `--token` |
| GitLab | `gitlab://host/owner/repo[@branch]`; `?branch=` names the branch too | `GITLAB_TOKEN`, or `--token` |
| Yandex Disk | `yandexdisk:///path` | `--token` (CLI); the app opens a saved profile |
| Local folder | `/abs/path`, `./rel/path`, `file:///abs/path` | None (a folder of this machine) |

A query string only takes the options listed above for its scheme: any other name is refused before connecting, and so is any name that reads as a secret (password, token, key, secret and the like). The values are not inspected, so never put a secret in a query value. In a shell, quote a URL that carries more than one option, since `&` ends the command otherwise: `aeroftp-cli ls 's3://ACCESS_KEY@endpoint/path?bucket=name&region=eu-central-1'`.

#### Links from your system

AeroFTP can be the handler for `ftp`, `ftps`, `ftpes`, `sftp`, `scp`, `webdav`, `webdavs`, `dav`, `davs` and `s3` links on Linux, Windows and macOS: the Protocol links section of the File associations panel (Settings > File Handling) lists each scheme with its current handler, an Accept links switch and a Make default action. A link handed over by the operating system (clicked in a browser or another app) opens a confirmation that shows the destination, the matched saved profile, the start folder, the endpoint and the S3 region, and nothing connects until you confirm. The connect is cancelled if the matched profile changes after you confirm, if the app locks, or if a newer link takes its place. A link from the system reads no secret: a password written in it is ignored, and no environment variable or AWS chain is read, for `s3://` as for every other scheme. It connects with the credentials of the saved profile you confirm; with no matching profile the confirmation shows a masked password field you can fill (only what you type is used; the link, the environment and the AWS chain are not read) and the link then opens as an ad-hoc connection with no saved profile. Links you open from inside AeroFTP (File > Connect to URL) and `aeroftp-cli` commands skip the confirmation. These protections are in AeroFTP 4.2.9 and later, and the Accept links switch is AeroFTP's own gate, not a system setting. Before going back to an earlier version, make another app the handler for these schemes in the system settings: an earlier version that inherits the association opens a link the way it opens a URL from its command line, without the confirmation and reading the secrets a command line reads.

#### S3 credentials: the AWS chain

An `s3://` URL reads the credentials the AWS tools read, highest first:

| Source | Access key id | Secret key | Session token | Region |
|--------|---------------|------------|---------------|--------|
| The CLI flags | | `--token`, `--password-stdin` | | `--region` (a region spelled in the endpoint host still wins, see below) |
| The URL | user part | password part | (never in a URL) | `?region=` |
| AeroFTP environment | | `AEROFTP_PASSWORD` | | |
| AWS environment | `AWS_ACCESS_KEY_ID` | `AWS_SECRET_ACCESS_KEY` | `AWS_SESSION_TOKEN` | `AWS_REGION`, `AWS_DEFAULT_REGION` |
| AWS files | `aws_access_key_id` | `aws_secret_access_key` | `aws_session_token` | `region` |

The files are `~/.aws/credentials` and `~/.aws/config` (or the paths in `AWS_SHARED_CREDENTIALS_FILE` and `AWS_CONFIG_FILE`), section `AWS_PROFILE` or `default`. A secret you give for this connection (the CLI flags, the password part of the URL, `AEROFTP_PASSWORD`) is used with whatever access key id the chain settled on. A secret key from the AWS environment or files, and its session token, are taken only together with their own access key id, so a key pair of another identity is never mixed in. The one exception is a bare `AWS_SECRET_ACCESS_KEY` next to an access key id that came from the URL: it pairs with that key id, together with `AWS_SESSION_TOKEN` when that is set, so clear a stale token from the environment. A URL that names everything never reads `~/.aws`. Only static keys are read from the files, from the credentials file's section when it names an access key id and from the config file's otherwise. AeroFTP does not sign in through IAM Identity Center (SSO), run a `credential_process` or assume a `role_arn`: a profile that relies on one of them gives it no key, and a section that holds static keys beside a `role_arn` connects with those static keys, not with the role. To use the role or the sign-in, export the keys it produces first: in a POSIX shell `eval "$(aws configure export-credentials --profile NAME --format env)"`, in PowerShell `aws configure export-credentials --profile NAME --format powershell | Invoke-Expression`.

The endpoint host selects its provider preset (Wasabi, Cloudflare R2, IBM COS, Backblaze S3, MinIO and the other S3 presets), with the preset's path style unless the URL sets `path_style`, which wins. A host that spells its region (`s3.eu-central-2.wasabisys.com`) signs with that region over any other source, as a saved profile of the same endpoint does: SigV4 signs with the region the host serves.

#### An incomplete link in the app

When a link leaves out something the connection needs (an S3 bucket, a user name, a password that no environment variable or saved profile supplies), the app opens its connection form filled with what the link names, the cursor on the missing field. A sign-in provider with no saved account opens that provider's sign-in form, with the folder of the link in place. Pasting a connection URL into the server field of the connection form fills the form the same way, with only what the URL itself carries.

#### Sign-in providers

Google Drive (`googledrive://`), Dropbox (`dropbox://`), OneDrive (`onedrive://`), Box (`box://`), pCloud (`pcloud://`), Zoho WorkDrive (`zohoworkdrive://`), 4shared (`fourshared://`) and Twake (`twake://`) sign in through the provider's own browser authorization, which no URL can carry. Authorize the account once in My Servers; then `--profile <name>` opens it in the CLI, and a link such as `dropbox://<profile name>/Photos` opens it in the app (`dropbox:///Photos` when only one Dropbox account is saved). This is a limit of OAuth, not of AeroFTP: the token lives in the vault, never in a link.

### A Local Folder as the Remote

Every command that takes a URL also takes a folder of this machine: an absolute path, a path that starts at the current directory (`.`, `..`, `./x`, `../x`) or a `file:///abs/path` URL. A bare word such as `share` stays a URL error, because it is more often a profile name typed without `--profile`.

```bash
aeroftp-cli serve webdav /srv/share                 # share a folder over WebDAV
aeroftp-cli ls file:///srv/share /docs -l
aeroftp-cli put ./backup /home/me/report.pdf /reports/
aeroftp-cli sync /mnt/archive ./photos /2026 --direction upload
aeroftp-cli hashsum -a sha256 /srv/share /iso/image.iso   # computed in place, no download
```

- The folder is the root of a path jail: `..` stops at it and a symbolic link that resolves outside it is refused, for reads and for writes. A served client cannot reach a file outside the folder.
- Deleting or renaming a link acts on the link, never on the file it names. Names are taken as written: `report ` and `report` are two files.
- A listing shows a link only when it points to a file inside the folder; the others are left out and named in a warning.
- An upload keeps the modification time of its source, and an upload onto its own source is refused.
- `hashsum` supports md5, sha1, sha256, sha512 and blake3 by reading the file in place; sync checksum comparison uses the algorithms supported by its selected path. `df` reports the filesystem that holds the folder, `cp` copies inside it, and an interrupted transfer resumes from the bytes already held.
- `get`, `put` and `sync` move whole files, one at a time; `serve sftp` and a resumed `serve ftp` read a served file by range.
- `sync /a /b` with two local folders and no REMOTE keeps the local-to-local copier. Give a REMOTE other than `/` to sync against the first folder as a remote with the full sync engine.

Available from v4.2.3.

Saved profiles are the preferred path for browser-authorized and profile-backed API providers such as Google Drive, Dropbox, OneDrive, Box, pCloud, Zoho WorkDrive, Yandex Disk, 4shared, and Drime. 4shared (OAuth 1.0) tokens are automatically loaded from the vault after GUI authorization.

### Server Profiles (`--profile`)

Connect to any saved server from the encrypted vault with zero credentials exposed in shell history or process lists.

```bash
# List all saved profiles
aeroftp-cli profiles

# Connect by exact name (preferred for automation)
aeroftp-cli ls --profile "My Server" /path/

# Connect by index number
aeroftp-cli ls --profile 3 /
```

Profile matching order: exact name (case-insensitive), exact ID (UUID), substring match (auto-selects if unique, lists candidates if ambiguous).

### Password Handling

In order of preference:

1. **stdin** (most secure): `echo "$PASS" | aeroftp-cli --password-stdin connect sftp://user@host`
2. **Environment variable**: `AEROFTP_TOKEN=mytoken aeroftp-cli connect jottacloud://user@host`
3. **Interactive prompt**: Hidden TTY input when no password provided
4. **URL** (least secure): `sftp://user:password@host` - warning always displayed

Master password for vault: set `AEROFTP_MASTER_PASSWORD` env var or enter interactively.

## Commands

### connect

Test connectivity, display server info, and disconnect.

```bash
aeroftp-cli connect sftp://user@host
aeroftp-cli connect sftp://user@host --key ~/.ssh/id_ed25519
aeroftp-cli connect ftp://user@host --tls explicit --insecure
```

### ls

```bash
aeroftp-cli ls sftp://user@host /var/www/ -l          # Long format
aeroftp-cli ls sftp://user@host / --sort size --reverse
aeroftp-cli ls --profile "NAS" / --all --json

# v3.6.6: agent-friendly cap + filters
aeroftp-cli ls --profile "NAS" /huge-dir --limit 200 --json
aeroftp-cli ls --profile "NAS" /backups --files-only      # only regular files
aeroftp-cli ls --profile "NAS" /var/www --dirs-only       # only directories
```

The summary in `--json` carries `truncated: bool` and `total_before_limit: int` so agents can detect partial results unambiguously when `--limit` was used. The same trio (`--limit`, `--files-only`, `--dirs-only`) is available on `find`, plus a `--name <glob>` alias for the positional pattern (added v3.6.6).

### get / put

```bash
# Download with glob pattern
aeroftp-cli get sftp://user@host "/data/*.csv"

# Recursive download
aeroftp-cli get sftp://user@host /var/www/ ./backup/ -r

# Upload with glob
aeroftp-cli put sftp://user@host "./*.json" /data/

# Recursive upload
aeroftp-cli put sftp://user@host ./dist/ /var/www/dist/ -r

# Recursive upload that resumes the files an earlier run left incomplete
aeroftp-cli put sftp://user@host ./dist/ /var/www/dist/ -r --partial
```

Quote a remote pattern, so that your shell does not expand it. Only the last part of the path is a pattern: `/data/*.csv` works, `/*/report.csv` does not. Since AeroFTP 4.3.0 a file whose name is exactly what you typed comes first, so `get "/data/what?.txt"` downloads `what?.txt` when it exists, and a note says how many other files match. `put` reads its local path the same way.

Since AeroFTP 4.3.0 `put -r --partial` resumes each file on its own, and only from the same version of it. See [`--partial`](#global-flags) for what is checked before an upload continues.

### pget - Segmented Parallel Download (v3.6.5)

```bash
# Default: 4 parallel segments
aeroftp-cli pget --profile "AWS S3" /backup/big.tar.gz ./big.tar.gz

# Tune segment count (range 2-16)
aeroftp-cli pget --profile "AWS S3" /backup/big.tar.gz --segments 8

# JSON progress output
aeroftp-cli pget --profile "AWS S3" /backup/big.tar.gz --json
```

`pget` is now a real subcommand (alias of `get` with the `--segments 4` preset). Splits a single file into N byte ranges and downloads them concurrently, then stitches them back. Useful when latency or per-connection throughput is the bottleneck (large `.tar.gz` archives, S3 buckets in far regions). Falls back to a single sequential stream when the provider does not advertise range-request support.

**One download per destination file at a time.** A segmented download writes into `<name>.aerosegtmp` beside the destination and renames it into place once every segment is in. On Linux, on a local filesystem, that temporary is locked for the whole run, so a second segmented download of the same file into the same path is refused while the first one runs. Everywhere else the lock is not taken, because there it could block other programs or the download itself: on macOS, on Linux network and FUSE mounts (NFS, SMB, sshfs) and on other Unix systems, a second download discards the first one's temporary, and the first can then finish with an incomplete file. On Windows the second download fails instead, because the first still has the temporary open. Locks are per machine on every system: two machines writing the same path on a shared mount never see each other. The same holds for segmented downloads started from the app.

### mkdir / rm / mv

```bash
aeroftp-cli mkdir sftp://user@host /var/www/new-folder
aeroftp-cli mkdir --profile "S3" /bucket/new -p          # idempotent create-parents (v3.5.2)
aeroftp-cli mkdir --profile "S3" /bucket/new -p --json   # already_existed: bool reported (v3.6.6)

aeroftp-cli rm sftp://user@host /tmp/old-dir/ -rf
aeroftp-cli rm --profile "server" /missing-file --force  # idempotent delete (suppresses NotFound)

aeroftp-cli mv sftp://user@host /docs/draft.md /docs/final.md
```

Since v4.2.1, `rm` without `-r` never erases a folder that still holds files: on every backend a non-recursive delete lists first and refuses a non-empty folder (exit 9), and a listing that fails removes nothing. `rm --dry-run` on a non-empty directory exits 9 like the real run.

### cat / stat / find / df / tree

```bash
aeroftp-cli cat sftp://user@host /etc/config.ini | grep DB_HOST
aeroftp-cli stat sftp://user@host /var/www/index.html --json
aeroftp-cli find sftp://user@host /var/www/ "*.php"
aeroftp-cli df sftp://user@host
aeroftp-cli tree sftp://user@host /var/www/ -d 2
```

Since AeroFTP 4.3.0 the JSON of `df` carries `quota_known`: `true` when the total is known, from the server or from a total typed in the profile, `false` when it is not. The other fields keep their values, so read `quota_known` before you treat a total of 0 as a full or empty account. `about` has the field too, with two differences: it counts only the total of the server, and leaves out all the quota fields when the provider gives no storage figures.

### head / tail

```bash
# First 5 lines of a remote file
aeroftp-cli head --profile "server" /var/log/app.log -n 5

# Last 20 lines (default)
aeroftp-cli tail --profile "server" /var/log/app.log

# JSON output
aeroftp-cli head --profile "server" /file.txt -n 3 --json

# v3.6.6: byte-range preview (works on binary content too)
aeroftp-cli head --profile "S3" /backups/db.dump -c 4096 --json
aeroftp-cli head --profile "S3" /backups/db.dump --bytes 8192 --json
```

The `-c / --bytes <N>` flag (added v3.6.6) returns the first N bytes of any remote file without downloading the whole thing. JSON output reports `bytes_returned`, `total_size`, `truncated`, and `encoding` (`utf-8` for text, `base64` when bytes are not valid UTF-8). Closes the "no way to preview the first 4 KiB without a full download" gap surfaced by the AI-agent black-box audit.

### touch

```bash
# Create empty file
aeroftp-cli touch --profile "server" /remote/newfile.txt

# Verify existing file (no error)
aeroftp-cli touch --profile "server" /remote/existing.txt
```

### hashsum

Algorithms: `md5`, `sha1`, `sha256`, `sha512`, `blake3`, chosen with `-a` / `--algorithm` (default `sha256`). `quickxor` (OneDrive) and `dropbox` (Dropbox content hash) are accepted too, only when the server supplies them.

```bash
aeroftp-cli hashsum --profile "server" -a sha256 /data/file.bin
aeroftp-cli hashsum sftp://user@host -a blake3 /path/file.dat --json
```

Output matches standard `sha256sum` format: `<hash>  <path>`.

### check

Verify that a local directory matches a remote directory. The `rclone check`-equivalent for AeroFTP: scans both sides in parallel, classifies every file, and reports differences without modifying anything.

```bash
# Compare by size (default, fast)
aeroftp-cli check --profile "server" /local/dir /remote/dir

# Request content comparison where both sides provide SHA-256
aeroftp-cli check --profile "server" /local/ /remote/ --checksum

# One-way: only check files present locally, ignore extra files on the remote
aeroftp-cli check --profile "server" /local/ /remote/ --one-way

# Machine-readable output for CI / scripting
aeroftp-cli check --profile "server" /local/ /remote/ --json
```

The default comparison uses size. With `--checksum`, plain (non-crypt) paths request local SHA-256 and the provider's remote checksum. A pair is compared by content only when the remote checksum is also SHA-256; otherwise it falls back to size, including unsupported checksums and crypt overlays. The `check` JSON `details` array omits matching entries and has no per-entry `compare_method`. Use `reconcile --checksum --json` for `compare_method` (`checksum` or `size`) on matching and differing pairs. Since AeroFTP 4.3.0 a `--checksum` run says how many files of the same size have no checksum both sides can compute: a note on stderr, and in the JSON the object `checksum` with `compared` and `unverifiable`. Exit `0` alone does not establish content integrity for pairs compared by size. For an explicit content check on a provider without a comparable server digest, compare `hashsum` results with local hashes per file.

#### Output classes

Each entry is classified into exactly one of:

| Status | Meaning |
|---|---|
| `match` | File present on both sides with comparable matching SHA-256 digests when `--checksum` is enabled; otherwise matching size |
| `differ` | File present on both sides with a checksum or size mismatch |
| `missing_local` | File exists only on the remote (suppressed by `--one-way`) |
| `missing_remote` | File exists only locally |

#### JSON envelope

```json
{
  "status": "differences_found",
  "match_count": 1234,
  "differ_count": 1,
  "missing_local": 0,
  "missing_remote": 1,
  "elapsed_secs": 4.21,
  "details": [
    {"path": "docs/api.md", "status": "differ", "local_size": 4096, "remote_size": 4123},
    {"path": "build/output.bin", "status": "missing_remote", "local_size": 81920, "remote_size": null}
  ],
  "suggested_next_command": "aeroftp-cli sync --profile \"server\" \"/local/\" \"/remote/\" --dry-run --json"
}
```

The `suggested_next_command` field is the natural follow-up: a `sync --dry-run` you can review before applying changes.

The example above is `check` output. For comparison methods, `reconcile --checksum --json` instead returns categorized `groups`. For example, its `groups.differ` array can contain:

```json
[
  {"path": "docs/api.md", "local_size": 4096, "remote_size": 4123, "compare_method": "size"}
]
```


#### Exit codes

| Code | Meaning |
|---|---|
| `0` | OK: no differences |
| `4` | Differences found, or the result is `partial` (a scan could not read its whole tree or left out a path it can name, listed in `local_scan_boundaries` / `remote_scan_boundaries`), or the run was refused because a scan has a gap it cannot name |
| `5` | Local path is not a directory |
| `1` | Connection failed |
| `6` | Authentication failed |
| `2` | Remote path not found |

The `4` on diff makes `check` directly usable as a CI gate:

```bash
# Block deploy on a size difference or incomplete scan
aeroftp-cli check --profile "prod-cdn" ./public /assets && ./deploy.sh
```

### about

Detailed server info with storage quota - more comprehensive than `df`.

```bash
# Server info with storage quota
aeroftp-cli about --profile "server"

# JSON output
aeroftp-cli about --profile "server" --json
```

Shows provider name, type, server software, protocol version, connection parameters, and storage quota (used/free/total) when available. Some object-storage providers do not expose quota via the upstream API, so `about` may return provider info without quota fields, or with `quota_known` set to `false`.

### dedupe

Find and remove duplicate files by content hash (SHA-256).

```bash
# Scan for duplicates (report only)
aeroftp-cli dedupe --profile "server" /data --dry-run

# Report duplicates without modifying them
aeroftp-cli dedupe --profile "server" /data --mode skip

# JSON output with group details
aeroftp-cli dedupe --profile "server" /data --dry-run --json
```

Groups files by size first (fast pre-filter), then hashes to confirm. Modes: `skip` (report only, the default), `delete` (keep the first file of each group), `newest`, `oldest`, `largest`, `smallest`, `rename` (rename with numeric suffix), `interactive` (prompt per group, TTY-only), `list` (list without action). A mode that deletes or renames asks for confirmation, needs `--force` without a terminal, and stops with exit 4 before changing anything when it would act on more than 100 files, unless `--max-delete` sets another cap.

The JSON counts what could not be done in `scan_errors`, `hash_errors` and `action_errors`. When any of them is not zero, `status` is `partial` and the exit code is 4 or higher.

### cleanup

Scan for orphaned `.aerotmp` files from interrupted downloads.

```bash
# Dry-run: list orphaned temp files
aeroftp-cli cleanup --profile "server" /remote/path/ --json

# Delete orphaned temp files
aeroftp-cli cleanup --profile "server" /remote/path/ --force
```

Dry-run by default. JSON output includes `orphans`, `bytes`, and `bytes_freed`. Only `.aerotmp` files older than `--min-age` (default `1h`) are deleted; files without a known modification time are kept.

On Backblaze B2, `cleanup` also lists unfinished large-file uploads under the path, which keep billing their parts until they are cancelled. Since AeroFTP 4.2.9, `--force` cancels the ones at least `--unfinished-min-age` old (default `24h`). An upload with no known start time is reported but never cancelled. An upload still running from another tool or machine for longer than the threshold looks the same and would be cancelled too: raise the threshold for such buckets.

```bash
# Cancel B2 unfinished uploads older than 3 days, and stale temp files
aeroftp-cli cleanup --profile "b2" /backups/ --force --unfinished-min-age 3d
```

JSON output adds `abandoned_uploads`, `abandoned_stale`, `abandoned_min_age_secs` and `abandoned_files`, plus `abandoned_cancelled` and `abandoned_cancel_errors` with `--force`. When B2 refuses to list unfinished uploads, the run reports a partial result (`"status": "partial"` in JSON) and exits with code 4, or the higher code of the error.

### trash

List, restore or permanently delete what is in the server-side trash, on Nextcloud over WebDAV, FileLu and Dosya through its native API. Every other backend exits with code 4: use the trash window of the app where the provider has one.

```bash
aeroftp-cli trash list --profile "My Dosya"

# Restore or delete one item, by the id shown by `trash list`
aeroftp-cli trash restore --profile "My Dosya" <id>
aeroftp-cli trash delete --profile "My Dosya" <id>

# Permanently delete every item: --force is required
aeroftp-cli trash empty --profile "My Nextcloud" --force
```

FileLu and Dosya have no call that empties the trash at once, so `trash empty` deletes the items one by one. If one fails it stops and exits with code 5: run `trash list` to see what is left. Purging a trashed Dosya folder also purges what was trashed from inside it earlier. A Dosya restore whose answer is lost exits with code 5 too: look both in the original folder and in the trash.

### checkpoints

```bash
# Interrupted uploads this computer can still resume
aeroftp-cli checkpoints list --json

# Drop every record of one endpoint, with the four values as `list` prints them
aeroftp-cli checkpoints forget --provider <provider> --protocol <protocol> --host <host> --account <account>
```

Since AeroFTP 4.3.0 the rows of S3 destinations, which are stored as hashes, name the saved profiles that use them, in the `PROFILE` column and in `profileNames` in the JSON. For the other rows the column is empty and `profileNames` is empty or `null`.

### alias-toggle

Enable or disable the optional `aero` short alias. The same command toggles it on and off, and exits 0 after either successful transition. Repeating it reverses the state.

```bash
# Toggle the 'aero' alias on/off
aeroftp-cli alias-toggle aero

# Override the target directory (default: ~/.local/bin)
aeroftp-cli alias-toggle aero --bin-dir ~/bin

# JSON output for scripting
aeroftp-cli --json alias-toggle aero
```

Linux `.deb` and `.rpm` installations include the `aftp` short name. Snap requires a configured alias, and other installation formats may need an explicit symlink or alias. See [Shorter Command Names](/cli/installation#shorter-command-names-aftp-and-the-aero-alias) for the full explanation. Added at the community's request ([discussion #273](https://github.com/axpdev-lab/aeroftp/discussions/273)).

### sync

```bash
# Preview changes
aeroftp-cli sync --profile "server" ./local/ /remote/ --dry-run

# Upload only
aeroftp-cli sync --profile "server" ./local/ /remote/ --direction upload

# Mirror mode (delete orphans)
aeroftp-cli sync sftp://user@host ./local/ /remote/ --direction upload --delete --max-delete 50

# Exclude patterns
aeroftp-cli sync --profile "server" ./local/ /remote/ --exclude "*.tmp" --exclude ".git"

# Safety: abort if too many deletes
aeroftp-cli sync --profile "server" ./local/ /remote/ --direction upload --delete --max-delete 50
aeroftp-cli sync --profile "server" ./local/ /remote/ --direction upload --delete --max-delete 25%

# Detect renamed files to avoid re-upload
aeroftp-cli sync --profile "server" ./local/ /remote/ --direction upload --delete --track-renames --dry-run
# Without --track-renames: 1 upload + 1 delete
# With --track-renames: 1 server-side rename (no data transfer)

# Time-based bandwidth schedule
aeroftp-cli sync --profile "server" ./local/ /remote/ --bwlimit "08:00,512k 12:00,10M 18:00,512k 23:00,off"

# Simple bandwidth limit
aeroftp-cli sync --profile "server" ./local/ /remote/ --bwlimit "1M"

# Bisync with conflict resolution
aeroftp-cli sync --profile "server" ./local/ /remote/ --conflict-mode newer
aeroftp-cli sync --profile "server" ./local/ /remote/ --conflict-mode skip --dry-run

# Rename mode: keep both versions (local uploaded as .conflict-{timestamp})
aeroftp-cli sync --profile "server" ./local/ /remote/ --conflict-mode rename

# Immutable mode: never overwrite existing files
aeroftp-cli sync --profile "server" ./local/ /remote/ --immutable

# Transfer only listed files
aeroftp-cli sync --profile "server" ./local/ /remote/ --files-from list.txt

# Skip remote listing (assume empty destination)
aeroftp-cli sync --profile "server" ./local/ /remote/ --direction upload --no-check-dest

# S3 optimization: recursive listing in a single API call
aeroftp-cli sync --profile "S3" ./local/ /remote/ --fast-list

# Force full resync (discard snapshot)
aeroftp-cli sync --profile "server" ./local/ /remote/ --resync

# Keep copies of local files removed by a download mirror
aeroftp-cli sync --profile "server" ./local/ /remote/ --direction download --delete --max-delete 50 --backup-dir /tmp/bak

# One-way update (v4.2.1): leave a destination copy that is newer than the source
aeroftp-cli sync --profile "server" ./local/ /remote/ --direction upload --update

# One-way conflict handling (v4.2.1): skip a changed pair the dates cannot order
aeroftp-cli sync --profile "server" ./local/ /remote/ --direction upload --conflict-mode skip

# Compare same-size files by server-side checksum instead of time (v4.2.1)
aeroftp-cli sync --profile "server" ./local/ /remote/ --checksum --dry-run

# Modification window (v4.2.1): seconds within which two times are the same instant
aeroftp-cli sync --profile "server" ./local/ /remote/ --direction download --modify-window 60
```

For an applying top-level `sync --delete` in a non-interactive run, provide an explicit `--max-delete N` or `N%`; otherwise the CLI refuses the run. Choose a cap appropriate to your reviewed plan. Dry-run previews do not apply deletions.

`--backup-dir` copies local files before sync deletes them. It does not back up overwritten files or remote deletions. Before an upload mirror with `--delete`, make a separate remote backup; this option does not protect the remote destination.

Bisync (`--direction both`, the default) saves a `.aeroftp-bisync.json` snapshot after each successful sync, enabling delta detection and bidirectional delete propagation. Conflict modes: `newer` (default), `older`, `larger`, `smaller`, `skip`, `rename`.

Since AeroFTP 4.2.9, the snapshot records the destination it was made for (account, endpoint, bucket or collection, encrypted-folder binding and remote folder, as one digest with no secret). A snapshot recorded for another destination, or written by an older AeroFTP without one, is not used: the run warns and starts a fresh baseline that copies files present on one side only, leaves pairs present on both sides unchanged and deletes nothing, and the next run propagates deletions again. `sync` and `bisync` also stay on the destination they scanned: a transfer connection that opens another destination is closed and refused, with nothing transferred on it.

One-way sync (`--direction upload` or `download`, v4.2.1) has its own rules:

- Two times within 2 s - or `--modify-window SECS` - are the same instant; the window is raised to the precision the backend keeps, and a backend with no comparable time is compared by size only, which the run says on stderr and in the JSON result.
- `--update` applies to a changed pair only: it leaves one alone when the destination copy is newer than the source, as rsync's `--update` does. It is refused with `--direction both`.
- A changed pair the dates cannot order is a conflict: `--conflict-mode source` (the one-way default) transfers it, `--conflict-mode skip` leaves it. Every pair left open is named on stderr and listed in the JSON result under `conflicts_open`.
- `--checksum` compares same-size files by content (the backend's server-side checksum against a local digest, strongest algorithm first); it cannot be combined with `--size-only` / `--skip-matching`.

Other v4.2.1 corrections:

- A percentage `--max-delete N%` caps each side on its own at N percent of the files the scan found there, **rounded down**: `--max-delete 50%` allows 1 delete of 3 files and none of 1, so a cap under 100% never empties a side.
- Under `--immutable`, a planned transfer whose destination exists with a **different size** is refused as an error (exit 4, named in the JSON `errors`) - it is most often the partial an interrupted upload left - and one of the same size is counted in `skipped`.
- With `--delete`, a one-way sync also removes the destination directories its deletes left empty, deepest first, on every backend. The dry run lists them as `RMDIR (..., if empty after the deletes)`; the JSON result counts the removed ones in `dirs_deleted` and lists every folder kept after a refused removal, with the reason, under `dirs_kept`.
- `--exclude` (repeatable, joined by the global `--exclude-global` and `--exclude-from`) is read by `sync`, `sync --watch`, `sync-doctor` and `reconcile` with the matcher the desktop app uses, **case-insensitively**. A bare name such as `node_modules` or `.git` matches any folder or file of that name, and an excluded folder takes everything under it with it; a pattern with `/` matches that run of folders anywhere in the tree, and a leading `/` anchors it at the sync root. An invalid pattern, or an `--exclude-from` file that cannot be read, is a usage error (exit 5): before v4.2.1 an invalid pattern was dropped silently. Patterns may now match *more* than before, so review exclude lists written under the old, narrower reading.
- Ctrl+C stops a `sync` in any phase and ends it with exit 130 and `"status": "interrupted"`; `get -r`, `put -r` and `get` / `put` with a glob do the same. A second Ctrl+C force-exits.

When a two-way sync finds on the server only the beginning of a local file, which is what an upload that broke off leaves, it does not download it over the whole file. Since AeroFTP 4.3.0 the local file is kept and named, also after you edit it, and a `--retries` attempt of the same run uploads it again. In a later run, upload the file again or settle the conflict for the local copy. Downloads with `--inplace` are not covered, because they write on the file itself.

### aerocloud

Read and change the [AeroCloud](/features/aerocloud) setup, and run its cycles, from the command line.

```bash
aeroftp-cli aerocloud show
aeroftp-cli aerocloud set --local ~/Cloud --remote /cloud --profile "My NAS" --direction bidirectional --interval 300
aeroftp-cli aerocloud enable
aeroftp-cli aerocloud status --json
aeroftp-cli aerocloud sync --dry-run

# Folder pairs, each with its own profile and direction
aeroftp-cli aerocloud pair add --name photos --local ~/Photos --remote /photos --profile "My S3" --direction send-only
aeroftp-cli aerocloud pair list
aeroftp-cli aerocloud pair sync                 # every pair that is on
aeroftp-cli aerocloud pair sync --id <pair-id>  # this one, also when it is off
```

`--direction` takes `bidirectional`, `send-only` or `receive-only`. `--profile` takes the name of a saved profile or its id: use the id when two profiles share a name. `pair sync` exits with code 4 when a pair ended with an error, or was left out because it was paused or moved meanwhile, and names it. A pair turned off or removed while it waited its turn is named too, but does not change the exit code. A pair added here while the app is open waits for its next interval; one added in the app is synced at once.

### reconcile

Categorized local-vs-remote diff. Returns 4 buckets (matches / differs / missing-remote / missing-local) for AI agents and CI pipelines that need to *plan* a sync before executing it.

Exit codes: `0` for an `ok` result, `4` for differences, a partial scan or a refused comparison, and `5` for invalid local input or exclusions. Connection, profile and authentication failures propagate their reported error code before comparison. Inspect the JSON `status` and scan-boundary information before feeding a result to sync; a nonzero result is not an empty tree.

```bash
# Detailed diff with all 4 categories
aeroftp-cli reconcile --profile "server" ./local /remote --json > diff.json

# Summary mode (counts only)
aeroftp-cli reconcile --profile "server" ./local /remote --reconcile-format summary

# Feed the diff into a sync without rescanning
aeroftp-cli sync --profile "server" ./local /remote --from-reconcile diff.json --direction upload
```

### sync-doctor

Pre-sync preflight checks. Emits a JSON report with planned upload/download/delete counts, bandwidth estimate, top-level diff buckets, and a `suggested_next_command` field containing an `aeroftp-cli sync ... --dry-run --json` follow-up. It omits `--ec-max-overhead`; append the same value used in preflight when that estimate limit matters.

```bash
aeroftp-cli sync-doctor --profile "server" ./local /remote --json
```

**Recommended discovery surface for AI coding agents** before they execute any mutating sync.

### speed

Bandwidth benchmark - uploads a synthetic file, downloads it back, reports upload/download MB/s, latency, and round-trip time. v3.6.6 hardened the path: random non-compressible payload (was zeros), SHA-256 integrity check, TTFB measurement, optional `--no-integrity` flag, automatic password redaction in every output stream.

```bash
# Default (10 MB synthetic file)
aeroftp-cli speed --profile "server"

# Custom size (alias --size / -s)
aeroftp-cli speed --profile "server" --size 100M

# Skip integrity SHA-256 (faster on slow CPUs)
aeroftp-cli speed --profile "server" --size 100M --no-integrity

# JSON output (schema: aeroftp.speedtest.v1)
aeroftp-cli speed --profile "server" --size 50M --json
```

### speed-compare (v3.6.6)

Multi-server benchmark in parallel. Emits a ranked comparison table with download/upload throughput, TTFB, and SHA-256 integrity status.

```bash
# Rank two or more servers side-by-side
aeroftp-cli speed-compare sftp://user@host1 sftp://user@host2 sftp://user@host3

# Custom test size and parallelism (up to 4 parallel runs, default 2)
aeroftp-cli speed-compare --size 100M --parallel 4 sftp://user@host1 sftp://user@host2

# Persist reports to disk (JSON v1 + CSV + Markdown)
aeroftp-cli speed-compare sftp://user@host1 sftp://user@host2 \
    --json-out report.json --csv-out report.csv --md-out report.md
```

Schema `aeroftp.speedtest.v1` is stable across single-server (`speed`) and multi-server (`speed-compare`) reports. The CLI matches the GUI's **Server SpeedTest** dialog (Single / Compare tabs, multi-select up to 8 servers, regression warning when last run is < median &times; 0.7).

**Output safety**: `redact_url_for_display()` strips passwords from every output path (stdout / JSON / CSV / MD); `csv_cell_safe()` neutralizes spreadsheet formula triggers (`=`, `+`, `-`, `@`); `md_cell_safe()` escapes pipes, newlines and backslashes. SQLite history (WAL mode, 0600/0700 perms, 1000-row cap) keeps a local benchmark log.

### transfer

Cross-profile copy between two saved servers.

```bash
# Preview plan and risk summary
aeroftp-cli transfer-doctor "FTP Aruba" "AWS S3" /www.site.it /backup/site --json

# Execute recursive copy
aeroftp-cli transfer "FTP Aruba" "AWS S3" /www.site.it /backup/site --recursive

# Skip existing files on destination
aeroftp-cli transfer "Cloudflare R2" "Wasabi" /logs /archive/logs --recursive --skip-existing
```

Use this when both endpoints are already stored as AeroFTP profiles. `transfer-doctor` is the recommended first step for automation because it returns the plan, risks, and suggested next command.

### mount

Mount any remote as a local FUSE filesystem. Any application can access remote files with standard tools.

> The GUI [AeroMount](/features/mount-manager) (v3.7.1) wraps this command with a persistent registry: save mount configs (profile, remote path, mountpoint, read-only, cache TTL, allow-other, autostart) once and mount them with a single click. Autostart installs systemd-user units on Linux and Task Scheduler ONLOGON entries on Windows. The registry can live in a daemon-friendly sidecar JSON or in the encrypted vault.

```bash
# Mount S3 as local directory
mkdir /mnt/cloud
aeroftp-cli --profile "S3 Storj" mount /mnt/cloud

# Read-only mode
aeroftp-cli --profile "server" mount /mnt/remote --read-only

# Custom cache TTL
aeroftp-cli --profile "NAS" mount /mnt/nas --cache-ttl 60

# Windows: mount as drive letter
aeroftp-cli --profile "server" mount Z:
```

On Linux and macOS the mount is full read-write: ls, cat, cp, vim, grep, mkdir, rm, touch, mv, df. On Windows reading, renaming, creating a folder and deleting work, but copying a new file to the drive fails: see [Mount manager](/features/mount-manager#what-a-mounted-drive-can-do-on-windows). File managers (Nautilus, Dolphin, Explorer) browse the mount natively. Linux/macOS use FUSE, Windows uses a WebDAV bridge mapped as network drive. Unmount: `fusermount -u /mnt/cloud` or Ctrl+C.

### ncdu

Interactive TUI disk usage explorer for remote storage.

```bash
aeroftp-cli --profile "server" ncdu /          # Interactive TUI
aeroftp-cli --profile "server" ncdu / -d 5     # Depth limit
aeroftp-cli --profile "server" ncdu / --export /tmp/usage.json   # Export JSON
aeroftp-cli --profile "server" ncdu / --json   # JSON to stdout
```

TUI controls: Up/Down navigate, Enter opens directory, Backspace goes back, q quits. Directories sorted by size descending with visual percentage bars.

### serve

Expose any remote, or a folder of this machine, as a local server of the chosen protocol. Ctrl+C to stop.

```bash
# HTTP (read-only, range requests, directory listing)
aeroftp-cli --profile "server" serve http _ / --addr 127.0.0.1:8080

# WebDAV (read-write, 9 methods)
aeroftp-cli --profile "server" serve webdav _ / --addr 127.0.0.1:8080

# FTP (read-write, passive mode)
aeroftp-cli --profile "server" serve ftp _ / --addr 0.0.0.0:2121 --allow-remote-bind --passive-ports 49152-49200

# SFTP (read-write, ED25519 host key)
aeroftp-cli --profile "server" serve sftp _ / --addr 0.0.0.0:2222 --allow-remote-bind

# A folder of this machine instead of a remote
aeroftp-cli serve webdav /srv/share
```

Every mode listens on loopback by default; a non-loopback `--addr` is refused unless `--allow-remote-bind` is given. On a loopback address no login is asked unless you set one. On any other address a login is always required: HTTP and WebDAV take `--auth-token`, generated and printed at start when it is not given; FTP and SFTP take `--auth-user` and `--auth-password`, where a missing user is `aeroftp` and a missing password is generated and printed at start. With a local folder, the folder is the jail root and nothing outside it can be reached.

`serve ftp` refuses a `PORT` command that names another host than the client or a port below 1024 (the FTP bounce attack), and `SIZE` on a folder answers `550`, since AeroFTP 4.2.9.

Any FTP/SFTP/WebDAV/HTTP client can then reach a saved AeroFTP profile, including SCP and the native provider integrations, as if it were a local server. GitHub remains a repository backend with its own write rules.

### daemon

Background service for persistent mounts, scheduled transfers, and job management.

```bash
aeroftp-cli daemon start                  # Start (HTTP API on port 14320)
aeroftp-cli daemon status                 # Check status + job counts
aeroftp-cli daemon stop                   # Stop
# Health check: every call needs the token the daemon saved at start
curl -H "Authorization: Bearer $(cat ~/.config/aeroftp/daemon.token)" http://localhost:14320/health
```

### jobs

Manage background transfer jobs (requires daemon running).

```bash
aeroftp-cli jobs add get --profile "S3" /backups/db.sql ./   # Queue a job
aeroftp-cli jobs list                                        # List all jobs
aeroftp-cli jobs status <id>                                 # Check one job
aeroftp-cli jobs cancel <id>                                 # Cancel
```

Jobs are persisted in SQLite (`~/.config/aeroftp/jobs.db`) and survive daemon restarts.

### crypt

Zero-knowledge encrypted storage on any provider: the CLI surface of the [AeroCrypt overlay](/features/aerocrypt). Content encrypted with AES-256-GCM-SIV (64 KB blocks) under a per-file random key wrapped with AES-256-KW, filenames encrypted with AES-256-SIV, key derivation via Argon2id (128 MiB). New objects are written as the hardened v3 (`AECR`) format; legacy v1/v2 overlays stay readable.

```bash
# Initialize encrypted overlay
AEROFTP_CRYPT_PASSWORD=MySecret aeroftp-cli --profile "S3" crypt init _ /encrypted

# Upload (content + filename encrypted)
AEROFTP_CRYPT_PASSWORD=MySecret aeroftp-cli --profile "S3" crypt put ./secret.pdf _ /encrypted

# List (decrypted names visible)
AEROFTP_CRYPT_PASSWORD=MySecret aeroftp-cli --profile "S3" crypt ls _ /encrypted

# Download + decrypt
AEROFTP_CRYPT_PASSWORD=MySecret aeroftp-cli --profile "S3" crypt get secret.pdf _ /encrypted ./decrypted.pdf
```

The cloud provider never sees file names or content. Password via env: `AEROFTP_CRYPT_PASSWORD`.

### batch

Execute `.aeroftp-script` files with 20 commands, checked variable substitution, and error policies. The complete script is validated before it starts; `.aeroftp` is reserved for encrypted profile backups and is refused here.

```bash
aeroftp-cli batch deploy.aeroftp-script
```

```bash
# deploy.aeroftp-script
SET SERVER=Deploy
ON_ERROR FAIL

CONNECT --profile "${SERVER}"
PUT ./dist/app.js /var/www/app.js
PUT ./dist/index.html /var/www/index.html
STAT /var/www/index.html
ECHO Deployment complete
DISCONNECT
```

Batch commands: SET, ECHO, ON_ERROR, CONNECT, DISCONNECT, LS, GET, PUT, MKDIR, RM, MV, CAT, STAT, FIND, DF, TREE, SYNC, CONNECT_SOURCE_PROFILE, CONNECT_DEST_PROFILE, TRANSFER. Variables use `$VAR` or `${VAR}` and expand once; undefined variables are errors. `SYNC` requires `LOCAL REMOTE --direction upload|download|both`. Error policies: `ON_ERROR FAIL` (default), `ON_ERROR CONTINUE`. See [Batch Scripting](/cli/batch-scripting) for the exact per-command grammar.

### agent

Run AeroAgent from the CLI for natural-language workflows, vault-backed server access, or MCP integration.

```bash
# One-shot instruction
aeroftp-cli agent -m "List files on the Production server" --json

# Explicit provider/model
aeroftp-cli agent --provider xai --model "<model-id>" \
  -m "Check disk usage on all saved servers" -y --json

# Native MCP server over stdio
aeroftp-cli agent --mcp
```

Current agent integrations:

- `aeroftp-cli agent -m ...`: one-shot orchestration through AeroAgent with approval controls
- `aeroftp-cli agent --mcp` / `aeroftp-cli mcp`: native Model Context Protocol server for Claude Desktop, Cursor, VS Code, and other MCP clients

The MCP server exposes 78 wire tool names, including compatibility aliases (see [MCP Overview](/mcp/overview)), resource discovery for saved profiles/capabilities/connections, reusable prompts, connection pooling with auto-reset, per-profile request serialization, request cancellation, rate limiting, schema validation, and audit logging.

The model comes from `--model`, otherwise from the default saved for that provider in the app (**AI Settings**, the gear icon in AeroAgent). With neither, the agent asks the provider for its list: it runs the only model there is, or prints the available ids and exits with code 5. Kilo Gateway alone falls back to its own free router, `kilo-auto/free`. For `custom`, `ollama` and `neon` only a model saved for the same server counts.

`neon` reads `NEON_AI_GATEWAY_TOKEN` and `NEON_AI_GATEWAY_BASE_URL`. A key from the environment never goes to an address saved in the app, so the token alone stops with exit code 5 and asks for the address. The same holds for `custom` with `CUSTOM_API_KEY`: save the key with its Base URL in the app instead.

When the model does not support tools, the agent warns on stderr and `--json` reports `"tools_refused": true`. That answer is text only and did nothing on your files or servers. The exit code stays 0, so a script has to read the field.

### mcp (top-level shortcut)

```bash
# Start the MCP server on stdin/stdout
aeroftp-cli mcp
```

`aeroftp-cli mcp` is a top-level alias for `aeroftp-cli agent --mcp` (added in v3.5.4). The official VS Code extension `axpdev-lab.aeroftp-mcp` registers exactly this argv, so the shortcut keeps the extension self-contained without nested subcommands. The server initializes the Universal Vault automatically (or falls back to `AEROFTP_MASTER_PASSWORD` when set), serializes per-profile tool calls, and validates `inputSchema.required` before dispatch.

Example Claude Desktop / Claude Code / Cursor configuration:

```json
{
  "mcpServers": {
    "aeroftp": {
      "command": "aeroftp-cli",
      "args": ["mcp"]
    }
  }
}
```

## Agent Discovery & Inventory (v3.6.6)

Discovery commands such as `agent-info`, `agent-bootstrap`, `profiles` and `pwd` describe capabilities and saved profiles without attempting a live connection. `agent-connect` explicitly probes supported targets. Profile creation and authorization commands below write to the vault or contact the provider as described.

### inventory - Generated Command Catalog

`inventory` reads the binary's command and tool registries locally, without connecting to a server or opening the credential vault. JSON is the default; `--json` is also accepted as a global output option.

```bash
aeroftp-cli inventory --json
aeroftp-cli inventory --markdown
aeroftp-cli inventory --check docs/COMMAND-INVENTORY.json
```

The JSON object contains `schema_version`, `app_version`, aggregate `counts`, `cli.subcommands` (name and description), `mcp.tools`, `agent.tools`, `tauri.commands` and `parity`. Counts describe that binary's registries; the parity section is a structural name comparison, not a semantic guarantee of GUI/CLI equivalence. `--markdown` prints a human-readable table. `--check FILE` validates the snapshot's internal consistency and compares its counts with the live registries, returning nonzero on drift or invalid input. It is not a full semantic diff of tool behavior.

### profile-add and Headless Authorization

Create a profile without opening the desktop app. Connection options and credentials are separate: use `--options-json` or `--options-json-file` for nonsecret provider settings and `--password-stdin` for a password. A profile can also be created without credentials and authorized later.

```bash
aeroftp-cli profile-add --name "Build SFTP" --protocol sftp \
  --host sftp.example.com --username deploy --initial-path /var/www

# Bash: read without terminal echo, then pass the password through stdin.
read -r -s -p "Password: " profile_password
printf '\n'
printf '%s\n' "$profile_password" | aeroftp-cli --password-stdin profile-add \
  --name "Backup SFTP" --protocol sftp --host backup.example.com --username backup
unset profile_password

aeroftp-cli profile-add --name "Archive S3" --protocol s3 \
  --options-json '{"bucket":"archive","region":"eu-west-1"}'
```

`--password-stdin` reads a pipe; it does not hide interactive terminal input by itself. The Bash example disables echo during `read` and keeps the password out of command arguments. A secret manager can also supply the pipe.

Structured credentials can be seeded with `--credential-json-file`; an inline `--credential-json` value is also accepted but is visible in process arguments. Both conflict with `--password-stdin`. These creation commands write profiles to the active vault.

For supported browser-authorized providers, `profile-auth SELECTOR --request-json-file FILE` accepts a JSON request with `action` set to `configure`, `begin`, `finish`, `status` or `cancel`. Begin returns the public authorization address or device code; the user authorizes on the provider's page, and finish consumes its callback/code. Provider-specific client settings and tokens stay in the vault. Protect request files that contain secrets. Native Proton uses the separate `proton sign-in` flow below.

```bash
# auth-status.json contains: {"action":"status"}
aeroftp-cli profile-auth "Google Drive" --request-json-file ./auth-status.json --json
```

Profile maintenance also includes `profile-set-password`, `profile-duplicate`, `profile-convert-mode`, `profile-duplicate-mode`, `profile-export` and `profile-import`. Use their `--help` for the current flags. Since 4.2.6, `profile-import` takes `--on-existing skip|overwrite|duplicate`. The default is `skip`, which leaves an existing profile alone. `overwrite` replaces it. `duplicate` adds the file's copy beside it. A profile the file points at a different server is not overwritten, so its stored secrets stay put. Use `duplicate`, or delete the profile first.

`profile-duplicate-mode` and `profile-convert-mode` move a profile to another connection mode of the same service, with `--mode api|webdav|s3|ftp|sftp|native|cli`. The modes of FileLu, Filen and Dosya each sign in with their own credential: a duplicate starts without one, and a conversion asks for the new secret, because it deletes the old one. When the profile has an encrypted folder, both carry its secrets to the new profile.

### profile-add: Proton Drive

Since v4.2.4, a Proton profile can choose AeroFTP's native client or Proton's official CLI:

```bash
aeroftp-cli profile-add --name "Proton" --protocol proton --proton-mode native
aeroftp-cli proton sign-in "Proton"
aeroftp-cli --profile "Proton" ls /

# Alternative: a profile that uses the separately installed official CLI
aeroftp-cli profile-add --name "Proton CLI" --protocol proton --proton-mode cli
```

Without `--proton-mode`, a new profile uses the native client when the build includes it. Existing profiles without an explicit mode retain CLI behavior. CLI-mode profiles require `proton-drive auth login`; they are not authorized by `aeroftp-cli proton sign-in`. See the [Proton Drive setup guide](/providers/proton-drive) for the two modes' features and limitations.

### proton: Native Sign-in {#proton-native-sign-in}

```bash
aeroftp-cli proton sign-in "Proton"
aeroftp-cli proton sign-in "Proton" --no-browser
aeroftp-cli proton status "Proton" --json
aeroftp-cli proton sign-out "Proton"
```

`sign-in` opens Proton's page in the system browser and waits up to ten minutes for completion; Ctrl-C cancels it. `--no-browser` prints the address to an interactive terminal so you can open it on another device. The address contains a one-time key and is never written to JSON, stdout or redirected stderr. If no browser opens and no interactive terminal can show it, the command exits with code 5.

`status` checks for a saved session in the vault without contacting Proton. `sign-out` revokes the session and removes it from the vault while retaining the profile; a session still used by a duplicate profile remains active. Sign-in exits with 0 on success, 6 on authentication failure, 8 on expiry and 130 on cancellation.

### profiles

```bash
aeroftp-cli profiles            # text table mirroring the GUI My Servers layout
aeroftp-cli profiles --json     # canonical input for agents
aeroftp-cli profiles -i         # interactive prompt loop (v3.7.1)
```

Lists every server profile in the encrypted vault. The text format mirrors the GUI **My Servers** table (storage Used / Total / %, per-protocol footer, dedup-aware totals); `--json` carries the profile fields plus per-profile `auth_state` (`valid` / `expired` / `needs_refresh` / `no_credentials` / `unknown`) so agents can avoid connect-then-fail loops on profiles whose OAuth tokens expired silently. Passwords are never printed.

#### Interactive mode (`-i`, v3.7.1)

After the table renders, `-i` drops into a prompt loop. An action is a letter followed by one or more profiles (index, name or id), for example `l 1` or `c "My Cloud Drive" 7`: `n` new, `l` list, `t` tree, `d` delete, `f` favourite, `c` copy, `r` rename, `e` edit, `s` save in another mode, `v` convert to another mode, `u` switch user, `g` groups. Type `h` for the full list. The original two-character tokens still work for one profile:

| Token | Action |
|-------|--------|
| `1l` / `l1` | List the contents of profile #1 |
| `2t` / `t2` | Tree of profile #2 |
| `3d` / `d3` | Delete profile #3 (gated by name-typed confirmation) |
| `q` or `0` | Quit |

Both orderings (number-then-letter and letter-then-number) are accepted. The loop reuses the running binary via `current_exe()` so the output is byte-for-byte identical to the standalone subcommand the same row would invoke.

### pwd

Print the base path every relative path resolves against. It reads the saved profile and opens no connection, so it answers while the server is down.

```bash
aeroftp-cli pwd "My NAS"          # path on stdout, context on stderr
aeroftp-cli pwd "My NAS" --json   # profile, id, protocol, host, base, resolved_root
```

### ai-models

```bash
aeroftp-cli ai-models            # configured AI providers + models
aeroftp-cli ai-models --json
```

Lists every AI provider configured in the encrypted vault with the model saved for it: empty in the JSON and `-` in the table when none is saved. API keys are never printed. Useful for verifying which providers are wired up before invoking `agent --provider <id>`.

### agent-bootstrap

```bash
# General intro payload (recommended starting call for any agent)
aeroftp-cli agent-bootstrap --json

# Task-tailored variants
aeroftp-cli agent-bootstrap --task explore --path /var/www --json
aeroftp-cli agent-bootstrap --task verify-file --remote-path /a.txt --local-path ./a.txt --json
aeroftp-cli agent-bootstrap --task transfer \
    --source-profile "FTP Aruba" --dest-profile "AWS S3" \
    --source-path /www --dest-path /backup/www --json
```

Returns the canonical task-oriented quick-start that agents should follow before issuing real commands. Tasks: `explore`, `verify-file`, `transfer`, `backup`, `reconcile`. The payload includes the recommended workflow, the saved-profile inventory with `auth_state`, and ready-to-run command templates.

### agent-connect

```bash
# Single JSON envelope: connect + capabilities + quota + root listing
aeroftp-cli agent-connect "AWS S3" --json
```

Replaces the `connect &rarr; about &rarr; df &rarr; ls /` boilerplate sequence agents would otherwise have to issue. Returns a JSON envelope with four blocks: `connect`, `capabilities`, `quota`, `path`. Each block carries one of `ok` / `unsupported` / `unavailable` / `error`.

**Live-connect allowlist**: FTP, FTPS, SFTP, SCP, WebDAV, S3, GitHub, GitLab. For protocols outside the allowlist (pCloud, Dropbox, OneDrive, Box, Filen, MEGA, Koofr, kDrive, Jottacloud, Drime, FileLu, Dosya, Yandex, 4shared, Internxt, Swift, Azure, Google Drive, Zoho WorkDrive, Immich) the `connect` block returns `status: "unsupported"` but `capabilities`, `path`, and `profile` stay actionable, and the CLI exits 0 because the rest of the payload is still useful.

Exit codes: `0` ok or unsupported with valid capabilities, `1` connect attempted and failed, `2` profile lookup failed.

### agent-info

```bash
aeroftp-cli agent-info --json
```

Prints structured JSON describing safe / modify / destructive command groups, credential model, output hygiene, the saved profile inventory with per-profile `auth_state`, and (added v3.6.6) a `protocol_features` map keyed by protocol with feature tokens (`share_links`, `resume`, `server_copy`, `versions`, `thumbnails`, `change_tracking`, etc.) plus an `agent_connect_supported_protocols` array.

The `protocol_features` map collapses what used to require N `agent-connect` calls (one per profile) into a single batch query. **Recommended discovery surface for AI coding agents** before any capability-aware tool routing.

---

### import rclone

Import server profiles from rclone configuration files, with automatic password de-obfuscation where applicable.

```bash
# Auto-detect rclone.conf location
aeroftp-cli import rclone

# Specify path manually
aeroftp-cli import rclone /path/to/rclone.conf

# JSON output for scripting
aeroftp-cli import rclone --json
```

Supported rclone types: `ftp`, `sftp`, `s3` (all providers), `webdav` (Nextcloud, ownCloud), `drive`, `dropbox`, `onedrive`, `mega`, `protondrive`, `internxt`, `filen`, `box`, `pcloud`, `azureblob`, `swift`, `yandex`, `zoho`, `koofr`, `jottacloud`, `b2`, `opendrive`, `drime`, `cloudinary`, `imagekit`, `kdrive`, `dosya`. `kdrive` imports with the drive's numeric ID and a static Bearer API token (a token with a refresh token or an expiry is refused) and needs `root_folder_id = 1` in the remote, because without it rclone opens the Private folder; see the [kDrive guide](/providers/kdrive). Passwords are revealed from rclone's reversible AES-256-CTR obfuscation. Without `--apply` the command only prints what it would import; `--apply` writes the profiles and their credentials to the encrypted vault, as the GUI import does.

Since v4.2.4, `protondrive` imports a native Proton profile and its complete cached session, without importing the account password. If the session is incomplete, [sign in](#proton-native-sign-in) after importing. See [Proton Drive sessions](/features/rclone#proton-drive-sessions) for export and shared-session limits.

::: warning Re-import profiles imported before v4.2.1
Before v4.2.1, keys rclone writes in plain text (S3, Azure Blob, Swift and B2 keys, and the Drime, Cloudinary and ImageKit secrets) went through the reveal codec on import, and a small share was stored corrupted (0.4% of B2 application keys, 2.2% of Cloudinary secrets). Since v4.2.1 they are imported exactly as written. **A profile imported from rclone that fails to sign in should be imported again.**
:::

For compatibility details about existing `rclone crypt` remotes, see [rclone crypt interoperability](/features/rclone-crypt).

### import rclone-filter

Convert an rclone `--filter-from` file into an `.aeroignore` file (gitignore syntax). Useful when porting an existing rclone workflow to AeroFTP `sync` / `copy` operations that read `.aeroignore` for path filtering.

```bash
# Print the converted .aeroignore to stdout
aeroftp-cli import rclone-filter ~/.config/rclone/filter.txt

# Write directly to a file (refuses to overwrite without --force)
aeroftp-cli import rclone-filter filter.txt -o /project/.aeroignore

# Read filter rules from stdin (e.g. piping from another tool)
cat filter.txt | aeroftp-cli import rclone-filter -

# JSON envelope (status, input path, generated text, warnings)
aeroftp-cli import rclone-filter filter.txt --json
```

#### Why a converter is needed

rclone and gitignore look superficially similar (both use `+`/`-` style include/exclude or `pattern`/`!pattern`, both honor `*` and `**`, both ignore `#` comments) but the **match semantics are opposite**:

| Aspect | rclone | gitignore (`.aeroignore`) |
|---|---|---|
| Match resolution | **First** matching rule wins | **Last** matching rule wins |
| Include syntax | `+ pattern` | `!pattern` |
| Exclude syntax | `- pattern` | `pattern` |
| Reset directive | `! ` clears all rules above | (no equivalent) |
| Comments | `#` and `;` | `#` only |

To preserve precedence, the converter **reverses the rule order**: a rule that appeared first in the rclone file (and therefore had highest priority) ends up *last* in the `.aeroignore`, where it again wins under last-match-wins semantics.

#### Worked example

Input (rclone filter):

```
- target/
- node_modules/
- *.tmp
- *.log
+ /docs/IMPORTANT.md
+ /README.md
```

Output (`.aeroignore`):

```
# Generated by AeroFTP from rclone filter file
# Original rules were in first-match-wins order; here they are reversed
# to preserve semantics under gitignore last-match-wins rules.

!/README.md
!/docs/IMPORTANT.md
*.log
*.tmp
node_modules/
target/
```

The two `+` rules become `!` re-includes and end up at the top, where they win against any later exclude pattern under last-match-wins.

#### Warnings

Two non-fatal warnings can be surfaced (text on stderr, JSON in the `warnings` array). Neither aborts the conversion.

- **`! ` reset directive**: gitignore has no exact equivalent. The rules above the reset are kept (rather than silently discarded as rclone would do at runtime) and the warning prompts you to review and prune them manually if needed.
- **`{a,b}` brace alternation**: gitignore does not support brace expansion. The pattern is passed through unchanged; expand manually (`*.bak` and `*.old` as separate rules) if the rule needs to apply.

#### JSON envelope

```json
{
  "status": "ok",
  "input": "/path/to/filter.txt",
  "aeroignore": "# Generated by AeroFTP ...\n!/README.md\n...",
  "warnings": [
    "line 12: pattern '*.{bak,old}' uses brace alternation '{a,b}' which gitignore does not support; passed through unchanged"
  ]
}
```

When `-o <path>` is provided the envelope replaces the `aeroignore` field with `output` (the destination path) and `bytes_written` (the number of bytes flushed to disk).

#### Exit codes

| Code | Meaning |
|---|---|
| `0` | OK: conversion successful |
| `2` | Input file not found |
| `9` | Output file already exists and `--force` was not given |
| `11` | I/O error (failed to read stdin, write the output, etc.) |

The exit-code-9 design follows the convention used by `aeroftp-cli put -n` (`--no-clobber`): when refusing to overwrite, the operation is treated as "skipped" rather than a hard failure, keeping scripts that rerun the same conversion idempotent.

## GitHub Protocol

Every upload and delete creates a real Git commit. Branch-aware with automatic working branch creation for protected branches.

```bash
aeroftp-cli ls github://token:PAT@owner/repo@develop /src/ -l
aeroftp-cli put github://token:PAT@owner/repo ./fix.py /src/fix.py
aeroftp-cli cat github://token:PAT@owner/repo /README.md
```

## Global Flags

| Flag | Description |
| ---- | ----------- |
| `--profile <name>` / `-P` | Use saved server profile from encrypted vault |
| `--master-password <pw>` | Vault master password (env: `AEROFTP_MASTER_PASSWORD`) |
| `--json` / `--format json` | Structured JSON output to stdout |
| `--quiet` / `-q` | Suppress info messages (errors only) |
| `--verbose` / `-v` | Debug output (`-vv` for trace) |
| `--password-stdin` | Read password from stdin pipe |
| `--key <path>` | SSH private key file |
| `--token <token>` | Bearer/API token (env: `AEROFTP_TOKEN`) |
| `--tls <mode>` | FTP TLS: `none`, `explicit`, `implicit`, `explicit_if_available` |
| `--insecure` | Skip TLS certificate verification |
| `--trust-host-key` | Trust unknown SSH host keys |
| `--two-factor <code>` | 2FA code for Filen/Internxt (env: `AEROFTP_2FA`) |
| `--limit-rate <speed>` | Speed limit (e.g., `1M`, `500K`) |
| `--bwlimit <schedule>` | Bandwidth schedule (e.g., `"08:00,512k 18:00,off"` or `"1M"`) |
| `--parallel <n>` | Parallel transfer workers for recursive and bulk operations (default 4, up to 32). Each provider has its own ceiling (SFTP 16 connections, FTP 5, S3 and B2 their clone pools, single-session providers 1); when the ceiling is lower than the request the CLI prints a note in text mode |
| `--checkers <n>` | Directories listed at once by the remote scan of `sync`, `reconcile`, `check` and `cryptcheck` (default 8, range 1-64), capped by the provider's list pool |
| `--multi-thread-streams <n>` | Concurrent range streams for one large download (default 4, env `AEROFTP_MULTI_THREAD_STREAMS`); `1` restores a single stream. Used by S3, Azure, SFTP (independent connections), SCP (up to 8 channels of its one connection), and by WebDAV and Koofr after a strict 206 probe |
| `--multi-thread-cutoff <size>` | Minimum file size for a multi-stream download (default `250M`, env `AEROFTP_MULTI_THREAD_CUTOFF`) |
| `--sftp-readahead <N>` | SFTP read-ahead window (2 to 1024). Default 32 when unset; `AEROFTP_SFTP_READAHEAD=off` (or `0`) restores one read per round trip; a bandwidth cap always uses the serial loop |
| `--skip-restricted` | Recursive `put`: skip files or folders whose name the destination forbids, upload the rest and report each skip; the run ends `partial` (exit 4). By default the whole batch is refused before anything is uploaded |
| `--partial` | Resume interrupted transfers when the provider supports partial files or remote offsets. An upload continues only when a local record proves that this computer started uploading this version of the file to this destination, and the bytes checked on the server match the local ones: the first 64 KiB and the last 4 MiB of what is there. Otherwise the whole file is sent. A change between those two windows, made by something else after the interruption, is not detected. With `--inplace`, a download starts again from zero |
| `--bucket <name>` | S3 bucket name |
| `--region <region>` | S3/Azure region |
| `--container <name>` | Azure container name |
| `--include <pattern>` | Include only files matching glob (repeatable) |
| `--exclude-global <pattern>` | Exclude files matching glob (repeatable) |
| `--include-from <file>` | Read include patterns from file |
| `--exclude-from <file>` | Read exclude patterns from file. A filter the CLI cannot read (an age or size that does not parse, an invalid pattern, a file that cannot be opened) ends any command with exit 5 before it connects |
| `--min-size <size>` | Min file size filter (`100k`, `1M`, `1G`) |
| `--max-size <size>` | Max file size filter |
| `--min-age <duration>` | Skip files newer than (`7d`, `24h`) |
| `--max-age <duration>` | Skip files older than |
| `--max-transfer <size>` | Stop after N bytes transferred (`10G`, `500M`). Exit code 8, "stopped at a limit and nothing failed"; on `sync` a timeout that fails a transfer reports 4 instead. With `--json`, `over_budget` counts files left behind by the budget; an exact-budget stop can return 8 without that field. Its absence does not imply a timeout |
| `--retries <n>` | Retry failed transfers N times (default: 3) |
| `--retries-sleep <dur>` | Delay between retries (`5s`, `1m`, `500ms`). Default: 1s |
| `--max-backlog <n>` | Max queued parallel tasks (default: 10000) |
| `--files-from <file>` | Transfer only files listed in file (one per line, `#` comments) |
| `--files-from-raw <file>` | Like `--files-from` but preserves whitespace and empty lines |
| `--immutable` | Never overwrite existing files on destination. Since v4.2.1, an existing destination of a **different size** is refused as an error (exit 4) rather than skipped - it is most often the partial an interrupted upload left - and one of the same size is counted as skipped |
| `--no-check-dest` | Skip remote listing during sync (assume empty destination) |
| `--max-depth <n>` | Maximum recursion depth for ls, find, sync, get -r, put -r |
| `--default-time <ts>` | Fallback mtime when backend returns None (ISO 8601, RFC 3339, or `now`) |
| `--fast-list` | S3 only: recursive listing in a single API call |
| `--inplace` | Write downloads directly to final path (no .aerotmp temp file) |
| `--chunk-size <size>` | Override upload chunk size (e.g., `64M`). Min 5M for S3 |
| `--buffer-size <size>` | Override download buffer size (e.g., `256K`, `1M`) |
| `--dump <kinds>` | Debug: `headers`, `bodies`, `auth` (comma-separated) |

## Bandwidth Schedule (`--bwlimit`)

The `--bwlimit` flag accepts either a **plain rate** (`1M`, `500K`, `2G`, ...) or a **time-of-day schedule** in the rclone-compatible format:

```
"HH:MM,RATE HH:MM,RATE ..."
```

Each entry is a comma-separated pair: a time of day (24-hour `HH:MM`, **local time**) and a rate. Use the literal `off` (or `0`) to mean "unlimited". Whitespace separates entries; entries can be in any order, they are sorted internally before lookup.

```bash
# Throttle to 512 KB/s during business hours, ramp up to 10 MB/s at lunch,
# go full-speed after work, completely off overnight
aeroftp-cli sync --profile "backup" ./local /remote --bwlimit "08:00,512k 12:00,10M 18:00,off 23:00,off"
```

#### How the active rate is resolved

At runtime the active rate is the **last entry whose time is `<= now`**. If `now` is earlier than the first scheduled entry of the day, the schedule **wraps around midnight** and the rate of the *last* entry of the day stays in effect. So for `"09:00,1M 18:00,off"` the rate is `off` between midnight and 09:00.

Example with hours of the day on a single line:

```
   00:00         09:00          18:00            24:00
       │           │               │                │
       │   off    │   1 MB/s    │     off        │
       │ (wrap   ) │ (active)    │ (active)       │
```

#### Local time, not UTC

Times are interpreted in the local timezone of the machine running the CLI (matching rclone's behavior). On a host in CET, `08:00` means 8 AM Central European Time, not UTC. This is a deliberate choice for ergonomic scheduling.

#### Validation

- `HH` must be in `0..=23`, `MM` must be in `0..=59`. Malformed entries (e.g. `25:00,1M` or `10:99,2M`) are silently skipped, they cannot brick a schedule because the parser treats them as no-op.
- A schedule with **only** a plain rate and no `,` is treated as a global cap (`--bwlimit "1M"`).
- A schedule with **only** malformed entries falls back to "no limit" rather than crashing.

#### Limitation: rate is resolved once per command

The active rate is computed when the command starts. A long-running `sync --watch` that crosses a scheduled boundary (e.g. starts at 17:55 with `"18:00,off"`) will **not** automatically downshift at 18:00 in the current implementation.

## Output Hygiene

The CLI follows Unix conventions: **stdout** carries data only (file listings, content, JSON), **stderr** carries messages (progress bars, summaries, connection status). This makes piping safe:

```bash
aeroftp-cli ls sftp://user@host / --json 2>/dev/null | jq '.entries[].name'
aeroftp-cli cat sftp://user@host /data.csv > output.csv 2>/dev/null
```

Respects `NO_COLOR`, `CLICOLOR`, and `CLICOLOR_FORCE` environment variables.

## Exit Codes

| Code | Meaning |
| ---- | ------- |
| 0 | Success |
| 1 | Connection / network error |
| 2 | Not found |
| 3 | Permission denied |
| 4 | Transfer failed or partial |
| 5 | Configuration / usage error, including a global filter that cannot be read, which ends any command before it connects. Also a single file larger than the provider accepts, or a full storage quota: the same upload would fail again |
| 6 | Authentication failed |
| 7 | Not supported by protocol |
| 8 | Timeout or transfer-budget stop, with command-specific outcomes. A SITE reply timeout may follow an applied mutation: verify before retrying. Sync budget stops use `--max-transfer` (JSON `over_budget` counts skipped files; an exact-budget stop can return 8 with no such field, so inspect the configured limits) |
| 9 | Already exists / directory not empty (`--immutable`, `--no-clobber`) |
| 10 | Server error / parse error |
| 11 | I/O error |
| 99 | Unknown error |
| 130 | Interrupted by SIGINT (Ctrl+C). Since v4.2.1 this covers every transfer phase: `sync`, recursive and glob `get`/`put`, and single-file `get`/`put`/`pget`, with `"status": "interrupted"` in JSON output. A second Ctrl+C force-exits |

## CI/CD Example

```yaml
# GitHub Actions deployment
- name: Deploy to server
  env:
    DEPLOY_PASS: ${{ secrets.DEPLOY_PASSWORD }}
  run: |
    echo "$DEPLOY_PASS" | aeroftp-cli --password-stdin put \
      sftp://deploy@prod.example.com ./dist/ /var/www/ -r
```

For OAuth providers in CI, use `--profile` with the vault pre-configured on the runner:

```bash
AEROFTP_MASTER_PASSWORD=${{ secrets.VAULT_PW }} \
  aeroftp-cli sync --profile "Production S3" ./build/ / --direction upload --delete --max-delete 50
```

## Recent Highlights

- **v3.6.6 - Agent surface, onboarding polish, server SpeedTest**: new `agent-connect` (single-shot connect / capabilities / quota / path), `agent-info --json protocol_features` + `agent_connect_supported_protocols`, `head -c / --bytes` byte-range preview, `ls --limit` / `--files-only` / `--dirs-only` (same trio on `find` plus `--name <glob>`), `mkdir --json already_existed: bool`, per-profile `auth_state` (`valid` / `expired` / `needs_refresh` / `no_credentials` / `unknown`), `speed-compare` multi-server benchmark with JSON v1 / CSV / MD reports + password redaction. Cross-profile multi-select on My Servers and a new IconPicker dialog ship in the GUI counterpart.
- **v3.6.5 - Throughput parity with rclone, FTP home-directory fix, OAuth profile rename**: plain-FTP TLS-drain bypass (-74% on 100 MiB Docker FTP), SFTP buffer raised to 256 KiB (-36%), WebDAV PUT body 8 KiB &rarr; 256 KiB (-33%); FTP CLI now respects the server-provided home directory after login (no spurious `CWD /`); OAuth saved servers can be renamed from the Edit dialog (issue #127); `find` glob no longer matches as substring across 7 cloud providers; `mkdir + put` works on empty-prefix object stores; Dropbox missing-file detection drops the failure latency from ~3.5 s to ~150 ms; Koofr WebDAV preset path fix (issue #126); `pget` is now a real subcommand; banner cleanup; 39 `default_value = "_"` arguments now hide the `[default: _]` sentinel.
- **v3.6.4 - Windows keystore export fix, autostart UX, update opt-out**: `os error 5` on Windows export resolved (write handle kept through `flush + sync_all`); "Start minimized to tray" + "Don't check for updates" toggles; NSIS post-install hooks now actually run (CUSTOM_PRE_INSTALL macro names corrected) so HKCU PATH registration finally activates on every install (issue #125); silent uninstall preserves user data on WinGet upgrades.
- **v3.6.1 - Windows first-class delta sync**: AeroFTP ships **`aerorsync`**, a native rsync protocol 31 implementation in pure Rust. No `rsync.exe` bundle, no WSL requirement, byte-identical to stock rsync 3.4.1 in CI. See [AeroRsync](/features/aerorsync) for the architecture and [Delta Sync](/features/delta-sync) for the user-facing UI.
- **v3.5.4 - MCP hardening**: top-level `aeroftp-cli mcp`, vault auto-init in MCP, per-profile serialization, schema validation, S3 bucket fix from vault profiles, FTP/SFTP/WebDAV/Filen/FileLu/Drime/Immich error message hardening.
- **v3.5.3 - `sync --watch`**: continuous bidirectional sync with native filesystem watcher (inotify / FSEvents / ReadDirectoryChangesW), anti-loop cooldown, NDJSON output. Historical implementation notes are not a comparison of current competing products.
- **v3.5.3 - Agent-friendly flags**: `--files-from`, `--immutable`, `--no-check-dest`, `--max-depth`, `--inplace`, `--fast-list` (S3), `--compare-dest` / `--copy-dest`, `cleanup` for orphan `.aerotmp`.
- **v3.5.2 - Determinism**: 12 structured exit codes mapping all `ProviderError` variants, `mkdir --parents`, `rm --force`, `put --no-clobber`, `--chunk-size` / `--buffer-size` overrides.
- **v3.3.4 - Local server bridges**: `serve http`, `serve webdav`, `serve ftp`, `serve sftp`.

## Historical Test Results (v3.5.3)

These are archived results for v3.5.3, not validation of the current release or its current command inventory. Consult the [Test Reports](/test-reports/) for dated evidence.

**376 unit tests**, all passing. Run with `cargo test` in `src-tauri/`.

### Provider Coverage (116 tests)

| Provider | Tests | Areas |
| -------- | ----- | ----- |
| GitHub | 55 | Client, errors, GraphQL, rate limiting, releases, repo mode, branches, paths |
| MEGA | 19 | AES-CBC/CTR/ECB, chunk MAC, KDF v2, node keys, base64, native API, paths |
| Yandex Disk | 7 | Path encoding, resource entries, path resolution |
| FileLu | 6 | Deserialization, MIME detection, path normalization |
| FTP | 5 | DOS/Unix/MLSD listing parsing |
| Koofr | 4 | Config validation, timestamps, path splitting |
| WebDAV | 3 | XML properties, URL building, PROPFIND parsing |
| SFTP | 3 | Permissions formatting, path normalization, provider creation |
| S3 | 2 | Path-style and virtual-hosted URL building |
| OAuth 1.0 | 3 | Nonce, percent encoding, timestamps |
| OAuth 2.0 | 2 | Google config, callback parsing |
| HTTP retry | 2 | Delay bounds, retryable status codes |
| Provider types | 4 | Default ports, MEGA config modes, entry extensions |
| Provider factory | 10 | Server field parsing (hostname, IP, IPv6, WebDAV paths, ports) |

### CLI Binary (90 tests)

| Area | Tests | Details |
| ---- | ----- | ------- |
| URL parsing | 10 | FTP, SFTP, S3, WebDAV, MEGA, Koofr, OpenDrive, GitHub (incl. branch suffix, token) |
| pget (parallel download) | 10 | Chunk planning, assembly, binary integrity, temp cleanup, edge cases |
| serve http | 11 | Path sanitization, traversal prevention, URI decoding, null byte injection, bind validation |
| serve webdav | 5 | PROPFIND XML, file/dir entries, destination parsing, path building |
| Range requests | 5 | Normal, open-end, suffix, clamped, invalid |
| Speed limits | 5 | MB, KB, bytes, case-insensitive, invalid |
| Path validation | 5 | Traversal, null bytes, Windows drives, dotfiles, relative paths |
| Service auth | 6 | Loopback vs remote tokens, bearer/basic auth, credential generation |
| S3 profile defaults | 3 | Google preset, Wasabi template, existing endpoint preservation |
| Filename sanitization | 3 | Normal, ANSI escape removal, control characters |
| Profile options | 2 | Tencent COS path style, camelCase-to-snake_case |
| Tool policy | 2 | Danger levels, metadata/preview/exec distinction |
| Update checks | 2 | 24-hour frequency, invalid timestamp recovery |
| Release versioning | 2 | v-prefix stripping, semver comparison |
| Output formatting | 2 | Size (bytes to GB), speed |
| Provider port detection | 2 | Server info parsing, protocol fallback |
| Error exit codes | 1 | Provider error mapping |
| Agent path confinement | 1 | Initial path restriction |
| HTML escaping | 1 | XSS prevention |
| Served path building | 1 | Backend path with traversal confinement |

### Core Engine (170 tests)

| Module | Tests | Details |
| ------ | ----- | ------- |
| rclone crypt | 23 | EME encrypt/decrypt, name encrypt/decrypt, key derivation, chunk nonces, PKCS7, end-to-end |
| sync | 18 | Error classification, file comparison, journal, path portability, snapshots, templates, filters |
| sync scheduler | 17 | Time windows, day filters, overnight carry-over, interval validation, weekday logic |
| delta sync | 12 | Block sizing, signatures, rolling checksums, delta reconstruction, serialization |
| file watcher | 12 | Lifecycle, exclusions (git, OS, temp), event mapping, inotify capacity, modes |
| cross-profile transfer | 12 | Path mapping, time parsing, plan generation, request serialization |
| transfer pool | 10 | Compression modes, config validation, parallel sync results, extension detection |
| rclone import | 10 | INI parsing, FTP/FTPS/WebDAV mapping, obscure/reveal, export |
| MCP server | 12 | Initialize, transcript, tools/resources/prompts listing, request ID handling, cancel keys |
| cloud config | 5 | Default config, validation, conflict strategy, protocol backward compat |
| sync ignore | 5 | Patterns, comments, directory-only, negation, empty files |
| speech (STT) | 6 | Language normalization, WAV validation (mono/16kHz), transcription |
| provider commands | 8 | Remote URL matching (SSH, HTTPS, case-insensitive, boundary, collision) |
| transfer domain | 3 | Error redaction, timeout mapping, unknown kind fallback |
| agent memory DB | 2 | Prompt injection sanitization, content stripping |
| FTP transfer executor | 2 | Remote path splitting |
| session manager | 1 | Session lifecycle |
| session pool | 1 | Pool config validation |
| transfer settings | 1 | Serialization roundtrip |

### Live Provider Tests

All commands tested live against 12 providers via `--profile`:

| Provider | Protocol | connect | ls | put/get | head/tail | hashsum | check | about | df |
|---|---|---|---|---|---|---|---|---|---|
| WD MyCloud NAS | SFTP | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| axpdev.it | FTP | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| Playground | GitHub | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| MEGA.nz | MEGA | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| OpenDrive | OpenDrive | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| Filen | Filen (E2E) | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| Koofr | WebDAV | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| Koofr | Native API | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| WD MyCloud NAS | WebDAV | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| Backblaze B2 | S3 | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| Azure | Azure Blob | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| 4shared | OAuth 1.0 | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |

Additional commands tested on SFTP: `mkdir`, `rm`, `mv`, `cat`, `stat`, `find`, `tree`, `touch`, `dedupe`, `track-renames`, `bwlimit` - all PASS.

Filter system (`--include`, `--exclude-global`, `--min-size`, `--max-size`) and `check` with `hashsum` round-trip verification all passed on all providers.

### v3.5.3 Flag Validation & Stress Tests

46 targeted tests across 5 servers (FTP Docker, WebDAV Docker, SFTP Docker, S3 iDrive, SFTP NAS WD MyCloud). All PASS.

| Category | Tests | Servers | Result |
| -------- | ----- | ------- | ------ |
| Safety guards (`--no-check-dest + --delete`, `--immutable + --no-check-dest`) | 2 | FTP | PASS |
| `--files-from` (missing file, >10MB, filtering) | 4 | FTP | PASS |
| `--default-time` (invalid, naive, now, RFC 3339 Z, RFC 3339 +offset) | 5 | FTP | PASS |
| `--immutable` put single (skip existing) | 4 | FTP, WebDAV, S3, NAS | PASS |
| `--immutable` get (skip existing local) | 4 | FTP, WebDAV, S3, NAS | PASS |
| `--immutable` put -r (upload new, skip existing) | 4 | FTP, WebDAV, S3, NAS | PASS |
| `--no-check-dest` sync | 4 | FTP, WebDAV, S3, NAS | PASS |
| `--fast-list` (S3 recursive, FTP fallback) | 2 | S3, FTP | PASS |
| `--inplace` download | 4 | FTP, WebDAV, S3, NAS | PASS |
| `cleanup` dry-run + `--force` | 2 | FTP, WebDAV | PASS |
| `rm -r` multi-level (3-4 levels deep) | 3 | FTP, WebDAV, NAS | PASS |
| Bisync `--conflict-mode rename` | 3 | FTP, WebDAV, S3 | PASS |
| Stress: 50-file batch upload (parallel 8) | 1 | FTP Docker | PASS (0.8s) |
| Stress: 30-file batch upload (parallel 4) | 1 | S3 iDrive | PASS (20.5s) |
| Stress: bisync with 10 simultaneous conflicts | 1 | FTP Docker | PASS |
| `dedupe --mode list` | 1 | FTP | PASS |
| `--max-depth` find | 1 | FTP | PASS |

### Advanced Features (v3.4.8)

56 tests on 9 providers (Storj S3, Cloudflare R2, FTP Aruba, jianguoyun, InfiniCloud, Koofr, CloudMe, MEGA, 4Shared):

| Feature | Tests | Passed | Providers |
| ------- | ----- | ------ | --------- |
| mount (FUSE r/w) | 11 | 11 | S3, R2, FTP, WebDAV x4, MEGA |
| serve ftp | 6 | 6 | S3 |
| serve sftp | 1 | 1 | S3 |
| daemon + jobs | 5 | 5 | - |
| bisync (snapshot, conflict modes) | 7 | 7 | S3 |
| ncdu TUI | 4 | 4 | S3, R2, FTP |
| crypt overlay | 8 | 8 | S3 |
| transfer controls | 11 | 11 | S3, R2, FTP |
| serve http | 3 | 3 | S3, SFTP, FTP |
| **Total** | **56** | **56** | all passing |

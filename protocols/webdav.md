# WebDAV

> WebDAV adds file operations to HTTP: list a folder, create one, move, copy, and lock. Yaron Goland, Jim Whitehead, Asad Faizi, Steve Carter, and Del Jensen published it as RFC 2518 in February 1999. Jim Whitehead led the working group at UC Irvine. The current specification is RFC 4918 (June 2007), edited by Lisa Dusseault.
>
> The client sends methods such as PROPFIND, MKCOL, GET, PUT, MOVE, and COPY to a URL. HTTPS carries the same requests and often works through networks that block FTP, but firewall and proxy policies can still reject WebDAV methods. AeroFTP supports Basic and Digest authentication, a streaming PUT, and presets that fill in the endpoint path.

WebDAV is the remote file protocol used by Nextcloud, Seafile, CloudMe, and many NAS devices.

AeroFTP's WebDAV implementation uses the `reqwest` HTTP client with `quick-xml` for parsing PROPFIND responses, supporting both Basic and Digest authentication, TLS certificate validation, and streaming uploads.

For provider-specific setup guides, see:

- [Quotaless](/providers/quotaless)
- [Nextcloud](/providers/nextcloud)
- [Felicloud](/providers/felicloud)

## Connection Settings

![WebDAV connection with preset selector](/images/webdav-presets.png)
<!-- SCREENSHOT: WebDAV connection dialog showing the preset dropdown (Nextcloud, Seafile, CloudMe, Custom), Host field, Port (443), Path field auto-filled with "/remote.php/dav/files/USERNAME/", Username, and Password fields. -->

| Field | Value | Notes |
| ----- | ----- | ----- |
| Host | Server URL | e.g. `cloud.example.com` or `nas.local` |
| Port | `443` (HTTPS) or `80` (HTTP) | HTTPS is strongly recommended |
| Path | WebDAV endpoint path | Auto-filled by presets; e.g. `/remote.php/dav/files/user/` |
| Username | Your account username | |
| Password | Your account password | App passwords recommended for Nextcloud |

A port written in the server field is used as typed: since AeroFTP 4.2.9, `https://host:8443` connects to port 8443 in the app, the CLI, the MCP server, AeroCloud and AeroAgent, instead of falling back to 443. Storage totals count two WebDAV servers on the same host but different ports as two servers.

## Presets

AeroFTP includes preconfigured presets that auto-fill the endpoint path and port for popular WebDAV services. Select a preset from the dropdown, fill in your credentials, and connect.

| Preset | Endpoint Path | Port | Free Tier | Notes |
| ------ | ------------- | ---- | --------- | ----- |
| **Nextcloud** | `/remote.php/dav/files/USERNAME/` | 443 | Varies by provider | Enter only the server address: AeroFTP adds the path with your username |
| **Seafile** | `/seafdav` | 443 | Varies by deployment | Self-hosted and hosted Seafile services use the same SeafDAV path |
| **CloudMe** | `/` (host: `webdav.cloudme.com`) | 443 | 3 GB | Direct WebDAV access, no path prefix needed |
| **Felicloud** | `/remote.php/dav/files/USERNAME/` | 443 | 10 GB | Hosted Nextcloud-based service with the same DAV path pattern |
| **Murena Workspace** | `/remote.php/dav/files/USERNAME/` | 443 | 1 GB | Nextcloud-based, hosted in the EU; sign in with an app password. File versions are not available on this service |
| **Jianguoyun** | `/dav/` on `dav.jianguoyun.com` | 443 | 3 GB (monthly traffic cap) | App-specific password; see the [Jianguoyun guide](/providers/jianguoyun) |
| **InfiniCLOUD** | Your personal WebDAV URL, e.g. `https://<node>.teracloud.jp` | 443 | 20 GB | App password from My Page > Apps Connection; see the [InfiniCLOUD guide](/providers/infinicloud) |
| **Dosya** | `/webdav/<workspace>/All/` on `api.dosya.dev` | 443 | 5 GB | Email and API key; about 95 MiB per file, see the [Dosya guide](/providers/dosya) |
| **GMX** | `/` (host: `storage-file-eu.gmx.com`) | 443 | 2 GB | App-specific password; see the [GMX guide](/providers/gmx) |
| **mail.com** | `/` (host: `storage-file-us.mail.com`) | 443 | 2 GB | App-specific password; see the [mail.com guide](/providers/mailcom) |
| **Custom** | Any path | Any | -- | For any WebDAV-compatible server or NAS |

### Nextcloud Setup

Nextcloud is the most common WebDAV use case. To connect:

1. Select the **Nextcloud** preset.
2. In **Endpoint URL**, enter the address of your server (e.g. `https://cloud.example.com`). AeroFTP adds the WebDAV path.
3. Enter your Nextcloud username (case-sensitive).
4. For the password, generate an **app password** in Nextcloud: go to **Settings > Security > Devices & sessions** and create a new app password.

> **Important**: Do not use your main Nextcloud password if you have 2FA enabled -- it will be rejected. App passwords bypass 2FA and are the recommended authentication method.

### Seafile Setup

Seafile uses the SeafDAV extension for WebDAV access:

1. Open the **Add Service** tab and choose **Seafile**. The preset points to the hosted service, `https://plus.seafile.com/seafdav/`.
2. Enter your Seafile account credentials.
3. Only for your own server: open **Advanced**, click **Edit**, then **Edit anyway**, and replace the **Endpoint URL** with `https://your-server.com/seafdav/`.

> **Note**: On self-hosted Seafile, SeafDAV must be enabled by the server administrator: `ENABLE_SEAFDAV=true` in `.env` since Seafile 14.0, `enabled = true` in `seafdav.conf` up to 13.0. Hosted Seafile services typically manage this for you. If SeafDAV is disabled, you will receive a 404 error on the WebDAV endpoint.

### CloudMe Setup

CloudMe provides direct WebDAV access at `webdav.cloudme.com`:

1. Select the **CloudMe** preset.
2. The host is auto-filled to `webdav.cloudme.com`.
3. Enter your CloudMe username and password.
4. 3 GB of free storage is available.

## Root Boundary Enforcement

AeroFTP enforces a **root boundary** based on the configured WebDAV path. This means:

- Navigation is restricted to the initial path and its subdirectories.
- The `cd()` and `cd_up()` operations cannot navigate above the configured path.
- This prevents accidental access to other users' directories on multi-tenant servers.

For example, if you connect with path `/remote.php/dav/files/alice/`, you cannot navigate to `/remote.php/dav/files/bob/` even if the server would allow it. The root boundary is enforced client-side by AeroFTP.

## Authentication Methods

AeroFTP supports two HTTP authentication schemes for WebDAV:

### Basic Authentication

The default method. Username and password are sent as a Base64-encoded header on each request. When used over HTTPS (recommended), this is secure because the entire HTTP conversation is encrypted.

### Digest Authentication (RFC 2617)

Some WebDAV servers require Digest authentication, where the password is never sent over the wire -- instead, a hash-based challenge-response mechanism is used. AeroFTP auto-detects Digest authentication when the server responds with a `401 Unauthorized` and a `WWW-Authenticate: Digest` header, then automatically switches to the Digest scheme.

You do not need to configure this manually. AeroFTP handles the detection and switching transparently.

## Features

- **PROPFIND**: Directory listings are retrieved using the WebDAV `PROPFIND` method with `Depth: 1`. AeroFTP parses the XML response to extract file names, sizes, modification times, and content types.
- **TLS**: HTTPS connections verify the server certificate by default. For a private certificate authority, configure a certificate chain trusted by the system; keep certificate verification enabled.
- **Streaming uploads**: Files are streamed from disk with a declared `Content-Length`, without loading the entire file into memory. On Nextcloud, the transfer queue sends files of 256 MiB and more in chunks, up to four at a time. A chunk is 10 MiB, and larger for very large files. AeroCloud background sync and `--transfer-engine legacy` send the whole file in one `PUT`, so do not count on chunks to stay under a server's request size limit.
- **Resumed downloads**: An interrupted download can continue from the partial file.
- **Create directories**: The `MKCOL` method is used to create new directories on the server.
- **Delete**: The `DELETE` method removes files and directories (recursively for directories).
- **Move/Rename**: The `MOVE` method with a `Destination` header handles both moves and renames.
- **Copy**: The `COPY` method duplicates files on the server.
- **Locking**: `LOCK` and `UNLOCK`, on servers that implement them.
- **Nextcloud extras**: Trash, file versions (with the Versions app) and share links with an optional password and expiry.
- **Checksums**: Read from `oc:checksums` on Nextcloud and ownCloud. See [Checksums](/protocols/checksums).

## CLI Usage

Save a WebDAV profile with its full root path and HTTPS settings, then select it by name. This keeps passwords out of command arguments and shell history:

```bash
aeroftp-cli ls --profile "My Nextcloud" / --json
aeroftp-cli get --profile "My Nextcloud" /Documents/report.pdf ./report.pdf
aeroftp-cli put --profile "My Nextcloud" ./notes.txt /Documents/notes.txt
aeroftp-cli tree --profile "My Nextcloud" / -d 3
aeroftp-cli sync --profile "My Nextcloud" ./Documents/ /Documents/ --direction upload --dry-run --json
```

Since AeroFTP 4.3.0, on Nextcloud and ownCloud a path that starts from your files (`/Documents`) also opens in the app, without the long address in front.

Paths are relative to the saved WebDAV root. A root already ending in `/remote.php/dav/files/USERNAME/` should not be repeated in each path argument.

## Common Issues

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| `401 Unauthorized` | Wrong credentials or case-sensitive username | Verify credentials; ensure the username in the path matches your login exactly (case-sensitive on Nextcloud) |
| `404 Not Found` | Wrong endpoint path | Check the WebDAV path -- Nextcloud requires `/remote.php/dav/files/USERNAME/`, Seafile requires `/seafdav` |
| `405 Method Not Allowed` | Server does not support the requested WebDAV method | The server may have a limited WebDAV implementation; check server documentation |
| Cannot navigate above initial path | Root boundary enforcement | This is by design -- AeroFTP restricts navigation to the configured path |
| Slow directory listings (1000+ files) | WebDAV PROPFIND is verbose | WebDAV XML responses are larger than SFTP metadata; expect slower listing for very large directories |
| Self-signed certificate error | Server uses a self-signed TLS certificate | Use a certificate issued by a trusted CA, or install the private CA certificate in the system trust store; keep verification enabled. `--insecure` disables certificate verification and is only a temporary diagnostic workaround |
| 2FA login fails on Nextcloud | Using main password instead of app password | Generate an app password in Nextcloud Settings > Security > Devices & sessions |

## Tips

- For **Nextcloud**, always generate an app password. This is the officially recommended method and avoids issues with 2FA, rate limiting, and account lockout policies.
- WebDAV performance depends heavily on the server. For directories with many files, SFTP is significantly faster because it avoids the XML parsing overhead.
- When using AeroSync with WebDAV, the **size + modification time** compare mode is recommended. WebDAV servers do not consistently provide checksums, and the `getlastmodified` property may have only second-level precision.
- For NAS devices (Synology, QNAP) that offer both WebDAV and SFTP, prefer SFTP for better performance and more reliable file metadata.
- CloudMe's free tier (3 GB) is one of the few remaining free WebDAV services that works without any server-side configuration.

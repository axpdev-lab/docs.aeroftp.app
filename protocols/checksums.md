# Checksums and Hashes

Which digests each backend can hand back **without downloading the file**, and which it cannot.

The server-side checksum query does not download a remote file to hash it. Explicit content verification, such as `crypt verify`, is a separate operation that can stream remote content. A digest either comes from metadata the backend already holds -- an S3 ETag, a Google Drive `file.hashes` field, an ownCloud `oc:checksums` property -- or from work the *server* does on its own disk, as with `sha256sum` run over an SSH exec channel. Where a backend has nothing to offer, the Properties -> Checksum tab says so on the row itself instead of showing a Calculate button that cannot succeed.

**Local files are different.** AeroFTP reads them itself, so MD5, SHA-1, SHA-256, SHA-512 and BLAKE3 are all available for anything on your own disk, on every platform.

## Support matrix

| Backend | Server-side digests | Notes |
| --- | --- | --- |
| FTP | MD5, SHA-1, SHA-256, SHA-512, CRC32 (negotiated) | Depends on what the server advertises in FEAT: `HASH` (algorithm selected per request with `OPTS HASH`, from the list the server gives), or the older `XMD5` / `XSHA1` / `XCRC`. A server advertising none offers no digest. |
| FTPS | MD5, SHA-1, SHA-256, SHA-512, CRC32 (negotiated) | Depends on what the server advertises in FEAT: `HASH` (algorithm selected per request with `OPTS HASH`, from the list the server gives), or the older `XMD5` / `XSHA1` / `XCRC`. A server advertising none offers no digest. |
| SFTP | SHA-256 | Computed by the remote host with `sha256sum` over an SSH exec channel: the bytes are read on the server, never sent to us. Omitted if the host has no `sha256sum`. |
| SCP | SHA-256, MD5 | Computed on the server with `sha256sum` or `md5sum`. Each digest is offered only when the host has that tool. The bytes stay on the server. |
| WebDAV | SHA-1, MD5, Adler-32 (negotiated) | Only ownCloud and Nextcloud publish the `oc:checksums` property, and only for files uploaded by a client that sent one. Every other WebDAV server omits it. |
| S3 | MD5 | The ETag is the object MD5 only for single-part plaintext or SSE-S3 objects. The checksum query uses HEAD: multipart ETags do not yield an MD5; stat metadata still retains the raw ETag. Response headers identifying SSE-KMS (including DSSE) or SSE-C suppress MD5 even when the ETag has 32 hex characters. |
| Azure Blob | - |  |
| Swift | - |  |
| Google Drive | MD5, SHA-1, SHA-256 | Native Google Workspace documents have no byte stream and therefore no digest. |
| OneDrive | QuickXorHash, SHA-1 | QuickXorHash is the only one Microsoft guarantees for both personal and work or school accounts. SHA-1 is reported when the service sends it. Microsoft marks SHA-256 as not supported. |
| Dropbox | Dropbox content hash | Not a plain file digest: a SHA-256 over the SHA-256 of each 4 MiB block. Comparable only against another Dropbox content hash. |
| Box | SHA-1 |  |
| pCloud | MD5, SHA-1, SHA-256 |  |
| Yandex Disk | MD5 |  |
| Koofr | Koofr hash | The MD5 of the content, reported under Koofr's own name. AeroFTP compares it only against another Koofr hash. |
| Backblaze B2 | SHA-1 | Large files and uploads B2 recorded as `unverified:` carry no usable `contentSha1`; those are omitted. |
| GitHub | Git blob SHA-1 | The git blob SHA-1, computed over `blob <len>\0` + content, so it does not match a plain SHA-1 of the same file. |
| GitLab | - |  |
| Immich | SHA-1 | The asset checksum Immich records at upload time. |
| Twake Drive | MD5 |  |
| MEGA | - |  |
| Proton Drive | - (static default) | Native mode can return SHA-1 from signed file attributes; official CLI mode follows the static default. |
| Filen | - |  |
| Internxt Drive | - |  |
| Zoho WorkDrive | - |  |
| kDrive | - |  |
| Jottacloud | - |  |
| Drime | - |  |
| FileLu | MD5 |  |
| Dosya (native API) | SHA-256 | Only for files uploaded in one request, up to 50 MiB. A file uploaded in parts has no digest. |
| 4shared | - |  |
| OpenDrive | - |  |
| Google Photos | - |  |
| ImageKit | - |  |
| Uploadcare | - |  |
| Cloudinary | - |  |
| MTP | - |  |
| Local directory | MD5, SHA-1, SHA-256, SHA-512, BLAKE3 |  |

A backend's own scheme keeps its own name. Dropbox's `content_hash` is a SHA-256 over the SHA-256 of each 4 MiB block, and GitHub's is a git blob SHA-1 computed over a git header plus the content. Neither equals a plain digest of the same bytes, so AeroFTP reports them as "Dropbox" and "Git SHA-1" rather than aliasing them onto SHA-256 and SHA-1, where they would silently fail every comparison you made with them.

## Reading the table

**"(negotiated)"** means the list is what the *protocol* can carry, not a promise from your particular server. FTP announces its hash commands in the `FEAT` reply, and a server offering only `XCRC` can produce CRC32 and nothing else; AeroFTP narrows the Checksum tab to what your server actually advertised as soon as you connect. WebDAV is the same story: only ownCloud and Nextcloud publish `oc:checksums`, and only for files whose uploading client sent one.

**FTP `HASH`** lets the client pick the algorithm: AeroFTP selects the one you ask for with `OPTS HASH`, in the spelling the server listed, before sending `HASH`, and reads the digest from the reply whether it comes in one line or several. This, and SHA-512 over `HASH`, is supported in v4.2.5. On v4.2.0 a checksum from a server that implements `HASH` fails, and a reply to the older `XMD5` / `XSHA1` / `XCRC` commands can show the server's status code as part of the value.

**A dash** means no server-side digest at all. That is not always "not implemented yet": Azure publishes `Content-MD5` only for blobs whose uploader chose to send one, MEGA, Filen and Internxt hash client-side under their own end-to-end encryption scheme, and the media CDNs address assets by id rather than by content.

**A listed algorithm can still come back empty for one particular file.** An S3 ETag is the object MD5 only for single-part plaintext or SSE-S3 objects (excluding SSE-KMS and SSE-C); B2 records some uploads as `unverified:`; native Google Workspace documents have no byte stream to hash. In those cases AeroFTP tells you the digest is absent for that object rather than downloading the file to compute one behind your back.

## Inside the Overlays Path

Under a crypt overlay -- AeroCrypt or rclone `crypt` interop -- the server stores ciphertext. A server-side digest therefore covers the **encrypted** bytes and **will not match a hash of your local plaintext file**. That is what encryption means, not a fault.

AeroFTP still shows the digest, because it is a real answer to "has the stored object changed", and labels it as covering the stored ciphertext wherever it appears. Earlier versions refused to compute it at all, which left the tab dead in one of the places an integrity check is most wanted.

To check integrity **against your local files** inside an overlay, use the CLI:

```bash
aeroftp-cli crypt verify --profile myremote --local ~/Documents --remote /Vault
```

It stream-decrypts the remote objects without writing plaintext to disk, hashes the decrypted content, and reports matches, differences and files missing on either side.

::: tip Why sync never uses these
The sync engine asks a different question -- "can this digest be compared with a local one?" -- and for an overlay the answer is no. AeroSync therefore ignores ciphertext digests entirely; if it did not, every unchanged file inside the overlay would compare as different on every single cycle.
:::

## Where this table comes from

This table mirrors `src-tauri/src/providers/checksum_matrix.rs`. The generated table checked by repository tests lives in [`docs/PROTOCOL-FEATURES.md`](https://github.com/axpdev-lab/aeroftp/blob/v4.3.1/docs/PROTOCOL-FEATURES.md); this site is maintained alongside it. Connection-specific capabilities can refine that static table: **Proton native mode exposes SHA-1 when present in the signed file attributes**, while official Proton CLI mode exposes no provider checksum.

## Comparison and fallback

A checksum query and a sync comparison have different contracts. The best-effort sync comparison falls back to size and timestamp when a comparable digest is missing. CLI `check --checksum` falls back to size when the remote checksum is unsupported or a crypt overlay is active; a size match on that path is not proof of equal content. A proprietary hash such as Dropbox content hash, Koofr hash or Git blob SHA-1 cannot be compared directly with a plain local SHA-256. A checksum request is not a guarantee of full content verification on every provider.

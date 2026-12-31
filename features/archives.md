---
description: "Browse, create and extract archives on your computer, with optional AES-256 encryption for ZIP and 7z. Download a remote archive first."
---

# Archives

<ArchiveFormatCard />

AeroFTP includes a full archive management system for browsing, creating, and extracting compressed archives. It works on local files: download an archive from the server first, then open or extract it. The system handles seven archive formats with optional AES-256 encryption for ZIP and 7z.

## Supported Formats

| Format | Openness | Create | Extract | Encryption | Compression | Notes |
| ------ | -------- | ------ | ------- | ---------- | ----------- | ----- |
| ZIP | Open | Yes | Yes | AES-256 (WinZip AE-2) | Deflate | Most widely compatible format |
| 7z | Open | Yes | Yes | AES-256 | LZMA2 | Best compression ratio, strong encryption |
| TAR | Open | Yes | Yes | -- | None | Uncompressed tape archive, preserves Unix permissions |
| GZ | Open | Yes | Yes | -- | Gzip (Deflate) | Single-file compression, commonly paired with TAR |
| XZ | Open | Yes | Yes | -- | LZMA2 | High compression ratio, slower than GZ |
| BZ2 | Open | Yes | Yes | -- | Bzip2 | Good compression, moderate speed |
| RAR | Proprietary (read-only) | -- | Yes | -- | RAR | Extract only, no creation, because the RAR format is proprietary |

> **Openness legend:** *Open* formats have a public specification, so AeroFTP can both create and extract them. *RAR* is proprietary: RARLAB's source-available UnRAR allows extraction only, and only the closed WinRAR/`rar` tool can create .rar, so no AeroFTP tool can write it. This is a format limitation, not an AeroFTP scope choice. AeroFTP's own native containers (.aerovault, .aerozip, .aeroftp) are open and documented.

## Archive Browser

Double-click a local archive to open the Archive Browser, or right-click it and select **Browse Archive**. It opens `.zip`, `.7z`, `.rar`, `.tar`, `.tar.gz`, `.tgz`, `.tar.xz`, `.txz`, `.tar.bz2`, `.tbz2` files. A standalone `.gz`, `.xz` or `.bz2` file holds a single file and has no listing: right-click it and use **Extract Here** or **Extract to Folder**. The browser displays the archive contents in a navigable file tree without extracting the entire archive to disk.

![Archive Browser showing ZIP contents](/images/archive-browser.png)
<!-- SCREENSHOT: Archive Browser showing the contents of a ZIP file with a folder hierarchy, file names, sizes, dates, and compression ratios in columns. Include the toolbar with Extract Selected and Extract All buttons -->

### Browsing Features

- **Directory navigation** -- browse into folders within the archive as if it were a regular directory tree
- **File metadata** -- view the original and compressed size of each entry
- **Preview** -- open a single file from the archive
- **Selective extraction** -- extract a single file without unpacking the entire archive

### Remote Archives

The Archive Browser does not open an archive that is still on the server. Download it to the local panel, then open it there.

## Creating Archives

Right-click one or more files or directories and select **Compress** to open the CompressDialog.

![CompressDialog with format and password options](/images/compress-dialog.png)
<!-- SCREENSHOT: CompressDialog showing the format selector (ZIP selected), compression level slider, password field with show/hide toggle, file count and estimated size summary, and the Compress button -->

### Step-by-Step

1. **Select files** -- choose one or more files or directories in the file list. The dialog displays the total file count and estimated uncompressed size.
2. **Choose format** -- select the output format from the dropdown: ZIP, 7z, TAR, TAR.GZ, TAR.XZ, or TAR.BZ2, plus GZ, XZ, and BZ2 for a single file.
3. **Set compression level** -- pick a level where applicable. Higher levels produce smaller files but take longer to compress.
4. **Set a password** (optional) -- for ZIP and 7z formats, enter a password to encrypt the archive contents. The password field includes a show/hide toggle.
5. **Review and compress** -- verify the summary (file count, format, encryption status) and click **Compress** to create the archive.

### Encryption Details

- **ZIP encryption** uses the WinZip AE-2 standard with AES-256. This is compatible with most modern archive tools (7-Zip, WinRAR, macOS Archive Utility, and others).
- **7z encryption** uses the native 7z AES-256 encryption header, which encrypts the file contents and, with **Encrypt file names** turned on, the filenames too. This provides stronger metadata protection than ZIP, where filenames remain visible even when encrypted.

> **Security note:** ZIP passwords are handled with the `secrecy` crate and zeroized from memory after use, preventing password leakage through memory dumps.

## Encrypted Archives

When opening a password-protected archive, AeroFTP prompts for the password before displaying the contents.

### 7z Password Detection

Detecting whether a 7z archive is encrypted is non-trivial because the format does not expose a simple encryption flag in its header. AeroFTP uses a content probe approach via `for_each_entries` to reliably identify encrypted archives: if iterating entries fails with an encryption error, the password prompt is shown.

### ZIP Password Detection

ZIP archives include encryption flags in their local file headers, making detection straightforward. AeroFTP checks these flags before attempting extraction.

## AeroAgent Integration

AeroAgent includes two archive tools that let you create and extract archives using natural language:

| Tool | Safety | Description |
| ---- | ------ | ----------- |
| `archive_compress` | medium | Create ZIP/7z/TAR archives with optional AES-256 password |
| `archive_decompress` | medium | Extract archives with automatic format detection and password support |

### Examples

- *"Compress all .log files in /var/log into a password-protected ZIP"*
- *"Extract the backup.7z archive to ~/restored/"*
- *"Create a tar.gz of the src/ directory"*

AeroAgent selects the appropriate format, handles password prompts, and reports the result with file count and compressed size.

## Format Selection Guide

| Scenario | Recommended Format | Reason |
| -------- | ------------------ | ------ |
| Sharing with non-technical users | ZIP | Universal compatibility |
| Maximum compression | 7z (LZMA2) | Best ratio, but slower |
| Encrypted archive with hidden filenames | 7z with **Encrypt file names** | Encrypts filenames and content |
| Unix system backups | TAR + GZ or TAR + XZ | Preserves permissions and ownership |
| Fast compression of large files | GZ | Good speed/ratio balance |
| Compatibility with Linux package managers | XZ | Standard for `.tar.xz` distribution |

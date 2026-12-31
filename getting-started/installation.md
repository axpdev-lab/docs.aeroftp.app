# Installation

AeroFTP is available for **Linux**, **Windows**, and **macOS**. All packages are built in a clean GitHub Actions CI environment and distributed through [GitHub Releases](https://github.com/axpdev-lab/aeroftp/releases). AeroFTP is free and open-source with no license keys, subscriptions, or telemetry.

## Supported Platforms

| Platform | Formats | Install Method |
| --- | --- | --- |
| **Linux** | `.deb`, `.rpm`, `.AppImage`, `.snap`, AUR | Package manager, Snap Store, or direct download |
| **Windows** | `.msi`, `.exe`, portable `.zip` | MSI or NSIS installer, or extract the portable ZIP |
| **macOS** | `.dmg` | Drag to Applications |

## System Requirements

| Requirement | Minimum | Recommended |
| --- | --- | --- |
| **Disk space** | ~600 MB installed (Linux `.deb`) | Additional space for cache |
| **RAM** | 256 MB | 512 MB or more |
| **OS (Linux)** | Ubuntu 22.04, Fedora 38, Arch (current) | Ubuntu 24.04+ or equivalent |
| **OS (Windows)** | Windows 10 (1709+) | Windows 11 |
| **OS (macOS)** | macOS 10.13 (Intel), macOS 11 (Apple Silicon) | macOS 14+ |
| **Linux runtime** | WebKitGTK 4.1 (`libwebkit2gtk-4.1`) | Included in most desktop distributions |

> **Note:** On Linux, AeroFTP requires the WebKitGTK 4.1 runtime library. Most desktop distributions (Ubuntu, Fedora, Arch with a desktop environment) include it by default. See the [Linux installation guide](linux.md) for manual installation commands if needed.

## Choose Your Platform

- **[Linux](linux.md)** -- `.deb`, `.rpm`, `.AppImage`, Snap Store, or AUR (Arch)
- **[Windows](windows.md)** -- `.msi` installer (recommended), `.exe` NSIS installer, or portable `.zip`
- **[macOS](macos.md)** -- `.dmg` disk image

## Downloading

All releases are published on the [GitHub Releases page](https://github.com/axpdev-lab/aeroftp/releases). Each release includes:

- Platform-specific installers and packages
- A changelog describing all changes in the release
- SHA-256 checksums for every artifact

To download the latest version, visit the Releases page and select the appropriate file for your platform and architecture.

## Verifying Downloads

Release artifacts are built by GitHub Actions with recorded build configuration. To verify the integrity of a downloaded file, compare its SHA-256 checksum against the value published on the Releases page:

```bash
# Linux / macOS
sha256sum AeroFTP_<version>_amd64.deb

# Windows (PowerShell)
Get-FileHash .\AeroFTP_<version>_x64_en-US.msi -Algorithm SHA256
```

If the checksum matches the value listed on the GitHub Releases page, the file has not been tampered with during download.

## Auto-Update

AeroFTP includes a built-in update checker that runs every 24 hours. When a new version is available, a non-intrusive notification appears with the option to download and install the update.

- **AppImage (Linux)**: Full auto-update support. The app downloads the new AppImage, atomically replaces the current AppImage after verification and restarts it.
- **Snap (Linux)**: Updates are handled automatically by the Snap daemon.
- **.deb / .rpm (Linux)**: The app downloads the matching package and requests installation through the system package tools and their authorization flow.
- **Windows**: The app downloads the matching MSI, NSIS or portable ZIP, verifies it and offers **Install & Restart**.
- **macOS**: The app downloads the DMG and opens it for manual installation.

### Updating from 4.2.8 or 4.2.9

On **Windows 10**, and most likely on **macOS**, AeroFTP 4.2.8 and 4.2.9 cannot install a new version by themselves. The service they use to verify an update now requires TLS 1.3, which their updater cannot use on those systems. Download 4.3.1 from the [GitHub release](https://github.com/axpdev-lab/aeroftp/releases/tag/v4.3.1) and install it over the current version: your servers and settings stay. Skip 4.3.0: on Windows it [closes when AeroAgent is opened](/releases/4.3.1). From 4.3.0 on, the app can verify updates again on Windows 10 and macOS.

After the update, interrupted uploads start again from zero, once. With several accounts, AeroCloud may be paused: sign in to the account that set it up and press **Resume**.

## File Associations

AeroFTP registers itself as the handler for `.aerovault`, `.aerozip`, `.aeroftp`, `.aeroftp-keystore` and `.aeroftp-script` files. Double-clicking an `.aerovault` file in your operating system's file manager will open it directly in AeroFTP's vault browser.

The **File associations** panel, under **Settings > File Handling**, shows which file types open with AeroFTP and lets you change them. The operating system stays the source of truth: use **Refresh** after changing a default outside AeroFTP. On Windows the installer registers the file associations, but Windows still requires a user choice: open **Settings > Apps > Default apps** and pick AeroFTP for the AeroFTP file types, or use **Open with** on a file once.

### Protocol Links

Since AeroFTP 4.2.9, the same panel has a **Protocol links** section for the URL schemes `ftp`, `ftps`, `ftpes`, `sftp`, `scp`, `webdav`, `webdavs`, `dav`, `davs` and `s3`. Each scheme shows its current handler and has:

- an **Accept links** switch, which lets AeroFTP open links of that scheme
- a **Make default** action, which makes AeroFTP the system handler for the scheme. Turn on **Accept links** first. On Windows the action opens the system default-apps page (`ms-settings:defaultapps`) and you choose AeroFTP there, because Windows does not set a default silently

A link opened from a browser or another application is not connected straight away: AeroFTP shows where it will connect and which saved profile it matches, and connects only after you confirm. If no saved profile matches the link, the confirmation shows a masked password field you can fill (for `s3://`, also an access key ID when the link supplies none); only what you type is used, the link itself never supplies a password, no environment variable or AWS chain is read, and a blank field connects with no password. When a saved profile matches, there is no credential input at all: the saved secret stays in the vault. See [Links from your system](/cli/commands#links-from-your-system).

> **Next step:** Once installed, follow the [Quick Start](quick-start.md) guide to connect to your first server.

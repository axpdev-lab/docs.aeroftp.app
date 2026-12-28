---
description: "Save server profiles as mounts, mount them with one click, open them in your file manager, attach them at login."
---

# AeroMount

AeroMount is AeroFTP's persistent mount registry (also called the Mount Manager). Save any saved server profile as a reusable mount configuration, mount and unmount with a single click, open the mount in your OS file manager, and optionally have AeroFTP attach the mount automatically on system login.

AeroMount is reachable from three places:

- **File menu** -> **AeroMount...**
- **My Servers** toolbar (AeroMount button)
- The **address bar** of any connected remote, via the mount glyph next to the path

> AeroMount wraps `aeroftp-cli mount` (FUSE on Linux / macOS, WebDAV bridge on Windows) and `aeroftp-cli daemon` for autostart. Every mount you save in the GUI works identically from the CLI; no GUI is required to attach a mount.

![AeroMount dialog](/images/mount-manager.png)

The header carries the **Sidecar** / **Vault** toggle that decides where the registry lives, and a refresh button that re-reads the config from disk. Saved mounts (here, **MEGA Dev**) appear as one-row entries with inline Mount, Edit, and Delete actions. The lower **NEW MOUNT** card is the inline editor: pick a saved profile (here, **OpenDrive** is selected from the filterable profile list), set a display name, the remote base path, the local mountpoint, the metadata cache TTL, and the three flags **Mount read-only**, **Allow other system users**, and **Mount automatically on startup**.

## Saved Mount Configurations

Each row in AeroMount represents a complete mount configuration that survives across launches. Click **+ Add Mount** to open the inline editor; click the pencil icon on any existing row to edit it.

| Field in the editor | Purpose |
|---------------------|---------|
| **Profile picker** | Every saved profile, including SCP. Each row shows the profile name, protocol badge (e.g. `OPENDRIVE`, `FTP`, `SCP`), and saved host or path. The search box filters that text. It does not drop a protocol. |
| **Display name** | Human-readable label for this mount (defaults to the profile name; rename freely). |
| **Remote base path** | Subtree of the remote that becomes the root of the mount. `/` mounts the entire account. |
| **Local mountpoint** | Local directory (Linux / macOS) or a drive letter (Windows). The default is `~/aeroftp-mounts/<slug>`. |
| **Metadata cache (seconds)** | Directory-listing cache TTL. Default `30`; raise it for higher latency providers, lower it for collaborative folders that change often. |
| **Mount read-only** | Mount the share as read-only. On Windows it takes effect since AeroFTP 4.3.0; earlier versions still accepted changes there. |
| **Allow other system users** | Linux only -> add `allow_other` so other system users can read the mount. |
| **Mount automatically on startup** | When enabled, the mount is attached on system login (see [Phase B](#phase-b-autostart)). |

Per-row actions on saved mounts: **Mount** (green play), **Edit** (pencil), **Delete** (red trash). When a mount is active the play button switches to a stop button, and an **Open in file manager** glyph appears.

On Windows, an inline **Pick free drive letter** helper scans the system for the first unused drive letter so the **Local mountpoint** field always has a working default.

## Where Mount Configs Are Stored

The dialog header carries a single **Sidecar / Vault** toggle that decides where the mount registry lives. The active mode is shown right under the **AeroMount** title (in the screenshot above, **Sidecar**):

- **Sidecar JSON** (default, daemon-friendly) -> a plaintext JSON file alongside the user config. This is the right choice when `aeroftp-cli daemon` runs as a system or user service: the daemon does not need vault unlock to read the mount list.
- **Encrypted vault** -> the registry is stored inside the AeroFTP vault and is decrypted on demand whenever the dialog is opened.

The toggle round-trips both ways. Switching from sidecar to vault re-encrypts the existing entries and removes the plaintext file; the inverse path emits a fresh sidecar from the decrypted entries. The refresh button next to the toggle re-reads the active store from disk so changes made by the CLI or the daemon outside of the GUI are picked up without closing the dialog.

> **Mount configs themselves never carry secrets.** The mount only stores the profile name + remote path + mountpoint metadata. Authentication (passwords, OAuth tokens, SSH keys, API keys) always flows through the encrypted vault via `aeroftp-cli --profile <name>`. Even the sidecar JSON is safe to back up: it cannot connect to anything without the matching vault entry.

## Phase B - Autostart

When **Auto-start** is enabled on a mount, AeroFTP installs the right OS-level hook so the mount is attached on every system login:

- **Linux** -> a `systemd --user` unit named after the mount, enabled with `systemctl --user enable --now aeroftp-mount-<id>.service`. The unit runs `aeroftp-cli mount --profile <name>` with the mount's stored options.
- **Windows** -> a Task Scheduler entry that starts when you sign in and runs `aeroftp-cli.exe mount` in your session. Since AeroFTP 4.3.0 it is created without administrator rights, starts also on battery, and has no time limit: Windows used to stop it after 72 hours. For a mount saved with an earlier version, turn **Mount automatically on startup** off and on again to create the new entry.
- **macOS** -> autostart is not wired to a `launchd` agent in v4.2.5; mounts can still be triggered from the GUI or from `aeroftp-cli` manually until LaunchAgent support lands in a future release.

Unattended mount autostart is unavailable while the credential vault uses a master password, because the daemon cannot answer the password prompt. Unlock and mount manually in that configuration.

Toggling Auto-start off removes the corresponding unit / task. The user-mode placement keeps the autostart entry isolated from system-level services and avoids any need for `sudo` / Administrator elevation during install.

Since AeroFTP 4.3.0 saved mounts belong to the AeroFTP account that saved them. Another account on the same computer does not see them.

> **Before an update on Windows**, unmount AeroFTP drives, also the ones that start at sign-in. The update does not start while a drive is mounted, and says so.

## Phase C - Open Mount in File Manager

The **Open in file manager** action collapses three steps into one click:

1. If the profile already has a saved mount, it is reused; otherwise AeroFTP synthesises a default mount config (sensible mountpoint under the user home on Linux / macOS, first free drive letter on Windows) and saves it to the registry on the spot.
2. The mount is attached if it is not already running.
3. AeroFTP waits **800 ms** for the FUSE / WebDAV layer to settle, then hands off to the OS default file manager (`xdg-open`, Finder, Explorer).

The 800 ms grace window matters: opening the file manager too eagerly leaves it pointing at an empty directory because the mount has not finished negotiating its first directory listing yet. The same path is taken from the address bar's mount glyph on a connected remote, so a single click takes you from "browsing in AeroFTP" to "the mount is live and your OS file manager is open inside it".

## Credential Flow

Mounts inherit their credentials from the GUI's vault automatically:

```
AeroMount row
   |
   v
aeroftp-cli mount --profile <name> ...
   |
   v
CredentialStore (vault.db) -> resolved at mount time, never written to disk in plaintext
```

Because the CLI shares the same Rust backend as the GUI, opening a mount from AeroMount and starting the same mount from a terminal produce byte-for-byte identical processes. There is no second credential store; there is no GUI-only auth path.

> See [credential isolation](/credential-isolation) for the vault model that makes this work without leaking secrets into the mount registry, the systemd unit, or the Task Scheduler entry.

## Compatibility

| Platform | Backend | Mount surface |
|----------|---------|---------------|
| **Linux** | FUSE 3 | `/mnt/...`, any user-writable directory |
| **macOS** | macFUSE | `/Volumes/...`, any user-writable directory |
| **Windows** | WebDAV bridge | Drive letter (`Z:`, `Y:`, etc.) or UNC path |

The mount picker lists every saved profile and filters only by the search text, so a saved SCP profile is included. On Linux and macOS, `aeroftp-cli mount` connects that profile and runs the FUSE session. There is no SCP exclusion on that path. GitHub and Drime Cloud remain a poor fit for a folder mount because they are not a hierarchical filesystem. [AeroCloud setup](/features/aerocloud#supported-integrations) is a separate list, and SCP is not in that wizard yet.

## What a mounted drive can do on Windows

The Windows drive goes through a WebDAV bridge and the WebDAV client of Windows. In AeroFTP 4.3.0:

- **Works:** listing, opening and reading files, renaming, creating a folder and deleting.
- **Does not work:** copying a new file to the drive. Windows shows an error and an empty file with that name stays on the server. Upload with the file panel, AeroSync or `aeroftp-cli put` instead.
- **Do not rely on saving an open document on the drive.** Whether it works depends on how the program writes the file.
- **Read-only drives:** nothing changes on the server, but Windows may give a program that deletes a file no error.
- **Dates from an FTP server without MLSD** are read as UTC, because such a listing has no time zone. On a server that lists in another zone the shown time is off by that zone.
- **A drive mounted at sign-in** leaves its console window open, and AeroMount shows it as not mounted, so it cannot be unmounted from the app. Seen on Windows 11.

## Troubleshooting

**Mountpoint busy on Linux** -> a previous run did not unmount cleanly. Run `fusermount -u <mountpoint>` (or `umount -l <mountpoint>` if FUSE is wedged) and try again.

**Drive letter already taken on Windows** -> use the **Pick free drive letter** helper or pick a letter manually. AeroMount refuses to clobber an existing assignment.

**Auto-start unit does not fire on Linux** -> confirm `systemctl --user is-enabled aeroftp-mount-<id>.service`. Lingering must be enabled (`loginctl enable-linger <user>`) for the mount to come up before login on headless boxes.

**Mount looks empty in the file manager** -> the 800 ms settle window is sometimes not enough on slow networks. Wait a moment and refresh; the mount is attached, the listing is just not paged in yet.

## See Also

- [CLI: `mount`](/cli/commands#mount) - the underlying command, runnable on its own
- [CLI: `daemon`](/cli/commands#daemon) - the persistent service that hosts auto-started mounts
- [AeroCloud](/features/aerocloud) - background sync alternative when you do not need a live filesystem
- [Credential isolation](/credential-isolation) - how the vault keeps mount configs free of secrets

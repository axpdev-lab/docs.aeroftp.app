---
description: "Turn any server into a private cloud: background sync from the tray, file manager badges, selective sync and versioning."
---

# AeroCloud

AeroCloud turns a supported server into a private personal cloud. The wizard offers the sync surface in the table below, with maturity badges for each one. SCP is a transport in AeroFTP and is not in that wizard yet. Background sync from the system tray, native file manager badges, selective sync, file versioning (`.aeroversions/`), `.aeroignore` patterns.

## Supported Integrations

AeroCloud supports the sync surface exposed by the desktop wizard. The maturity badges below are the same ones used in the app. `GitHub` and `Drime Cloud` are excluded from AeroCloud sync because their models do not fit the background-sync workflow.

### Wizard Sync Tiers

| Integration | Auth | Maturity | Wizard caveat / operational note |
| --- | --- | --- | --- |
| FTP | Username / Password | Beta | Requires MFMT support for reliable timestamps. |
| FTPS | Username / Password | Beta | Requires MFMT support for reliable timestamps. |
| SFTP | Password / Key / Agent | Stable | Best overall fit for full AeroCloud sync. |
| WebDAV family | Username / Password | Stable | Covers generic WebDAV plus hosted variants such as Nextcloud, Seafile, TAB.DIGITAL, Felicloud, CloudMe, InfiniCLOUD, Jianguoyun, and similar presets. |
| S3 family | Access Key / Secret | Stable | Covers AWS S3, Cloudflare R2, Backblaze S3, Wasabi, DigitalOcean Spaces, MinIO, Oracle Cloud, S3Drive, and similar S3-compatible presets. |
| Azure Blob | Shared Key / SAS | Stable | Treated as a first-class object-storage sync target in the wizard. |
| Dropbox | OAuth 2.0 PKCE | Stable | Native Dropbox API path with strong sync behavior. |
| OneDrive | OAuth 2.0 PKCE | Stable | Native Microsoft Graph path with strong sync behavior. |
| kDrive | API token | Stable | Native provider with no wizard caveat. |
| Koofr | Email + app password | Stable | Native provider with no wizard caveat. |
| OpenDrive | Session auth | Stable | Native provider with no wizard caveat. |
| Box | OAuth 2.0 | Beta | Stricter API rate limits than other providers. |
| pCloud | OAuth 2.0 | Beta | OAuth flow may require periodic re-authorization. |
| Zoho WorkDrive | OAuth 2.0 | Beta | Team ID resolution adds setup complexity. |
| Yandex Disk | OAuth 2.0 | Beta | Service may be blocked in some regions. |
| MEGA | Email / Password | Beta | MEGAcmd mode needs the external MEGAcmd daemon running. |
| Filen | Email / Password + optional 2FA | Beta | End-to-end encryption adds sync overhead. |
| Internxt | Email / Password (+ 2FA) | Beta | End-to-end encryption adds sync overhead. |
| FileLu | API key / saved profile | Beta | Region latency can vary; sync uses hash comparison. |

The wizard also offers Backblaze B2 (native API), ImageKit, Uploadcare and Cloudinary. Google Drive, Jottacloud and 4shared are wired in the sync backend but stay out of the wizard until a saved profile passes the live connect check the wizard list is built from (`AEROCLOUD_OFFERED` in `src/components/AeroCloudProtocols.tsx`); Proton Drive and Twake Drive have not been through that check yet. OpenStack Swift, SCP and the native Dosya provider are not offered. For Dosya, use its S3 or WebDAV profile. Its SFTP profile is offered too, for files up to 352 MiB.

### How To Read The Matrix

- **Stable** means the wizard treats the integration as production-grade for day-to-day AeroCloud usage.
- **Beta** means the integration is usable, but the desktop app exposes a concrete caveat in the wizard.
- **Alpha** means the integration is available, but operational rough edges are still expected.
- **WebDAV family** and **S3 family** are documented by analogy: if a preset is not shown as its own row in the AeroCloud wizard, it inherits the family tier unless its provider guide states otherwise.

## Background Sync

AeroCloud runs in the system tray and synchronizes files in the background. The cloud provider factory dispatches connections for all supported protocols - direct-auth, OAuth 2.0, and OAuth 1.0. Protocol maturity badges in the setup wizard indicate sync reliability per provider.

When background sync is active:

- The **tray icon** shows sync status (idle, syncing, paused, error)
- **Sync intervals** are configurable per cloud connection
- The **tray menu** offers Sync Now, Pause Sync and Open Cloud Folder
- **Filesystem watcher** (inotify on Linux) detects local changes in real time

### The AeroCloud panel

The panel shows the last sync, what it did, and the conflicts and errors that wait for you. They stay in view after a restart. Its buttons:

- **Sync Now** runs every folder pair that is on, and names at the end the ones that failed.
- **Pause** and **Disable** act at once on a sync already running: its deletes are held back, the transfers in progress finish, and the status reads as stopping until then.
- **Resume** starts the background sync again.
- **Manage pairs** and **Add pair** keep more than one folder in sync, each pair with its own server and direction. A pair you add or turn on is synced at once. Turning a pair off and on again counts as a new setup, so the first sync after it deletes nothing.

The periodic full scan counts from the last one made, also across restarts, so it runs on a computer that is switched off every day.

### Files left for later

AeroCloud never guesses about these, and says how many there are and why, in the panel and in the activity log:

- symbolic links, and links to folders on the server, which it does not follow
- paths it could not read
- names the server holds more than once in the same folder, which Google Drive and MEGA allow

They stay as they are on both sides. A file you save while a sync is running is kept too, and the next sync decides about it: see [Files changed while a sync runs](/features/aerosync#files-changed-while-a-sync-runs).

### Several accounts on one computer

AeroCloud belongs to the AeroFTP account that set it up. While another account is in use it shows as paused, and nothing is synced. After the update to 4.3.0, sign in to the account that set it up and press **Resume** if it is paused.

## Setup Wizard

Since AeroFTP 4.2.4 the AeroCloud wizard syncs a local folder with a server you have already saved in My Servers (AeroFTP 4.2.3 and earlier used a four-step wizard with protocol selection and connection fields). It does not create connections: add and test the server first, then run the wizard. It has three steps.

### Step 1 - Choose Folder

- **Cloud name**, the name shown in the tab
- **Local folder**, the folder on this computer that AeroCloud keeps in sync

### Step 2 - Select Server

A searchable list of your saved profiles. Only profiles of an integration the wizard offers are listed (the table above plus Backblaze B2, ImageKit, Uploadcare and Cloudinary); the wizard says how many others it hid. If no saved profile can be used, it offers to open My Servers.

Under the list, choose the **remote folder**: a sub-folder (`cloud` by default) that mirrors the local one. Its base is the profile's starting folder, or, when the profile has an AeroCrypt overlay, the folder the overlay is bound to. AeroCloud creates the sub-folder if it does not exist, except on Uploadcare, which has no folders: clear the field there so AeroCloud syncs at the profile's base. When the chosen integration has a sync caveat, the wizard shows it here.

### Step 3 - Sync Settings

- **Sync on file change**, real-time sync from the filesystem watcher
- **Sync interval**, from 1 minute to 1440 minutes, or from 1 hour to 168 hours
- A **summary** of the profile, the local folder and the remote folder before you confirm

## Native OS File Manager Badges

AeroCloud provides native sync status badges in your operating system's file manager - the same green checkmarks and blue sync arrows you see with Dropbox or OneDrive.

### Badge States

| Badge | Meaning |
|-------|---------|
| **Green checkmark** | File is synced and up to date |
| **Blue arrows** | File is currently syncing |
| **Red X** | Sync error - check the sync log for details |

### Linux (Nautilus / Nemo)

AeroCloud installs a Python extension for Nautilus and one for Nemo, together with its own emblem icons. A Unix domain socket IPC server answers status queries, and the extension shows the matching emblem (`emblem-aerocloud-synced`, `emblem-aerocloud-syncing`, `emblem-aerocloud-error`, `emblem-aerocloud-ignored`, `emblem-aerocloud-conflict`, `emblem-aerocloud-new`).

### Windows Explorer Icons

Since AeroFTP 4.3.0, Explorer shows the state of an AeroCloud folder **only in the Microsoft Store version of AeroFTP**. Windows gives these icons to applications installed as a package, so the `.msi`, the setup `.exe` and the portable ZIP sync the same way but show no icons.

With the Store version:

- an **AeroCloud** entry appears in the navigation pane of Explorer
- each file is marked as in sync, pending, or left out of the sync
- files are always complete on your disk: AeroCloud does not keep online-only placeholders

Turn AeroCloud off before you uninstall the Store version: that removes the marks from the folder. The icons have not been tried on a Windows installation without OneDrive.

### macOS (FinderSync)

On macOS, badge overlays are provided through the FinderSync extension framework, displaying standard Finder badge icons for sync status.

## Cloud Features

### Sync Index Cache

AeroCloud keeps a local index of the files as they were at the last successful sync. This index is stored as compact JSON and enables:

- **Change detection** by comparing the index against the current local and remote state
- **Conflict detection** when a file changed on both sides since the last sync
- **Skipping** files that have not changed

### Cross-Provider Remote Search

Search across any connected provider using the `search()` method from the StorageProvider trait. Search is delegated to the provider's native API when available (Google Drive, Dropbox, OneDrive, Box) or falls back to recursive listing with client-side filtering.

### Storage Quota

The status bar displays remaining storage for the connected provider. Quota information is fetched via `get_storage_quota()` and shows used / total space with a usage percentage.

On a backend with no used-space API (FTP, S3, WebDAV), **Calculate used storage** in the status bar measures it by walking the files under the profile's initial path, or under the current folder when the profile has none, and a profile can run it on connect. While the scan runs, the storage chip shows the running figure and keeps the total it already knew. Clicking the chip runs the scan again on any backend, including one whose API reports the account total, and the figure is then the bytes found under that path over the whole account: when the initial path is a subfolder, the chip reads as less used space than the account holds. Point the profile's initial path at the account root for a scanned figure that matches the account.

### File Versions

Providers that support versioning (such as Google Drive, Dropbox, OneDrive, Box, Zoho WorkDrive, Koofr, Backblaze B2 and S3) expose version history through the StorageProvider trait:

- **List versions** - see all previous versions with timestamps and sizes
- **Download version** - retrieve a specific historical version
- **Restore version** - promote a previous version to current

### Share Links

Create shareable links for files and folders on supported providers. Options vary by provider but may include:

- Expiration date
- Password protection
- View-only or edit permissions

### WebDAV Locking

On WebDAV connections, the context menu of a remote file offers RFC 4918 locking with **Lock File** and **Unlock File**:

- **Exclusive locks** prevent concurrent edits
- **Lock tokens** are kept by the app and used for the unlock
- **Timeout** requested is one hour. The lock is not refreshed automatically

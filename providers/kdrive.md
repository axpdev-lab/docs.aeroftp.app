# kDrive

<ProviderPlanCard id="kdrive" />

AeroFTP connects to Infomaniak kDrive via the official API. kDrive is a Swiss cloud storage service by Infomaniak, offering 15 GB of free storage.

## Connection Settings

To connect AeroFTP to your kDrive account, you need to generate a Personal API Token.

**How to generate a kDrive API Token:**
1. Log in to your Infomaniak Manager at [manager.infomaniak.com](https://manager.infomaniak.com/).
2. Click on your **Profile icon** (or name badge) in the top-right corner.
3. Select **Manage my profile** (or My Account / Users and profile).
4. In the left menu, select **Developer** > **API Tokens**.
5. Click **Create a token**.
6. For **Application**, select *Default application*.
7. For **Scopes**, add `drive - Drive products`.
8. Set **Valid for** to *Unlimited*.
9. Click **Create the token** and copy the generated token into AeroFTP.

**Drive ID:**
A **Drive ID** is required, and it must be numeric: kDrive addresses every API call by drive, so there is no default to fall back to, and Connect stays disabled while the field is empty.

You do not have to go looking for it. With the API token filled in, click **Fetch** next to the field and AeroFTP lists the drives that token can reach, by name, so you pick one instead of copying a number out of a browser address bar. The button reads **Refresh** once a list has been fetched. Typing the ID by hand still works if you already know it.

> [!WARNING]
> **Read-only Root and Base Directories**
> Infomaniak kDrive has strict API restrictions on where files can be uploaded. You **cannot** upload files directly to the root directory (`/`), nor can you upload files directly into the base category folders (e.g., `/Common documents` or `/Private`). If you try, you will receive an error: *"Only directory can be created here"*.
> 
> **Solution:** You must first create a custom folder inside one of the base categories (e.g., `/Common documents/MyUploads`) and upload your files into that subfolder.

## Features

- **Drive Selection**: Choose the required numeric Drive ID, using Fetch to discover the drives the token can access. There is no implicit primary-drive fallback.
- **Cursor-Based Pagination**: Large directories are loaded efficiently using cursor pagination.
- **Trash Management**: Deleted files go to the kDrive trash and can be restored.
- **File Versioning**: kDrive retains previous versions of files. View and restore versions through AeroFTP.
- **Share Links**: Create shareable links for files and folders.
- **Storage Quota**: Used and total storage displayed in the status bar.

## Large Files

Since AeroFTP 4.2.9, a file up to 64 MiB is uploaded in one request, and a larger file goes through a kDrive upload session in chunks of 64 MiB, up to four chunks at a time. A very large file uses bigger chunks so that it fits in the 10,000 chunks one session can hold. In an upload session, each chunk is checked against the XXH3 hash kDrive reports, and a chunk kDrive acknowledges without a readable hash or with a different one fails the upload. The finished file is then compared with the hash kDrive reports for it, with two exceptions where the upload completes without that comparison: kDrive gives no hash AeroFTP can read, or it gives a plain hash for a file sent in more than one chunk. A file sent in one request is not hash-checked.

When the finished file does not match, the upload fails and the message says what happened to the file: it was moved to the kDrive trash together with its earlier versions; it was left in place, because the trash request was refused or because the hash was read after the session closed; or the move could not be confirmed. Follow that message, and check the destination folder and the kDrive trash before you upload again.

## rclone Import and Export

Since AeroFTP 4.2.9, kDrive profiles can be exported to and imported from `rclone.conf` with rclone's `kdrive` backend. Use rclone 1.76.0 or newer. The remote carries the numeric Drive ID and the API token as a static Bearer token: a kDrive remote whose token has a refresh token or an expiry is refused on import, and so is one without `root_folder_id = 1` (rclone's default, the Private folder, is not the drive root AeroFTP opens), and a profile without a numeric Drive ID or a usable API token is skipped on export with the reason. See [rclone Bridge](/features/rclone).

## Tips

- kDrive provides 15 GB free, which is generous among European cloud providers.
- Infomaniak is based in Switzerland, offering strong privacy protections under Swiss law.
- kDrive integrates with Infomaniak's broader ecosystem (email, web hosting, Swiss Transfer).
- For AeroSync, kDrive provides reliable modification timestamps for change detection.

# Dropbox

<ProviderPlanCard id="dropbox" />

AeroFTP connects to Dropbox via the official Dropbox API v2 with OAuth2 PKCE authentication. Full file management, trash, and versioning support.

## Connection Settings

Authentication is handled via OAuth2 PKCE with your own Dropbox app:

1. Enter the **Client ID** and **Client Secret** (app key and app secret) of your app and click **Sign in with Dropbox**.
2. A browser window opens to Dropbox's authorization page.
3. Sign in and approve AeroFTP's access.
4. The authorization is completed automatically.

OAuth tokens are stored encrypted in the Universal Credential Vault. The app credentials can also be entered in Settings > Cloud Providers.

## Features

- **Trash Management**: Deleted files are moved to Dropbox's trash. The Trash Manager dialog lets you browse and restore trashed items. Permanent delete is available on Dropbox Business accounts only.
- **File Versioning**: Dropbox retains previous versions of files. Access version history through the context menu.
- **File Sharing**: Create shared links for files and folders.
- **Storage Quota**: Used and total storage shown in the status bar.
- **Streaming Uploads**: Files are uploaded using chunked streaming, preventing out-of-memory issues on large files.

## Tips

- Dropbox's free tier (Basic) provides 2 GB of storage.
- AeroSync compares size and modification time on Dropbox. Dropbox's content hash is its own format and is not compared with the local file. Files that changed but kept the same size and time can therefore look identical. See [Comparison and fallback](/protocols/checksums#comparison-and-fallback).
- If you encounter rate limiting (HTTP 429), AeroFTP retries automatically with exponential backoff.

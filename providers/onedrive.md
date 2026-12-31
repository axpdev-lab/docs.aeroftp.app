# OneDrive

<ProviderPlanCard id="onedrive" />

AeroFTP connects to Microsoft OneDrive via the Microsoft Graph API with OAuth2 authentication. Supports personal OneDrive and OneDrive for Business.

## Connection Settings

Authentication is handled via OAuth2:

1. Enter the **Client ID** and **Client Secret** of your own Microsoft Entra ID (Azure AD) app and click **Sign in with OneDrive**.
2. A browser window opens to Microsoft's login page.
3. Sign in with your Microsoft account and approve access.
4. Authorization completes automatically.

OAuth tokens are stored encrypted in the Universal Credential Vault. The app credentials can also be entered in Settings > Cloud Providers.

## Features

- **Trash Management**: Deleted files go to the OneDrive recycle bin. The Trash Manager dialog lets you list, restore, and permanently delete items.
- **Resumable Uploads**: Files larger than 4 MB are automatically uploaded using Microsoft's resumable upload sessions, which survive network interruptions.
- **File Versioning**: OneDrive retains version history for files. Browse and restore previous versions.
- **Shared Links**: Create shareable links with configurable permissions.
- **Storage Quota**: Used and total storage displayed in the status bar.

## Tips

- OneDrive provides 5 GB free with a Microsoft account, or 1 TB with Microsoft 365.
- OneDrive for Business may have different API permissions. If you encounter "Access Denied" errors, your organization's admin may need to approve the app.
- AeroSync compares size and modification time on OneDrive. OneDrive's file hashes (QuickXorHash, and SHA-1 where available) are not compared with the local file. Files that changed but kept the same size and time can therefore look identical. See [Comparison and fallback](/protocols/checksums#comparison-and-fallback).
- Large file uploads (>4 MB) use the upload session API automatically -- no configuration needed.

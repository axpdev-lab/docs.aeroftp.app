# pCloud

<ProviderPlanCard id="pcloud" />

AeroFTP connects to pCloud via their native API with OAuth2 authentication. pCloud offers 10 GB of free storage with US and EU data center options.

## Connection Settings

Authentication is handled via OAuth2:

1. Enter the **Client ID** and **Client Secret** of your own pCloud OAuth app (see below) and click **Sign in with pCloud Drive**.
2. A browser window opens to pCloud's authorization page.
3. Sign in and approve access.
4. Authorization completes automatically.

OAuth tokens are stored encrypted in the Universal Credential Vault.

## Requesting a pCloud OAuth app

AeroFTP uses credentials from your own pCloud OAuth app. pCloud currently limits self-service app creation, so the developer portal may ask you to contact support instead of creating the app immediately.

1. Sign in to the [pCloud My Apps](https://docs.pcloud.com/my_apps/) page.
2. Select **New app** and follow the portal prompts. If pCloud reports that app creation is temporarily unavailable, contact pCloud support from your account and request an OAuth app for use with AeroFTP.
3. After pCloud creates or approves the app, open it in **My Apps** and copy its **Client ID** and **Client secret**. Keep the secret private.
4. In AeroFTP, open **Quick Connect**, select **pCloud**, and paste those values into **Client ID** and **Client Secret**.
5. Click **Sign in with pCloud Drive**, then approve access in the browser window.

The **Manage credentials** link in pCloud Quick Connect opens **My Apps** for existing apps. It does not guarantee that self-service creation is currently available.

For details about the authorization flow, see pCloud's [OAuth 2.0 documentation](https://docs.pcloud.com/methods/oauth_2.0/).

## Data Center Regions

When creating a pCloud account, you choose a data center region:

| Region | API Endpoint | Notes |
|--------|-------------|-------|
| **United States** | `api.pcloud.com` | Default |
| **European Union** | `eapi.pcloud.com` | GDPR-compliant |

AeroFTP auto-detects your data center based on the OAuth response. If detection fails, you can set the region manually. Since AeroFTP 4.3.0 two accounts in different regions work side by side.

Over WebDAV, pCloud can ask you to approve a new sign-in by email. While AeroFTP is still connecting it says so: open the message and approve it.

## Features

- **Trash**: Deleted files go to pCloud's trash. pCloud does not let an OAuth sign-in list, restore or empty it, so use the Trash on pcloud.com.
- **File Versioning**: pCloud retains up to 15 days of version history (30 days on Premium). AeroFTP does not list or restore those versions: use pcloud.com.
- **Shared Links**: Create download links for files and folders.
- **Storage Quota**: Used and total storage displayed in the status bar.
- **Streaming Transfers**: Large files are uploaded and downloaded with streaming I/O.

## Tips

- pCloud's 10 GB free tier does not expire, unlike some competitors.
- pCloud also offers lifetime plans (one-time payment) -- a unique offering among cloud providers.
- AeroSync compares size and modification time on pCloud. The hashes it reports are not compared with the local file. Files that changed but kept the same size and time can therefore look identical. See [Comparison and fallback](/protocols/checksums#comparison-and-fallback).
- If your account is on the EU server, ensure you selected the EU region during pCloud account creation. You cannot migrate between regions.

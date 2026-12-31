# Zoho WorkDrive

<ProviderPlanCard id="zoho" />

AeroFTP connects to Zoho WorkDrive via the official API with OAuth2 authentication. Zoho WorkDrive is a team-oriented cloud storage service with file versioning and 8 regional data centers.

## Connection Settings

Authentication is handled via OAuth2:

1. Enter the **Client ID** and **Client Secret** of your own Zoho app and click **Sign in with Zoho WorkDrive**.
2. A browser window opens to Zoho's consent screen.
3. Sign in and grant access.
4. AeroFTP detects your team ID automatically.

The credentials can also be entered in Settings > Cloud Providers.

### Regional Endpoints

Zoho operates in 8 regions. Pick the region of your account in the connection form (US is the default):

| Region | Domain |
|--------|--------|
| US | `zohoapis.com` |
| EU | `zohoapis.eu` |
| India | `zohoapis.in` |
| Australia | `zohoapis.com.au` |
| Japan | `zohoapis.jp` |
| UK | `zohoapis.uk` |
| Canada | `zohoapis.ca` |
| Saudi Arabia | `zohoapis.sa` |

## Features

- **File Versioning**: View the version history of files, download specific versions, and restore (promote) a previous version to current.
- **Trash Management**: Deleted files go to the WorkDrive trash. The Trash Manager lets you restore or permanently delete items.
- **Share Links**: Create shareable links with configurable access levels.
- **Storage Quota**: Storage usage displayed in the status bar. When Zoho gives no limit, the total is shown as unknown.

## Tips

- Zoho WorkDrive's individual free plan starts with 5 GB. Paid team plans and trials use separate team storage pools.
- If you need to switch regions, you must create a new Zoho account in the target region -- migration is not supported.
- For AeroSync, Zoho provides modification timestamps that enable reliable change detection with the **overwrite if newer** strategy.

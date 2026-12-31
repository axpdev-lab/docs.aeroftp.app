# Koofr

<ProviderPlanCard id="koofr" />

AeroFTP connects to Koofr via the official API with an app password. Koofr is an EU-based cloud storage service (Slovenia) providing 10 GB of free storage.

## Connection Settings

Authentication uses your Koofr email and an app password:

1. On app.koofr.net, open **Preferences > Password > App Passwords** and generate an app password.
2. In AeroFTP, select Koofr and enter your **Email** and the **App Password**.
3. Click **Connect**.

The app password is stored encrypted in the Universal Credential Vault.

## Features

- **Trash Management**: Deleted files go to Koofr's trash. The Trash Manager lets you browse, restore, and empty the trash.
- **Share Links**: Create shareable download links for files and folders.
- **Storage Quota**: Used and total storage displayed in the status bar.
- **Multi-Provider Hub**: Koofr can aggregate storage from Google Drive, Dropbox, OneDrive, and Amazon S3 into a single view (configured on Koofr's web interface).

## Benchmark and cleanup notes

The native Koofr API and Koofr WebDAV are separate connection methods. Compare benchmark rows with the same method. The community benchmark uses `.dat` payloads and checks its scratch root after cancellation because an in-flight upload can complete late. Read reported cleanup notes before assuming every temporary or trash item was removed. See [Community Benchmark](/test-reports/community-benchmark/).

## Tips

- Koofr's 10 GB free tier is lifetime -- no expiration, no forced upgrades.
- Koofr is based in Slovenia (EU) and complies with GDPR.
- Koofr supports connecting external cloud accounts (Google Drive, Dropbox, OneDrive) as sub-mounts -- this is configured on Koofr's website, not through AeroFTP.
- For AeroSync, Koofr provides reliable modification timestamps for change detection.
- Koofr offers a unique "Vault" feature on their end (client-side encryption of a subfolder). This is separate from AeroFTP's AeroVault.

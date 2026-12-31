# Internxt Drive

<ProviderPlanCard id="internxt" />

AeroFTP connects to Internxt Drive, an end-to-end encrypted cloud storage service with a zero-knowledge architecture. Internxt provides 1 GB of free storage.

## Connection Settings

Authentication uses your Internxt account:

1. Select Internxt and enter your account email and password.
2. If two-factor authentication is on, enter the 6-digit code. It is not saved.
3. Click **Connect**.

The password is stored encrypted in the Universal Credential Vault.

## Features

- **End-to-End Encryption**: All files are encrypted client-side before upload. Internxt uses AES-256 with a zero-knowledge design -- the service cannot access your data.
- **Full File Operations**: Upload, download, rename, move, and delete files and folders.
- **Privacy-First**: Internxt is headquartered in the EU (Spain) and complies with GDPR. No tracking, no data mining.

## Limitations

- **Files stored in several parts cannot be downloaded.** AeroFTP 4.3.0 stops with the reason and leaves the local file as it was. Earlier versions saved only the first part and reported the download as done: if you downloaded large files from Internxt with one of them, compare their size with the one on Internxt.

## Tips

- Internxt's 1 GB free tier includes full E2E encryption at no additional cost.
- File contents are encrypted on your computer. File names are sent to Internxt as plain names, not encrypted by AeroFTP.
- Internxt does not currently expose a trash or file versioning API. Deletions through AeroFTP are permanent.
- For AeroSync, use the **size** compare mode. Encrypted modification times may not match local timestamps.
- Internxt is a good choice if privacy and EU data residency are priorities.

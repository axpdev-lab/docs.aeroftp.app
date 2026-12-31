# 4shared

<ProviderPlanCard id="4shared" />

AeroFTP connects to 4shared using their native REST API with OAuth 1.0 (HMAC-SHA1) authentication. 4shared provides 15 GB of free storage.

## Connection Settings

Authentication uses OAuth 1.0 with a three-step token flow:

1. Enter the **Consumer Key** and **Consumer Secret** of your own 4shared developer app and click **Sign in with 4shared**.
2. A browser window opens to 4shared's authorization page.
3. Approve the access request.
4. The OAuth tokens are exchanged and stored automatically.

To sign in with your 4shared email and password instead, use the **4shared (WebDAV)** preset.

## Features

- **OAuth 1.0 Signing**: All API requests are signed with HMAC-SHA1 per RFC 5849. The signing module (`oauth1.rs`) is reusable across providers.
- **ID-Based File System**: 4shared uses numeric IDs for files and folders rather than paths. AeroFTP maintains a folder/file cache for path resolution.
- **No share links**: AeroFTP does not create 4shared share links. Use the 4shared website.
- **Per-Entry Parsing**: Directory listings use fault-tolerant JSON parsing -- a malformed entry is skipped rather than failing the entire listing.

## Tips

- 4shared's free tier provides 15 GB but has bandwidth limits on downloads.
- The API returns file and folder IDs as either strings or integers depending on the endpoint. AeroFTP handles this with a custom `string_or_i64` deserializer.
- 4shared does not provide a trash/recycle bin through the API. Deletions are permanent.
- Relative paths in file operations are resolved against the current directory automatically.

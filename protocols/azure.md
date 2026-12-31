# Azure Blob Storage

> Azure Blob Storage is an HTTP API for blobs inside containers on a storage account. Microsoft announced Windows Azure storage in October 2008, and the service became generally available in February 2010.
>
> The client signs each request with the account's shared key (HMAC), or presents a Shared Access Signature that already carries the permission and the expiry. AeroFTP's connection form asks for the account name and the access key. A saved profile may also carry `sasToken`. When that value is set, each request appends the token to the URL and does not send the Shared Key header. Building the profile still requires an access key. Listings page with `NextMarker`.

Azure Blob is the enterprise object store on Microsoft Azure. AeroFTP connects with the account key.

## Connection Settings

| Field | Value | Notes |
|-------|-------|-------|
| Account Name | Your storage account name | e.g. `mystorageaccount` |
| Access Key | Primary or secondary access key | From Azure Portal > Storage Account > Access Keys. Required when the profile is built, including when a SAS token is also set |
| SAS token | Optional profile option `sasToken` | The token string from Azure, without a leading `?`. When set, AeroFTP appends it to each request URL and skips Shared Key signing |
| Container | Target container name | Must already exist |

## Features

- **Container Operations**: Browse, upload, download, rename, and delete blobs within a container.
- **XML Parsing**: Directory listings are parsed using `quick-xml` (event-based parser) for reliable handling of Azure's XML responses.
- **Pagination**: `NextMarker`-based pagination handles containers with large numbers of blobs.
- **Soft-deleted blobs**: With soft delete enabled on the storage account, the trash view lists deleted blobs and restores them. AeroFTP does not list blob versions.
- **Server-side copy**: Copies and renames stay on Azure. A rename is a copy followed by a delete.
- **Large files**: Uploads above 100 MiB go up in blocks. Interrupted downloads can continue.
- **SAS links**: Share a single blob with a read-only Shared Access Signature URL. It expires after 7 days unless you choose another duration.
- **Server-Side Encryption**: Azure encrypts all blobs at rest by default (SSE with Microsoft-managed keys).

## Tips

- Azure Blob Storage is pay-as-you-go with no free tier beyond the initial Azure credits ($200 for 30 days).
- For the best performance, choose a storage account in a region close to your location.
- If you get `AuthenticationFailed` errors, verify that the access key has not been rotated. Azure allows two keys for zero-downtime rotation.
- Azure Blob does not have a native trash/recycle bin. Deleted blobs are gone unless soft delete is enabled on the storage account. In that case AeroFTP can restore them until the retention period ends.
- Azure does not report an account limit. Type the total in the profile to see how full it is.
- For AeroSync, use **size + modification time** compare mode. AeroFTP offers no server-side checksum on Azure: the service keeps a `Content-MD5` only for blobs whose uploader sent one.

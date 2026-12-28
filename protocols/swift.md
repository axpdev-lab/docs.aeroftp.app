---
title: OpenStack Swift
description: OpenStack Swift in AeroFTP, the object-storage API from Rackspace and the OpenStack project.
---

# OpenStack Swift

> Swift is the object-storage API in OpenStack: an HTTP API for objects stored in containers. An account holds containers, and a container holds objects. The service came from Rackspace Cloud Files. Rackspace released it with NASA as one of the two original OpenStack projects, at OpenStack Austin in October 2010. AeroFTP speaks it as its own transport, next to S3 and Azure Blob. The usual preset is [Blomp](/providers/blomp).
>
> The client authenticates to Keystone, or to the older TempAuth, and receives a storage URL plus a token. Listing, upload, and download are ordinary HTTP calls to that URL. If the login used HTTPS, a catalog entry that points the storage host at plain HTTP is refused, because that URL would carry the account token. A profile that is not Blomp can accept that plain HTTP storage URL only when `allow_cleartext_storage_endpoint` is set. That choice sends the account token and the file bytes unencrypted. Blomp's preset is the declared exception to that rule, since v4.1.8.
>
> **Warning:** Blomp publishes object storage at `http://swiftproxy.acs.ai.net:8080`. That host offers no TLS. The account token and the file bytes cross the network unencrypted. Use the preset only if you accept that.

Swift is not S3. A service that also offers an S3 gateway is still configured as [S3](/protocols/s3) when you use that gateway, and as Swift when you use this API.

AeroFTP does not ask the server for a content checksum over Swift. The [checksum table](/protocols/checksums) leaves that row empty on purpose.

## Connect to OpenStack Swift

Since AeroFTP 4.2.9, **OpenStack Swift** has its own card in **Add Service**, next to Blomp. The card opens the Swift form without a preset, for a private or self-hosted OpenStack:

1. Open **Add Service** and select **OpenStack Swift**.
1. Enter the Swift user name in **Email Account** and its password or key in **Password**.
1. Open **Optional Settings**, select **Edit** and then **Edit anyway**, and enter the **Keystone auth URL** of your deployment. The form starts empty here: the credentials are never sent to Blomp by default.
1. If your deployment serves object storage over plain HTTP, tick the box that accepts it for this profile. The box sets `allow_cleartext_storage_endpoint` for this profile and lets the plain-HTTP storage URL through even when the login used HTTPS; without it, that URL is refused. The access token and every file then cross the network unencrypted.
1. Connect and save the profile.

| Field | Value | Notes |
| ----- | ----- | ----- |
| Email Account | Your Swift user name | Sent as the Keystone user name or the TempAuth `X-Auth-User` |
| Password | Your password or key | Sent as the Keystone password or the TempAuth `X-Auth-Key` |
| Keystone auth URL | The root of your auth service | Required for this card; Blomp's preset fills it in |
| Plain HTTP object storage | Off | Shown only when the auth URL is not Blomp's |

AeroFTP reads the root of the auth URL to pick the sign-in flow. A root that names a Keystone version, or that cannot be read, starts with **Keystone v2** (`POST /v2.0/tokens`, with the tenant name `storage`); any other root starts with **TempAuth v1** (`GET /auth/v1.0`). If the first flow fails, the other is tried before an error is shown. Keystone v3 is not supported. The container is found from the account: AeroFTP uses the first container the account listing returns, and there is no setting to choose another, so an account with several containers opens only that one. When the account listing is refused or empty, as on Blomp, AeroFTP uses the container named after the user.

## Storage Figures

Since AeroFTP 4.3.0 the total comes from the quota the server declares, first the one of the container and then the one of the account. Without either, the total is shown as unknown instead of an invented limit. On a server other than Blomp you can type the total in the profile. Blomp keeps its 40 GB.

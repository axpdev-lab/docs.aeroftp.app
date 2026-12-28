---
title: Integrations
description: Provider-specific setup guides with endpoints, credentials, ports, and step-by-step instructions for all supported cloud storage and developer services.
---

# Integrations

AeroFTP connects through **89 connection methods** across **72 providers**: cloud storage, developer platforms, and self-hosted services. Add Services shows 98 tiles. Each guide covers provider-specific setup with exact endpoints, credential paths, and recommended defaults. The split is on the [protocol overview](/protocols/overview).

For protocol-level technical reference, see [Technical Reference](/protocols/overview).

Each provider guide now starts with a **Plan snapshot** that separates storage quota from traffic, operations, trial windows, and pay-as-you-go triggers:

| Badge | Meaning |
| --- | --- |
| `FREE` | A usable no-cost plan or monthly free allowance exists. |
| `TRIAL` | No-cost use is time-limited or credit-limited. |
| `PAY` | **No free tier: the provider is paid only.** Nearly every provider sells paid plans, so this badge is only used where there is no no-cost option at all; it never appears next to `FREE`. |
| `CARD` | The free tier or trial normally requires billing/payment setup. |
| `SELF-HOST` / `BYO` / `LOCAL` | Capacity depends on your own server, external provider, or local bridge. |

## Pricing Snapshot

<ProviderPlanTable />

### Best Fit Tags

- **Zero egress**: Cloudflare R2, Backblaze B2 (especially behind CDN), Wasabi.
- **Privacy / E2EE**: MEGA, Filen, Internxt, pCloud, Drime, Koofr Vault.
- **Lowest-cost S3**: IDrive e2, Backblaze B2, Cloudflare R2.
- **Lifetime plans**: pCloud, Internxt, Koofr (promo-dependent), Filen.
- **Referral / achievement boosts**: MEGA, FileLu, pCloud.

### Family Notes

- **S3-compatible presets**: if a provider is not broken out separately in the AeroCloud wizard, it still inherits the same sync behavior as the S3 family.
- **WebDAV presets**: hosted Nextcloud variants and similar providers inherit the same sync behavior as the WebDAV family unless their guide documents a provider-specific exception.
- **API / OAuth providers**: these are the ones where pricing and sync behavior diverge more often, so their rows are intentionally kept separate.

## Cloud Storage (OAuth & API)

| | Provider | Type | Guide |
| --- | --- | --- | --- |
| <img src="/icons/providers/Google_Drive.png" width="20" /> | Google Drive | OAuth | [Setup guide](/providers/google-drive) |
| <img src="/icons/providers/onedrive.png" width="20" /> | OneDrive | OAuth | [Setup guide](/providers/onedrive) |
| <img src="/icons/providers/dropbox.png" width="20" /> | Dropbox | OAuth | [Setup guide](/providers/dropbox) |
| <img src="/icons/providers/mega.png" width="20" /> | MEGA | E2E | [Setup guide](/providers/mega) |
| <img src="/icons/providers/protondrive.png" width="20" /> | Proton Drive | API / CLI | [Setup guide](/providers/proton-drive) |
| <img src="/icons/providers/box.png" width="20" /> | Box | OAuth | [Setup guide](/providers/box) |
| <img src="/icons/providers/pcloud.png" width="20" /> | pCloud Drive | OAuth | [Setup guide](/providers/pcloud) |
| <img src="/icons/providers/filen.png" width="20" /> | Filen | E2E | [Setup guide](/providers/filen) |
| <img src="/icons/providers/internxt.png" width="20" /> | Internxt | E2E | [Setup guide](/providers/internxt) |
| <img src="/icons/providers/ZohoWorkDrive.png" width="20" /> | Zoho WorkDrive | OAuth | [Setup guide](/providers/zoho) |
| <img src="/icons/providers/Koofr.png" width="20" /> | Koofr | API | [Setup guide](/providers/koofr) |
| <img src="/icons/providers/kdrive.png" width="20" /> | kDrive | API | [Setup guide](/providers/kdrive) |
| <img src="/icons/providers/jottacloud.png" width="20" /> | Jottacloud | API | [Setup guide](/providers/jottacloud) |
| <img src="/icons/providers/twake.png" width="20" /> | Twake Drive | OAuth | [Setup guide](/providers/twake) |
| <img src="/icons/providers/drime.png" width="20" /> | Drime | API | [Setup guide](/providers/drime) |
| <img src="/icons/providers/filelu.png" width="20" /> | FileLu | API | [Setup guide](/providers/filelu) |
| <img src="/icons/providers/opendrive.png" width="20" /> | OpenDrive | API | [Setup guide](/providers/opendrive) |
| <img class="logo-on-dark" src="/icons/providers/dosya-dark.png" width="20" /><img class="logo-on-light" src="/icons/providers/dosya.png" width="20" /> | Dosya | API | [Setup guide](/providers/dosya) |
| <img src="/icons/providers/YandexDisk.png" width="20" /> | Yandex Disk | OAuth | [Setup guide](/providers/yandex) |
| <img src="/icons/providers/4shared.png" width="20" /> | 4shared | OAuth | [Setup guide](/providers/4shared) |
| <img src="/icons/providers/backblaze.png" width="20" /> | Backblaze B2 (native) | API | [Setup guide](/providers/backblaze-b2) |

## S3-Compatible Object Storage

| | Provider | Notes | Guide |
| --- | --- | --- | --- |
| <img src="/icons/providers/Amazon_Web_Services.png" width="20" /> | AWS S3 | The original S3 implementation | [Setup guide](/providers/aws-s3) |
| <img src="/icons/providers/googlecloud.png" width="20" /> | Google Cloud Storage | HMAC interop, multi-region | [Setup guide](/providers/google-cloud-storage) |
| <img src="/icons/providers/wasabi.png" width="20" /> | Wasabi | No egress fees | [Setup guide](/providers/wasabi) |
| <img src="/icons/providers/cloudfare.png" width="20" /> | Cloudflare R2 | Zero egress fees | [Setup guide](/providers/cloudflare-r2) |
| <img src="/icons/providers/digitalocean.png" width="20" /> | DigitalOcean Spaces | Region-based endpoints | [Setup guide](/providers/digitalocean-spaces) |
| <img src="/icons/providers/tencent.png" width="20" /> | Tencent COS | APPID-style bucket naming | [Setup guide](/providers/tencent-cloud-cos) |
| <img src="/icons/providers/alibabacloud.png" width="20" /> | Alibaba OSS | China & global regions | [Setup guide](/providers/alibaba-cloud-oss) |
| <img src="/icons/providers/oracle_cloud.png" width="20" /> | Oracle Cloud | Namespace-based endpoints | [Setup guide](/providers/oracle-cloud) |
| <img src="/icons/providers/storj.png" width="20" /> | Storj | Decentralized S3 gateways | [Setup guide](/providers/storj) |
| <img src="/icons/providers/idrive_e2.png" width="20" /> | IDrive e2 | Low-cost hot object storage | [Setup guide](/providers/idrive-e2) |
| <img src="/icons/providers/filebase.png" width="20" /> | Filebase | S3-compatible storage with a fixed endpoint | [Setup guide](/providers/filebase) |
| <img src="/icons/providers/ibm-cloud.png" width="20" /> | IBM Cloud Object Storage | Regional, cross-region and single data center endpoints | [Setup guide](/providers/ibm-cloud-object-storage) |
| <img src="/icons/providers/minio.png" width="20" /> | MinIO | Self-hosted S3 | [Setup guide](/providers/minio) |
| <img src="/icons/providers/yandexcloud.png" width="20" /> | Yandex Object Storage | S3-compatible, Russia | [Setup guide](/providers/yandex-object-storage) |
| <img src="/icons/providers/mega.png" width="20" /> | MEGA S4 | MEGA's S3-compatible object storage | [Setup guide](/providers/mega-s4) |
| <img src="/icons/providers/filelu.png" width="20" /> | FileLu S3 | FileLu via S3 endpoint | [Setup guide](/providers/filelu) |
| <img src="/icons/providers/quotaless.png" width="20" /> | Quotaless S3 | Quotaless via S3 endpoint | [Setup guide](/providers/quotaless) |
| <img src="/icons/providers/s3drive.png" width="20" /> | S3Drive | Storj-backed S3 front-end | [Setup guide](/providers/s3drive) |
| <img src="/icons/providers/tigris.png" width="20" /> | Tigris | Globally distributed S3 with a fixed endpoint | [Setup guide](/providers/tigris) |
| <img src="/icons/providers/coritan.png" width="20" /> | Coritan Object Storage | 10 GB free with no card, six regions, path-style on port 7337 | [Setup guide](/providers/coritan) |
| <img src="/icons/providers/fastly.png" width="20" /> | Fastly Object Storage | Regional endpoints, 5 GB free allowance | [Setup guide](/providers/fastly-object-storage) |
| <img src="/icons/providers/neon.png" width="20" /> | Neon Object Storage | Per-branch endpoints, 5 GB free per project | [Setup guide](/providers/neon) |
| <img class="logo-on-dark" src="/icons/providers/dosya-dark.png" width="20" /><img class="logo-on-light" src="/icons/providers/dosya.png" width="20" /> | Dosya (S3) | 5 GB free with no card, workspaces as buckets | [Setup guide](/providers/dosya) |
| <img src="/icons/providers/strg.png" width="20" /> | STRG | 10 GB free, card required, Amsterdam and Virginia | [Setup guide](/providers/strg) |
| <img class="logo-on-dark" src="/icons/providers/telnyx-dark.png" width="20" /><img class="logo-on-light" src="/icons/providers/telnyx.png" width="20" /> | Telnyx Cloud Storage | 10 GB free in the US regions, signs in with the Telnyx API key | [Setup guide](/providers/telnyx) |
| <img src="/icons/providers/edge-storage.png" width="20" /> | Edge Storage | One endpoint, 5 GB free, card required | [Setup guide](/providers/edge-storage) |
| <img src="/icons/providers/altare.png" width="20" /> | Altare U3 | 10 GB free with no card, free egress | [Setup guide](/providers/altare) |
| <img class="logo-on-dark" src="/icons/providers/scaleway-dark.png" width="20" /><img class="logo-on-light" src="/icons/providers/scaleway.png" width="20" /> | Scaleway Object Storage | Four EU regions, 90-day trial | [Setup guide](/providers/scaleway) |

## Other Object Storage

These services store objects too, but through their own APIs, not S3.

| | Provider | Notes | Guide |
| --- | --- | --- | --- |
| <img src="/icons/providers/azure.png" width="20" /> | Azure Blob | Microsoft cloud, HMAC SAS tokens | [Azure reference](/protocols/azure) |
| <img src="/icons/providers/openstack-swift.svg" width="20" /> | OpenStack Swift | Keystone or TempAuth sign-in, its own card in Add Service | [Swift reference](/protocols/swift) |
| <img src="/icons/providers/blomp.png" width="20" /> | Blomp | OpenStack Swift, 40 GB free | [Setup guide](/providers/blomp) |

## WebDAV (Nextcloud-as-a-Service & friends)

| | Provider | Notes | Guide |
| --- | --- | --- | --- |
| <img src="/icons/providers/webdav.png" width="20" /> | WebDAV Server | Any WebDAV-compatible server | [WebDAV reference](/protocols/webdav) |
| <img src="/icons/providers/nextcloud.png" width="20" /> | Nextcloud | Self-hosted, OCS API | [Setup guide](/providers/nextcloud) |
| <img src="/icons/providers/felicloud.png" width="20" /> | Felicloud | Hosted Nextcloud, EU/GDPR | [Setup guide](/providers/felicloud) |
| <img src="/icons/providers/tabdigital.png" width="20" /> | TAB.DIGITAL | Hosted Nextcloud-as-a-Service, EU/GDPR | [Setup guide](/providers/tabdigital) |
| <img src="/icons/providers/murena.png" width="20" /> | Murena Workspace | Nextcloud-based, hosted in the EU, 1 GB free | [Setup guide](/providers/murena) |
| <img src="/icons/providers/cloudme.png" width="20" /> | CloudMe | Swedish cloud | [Setup guide](/providers/cloudme) |
| <img src="/icons/providers/infiniCloud.png" width="20" /> | InfiniCLOUD | Japanese cloud | [Setup guide](/providers/infinicloud) |
| <img src="/icons/providers/jianguoyun.png" width="20" /> | Jianguoyun | Chinese cloud | [Setup guide](/providers/jianguoyun) |
| <img src="/icons/providers/seafile.png" width="20" /> | Seafile | Open-source, self-hosted or hosted | [Setup guide](/providers/seafile) |
| <img src="/icons/providers/drivehq.png" width="20" /> | DriveHQ | Enterprise file sharing | [Setup guide](/providers/drivehq) |
| <img src="/icons/providers/mailru-cloud.png" width="20" /> | Mail.ru Cloud | Russian cloud, app password | [Setup guide](/providers/mailru-cloud) |
| <img src="/icons/providers/Koofr.png" width="20" /> | Koofr (WebDAV) | EU-based | [Setup guide](/providers/koofr) |
| <img src="/icons/providers/quotaless.png" width="20" /> | Quotaless | ownCloud-based WebDAV | [Setup guide](/providers/quotaless) |
| <img src="/icons/providers/filelu.png" width="20" /> | FileLu WebDAV | FileLu via WebDAV | [Setup guide](/providers/filelu) |
| <img src="/icons/providers/puter.png" width="20" /> | Puter | Username and API token, 200 MB free | [Setup guide](/providers/puter) |
| <img src="/icons/providers/lifetimecloud.png" width="20" /> | LifetimeCloud | Username and WebDAV token, 1 GB free | [Setup guide](/providers/lifetimecloud) |
| <img class="logo-on-dark" src="/icons/providers/dosya-dark.png" width="20" /><img class="logo-on-light" src="/icons/providers/dosya.png" width="20" /> | Dosya (WebDAV) | Email and API key, 5 GB free | [Setup guide](/providers/dosya) |
| <img src="/icons/providers/gmx.png" width="20" /> | GMX | App password, 2 GB free | [Setup guide](/providers/gmx) |
| <img src="/icons/providers/mailcom.png" width="20" /> | mail.com | App password, 2 GB free | [Setup guide](/providers/mailcom) |

## SFTP Presets

| | Provider | Notes | Guide |
| --- | --- | --- | --- |
| <img src="/icons/providers/hetzner.png" width="20" /> | Hetzner Storage Box | Backup storage, port 23 | [Setup guide](/providers/hetzner-storage-box) |
| <img class="logo-on-dark" src="/icons/providers/dosya-dark.png" width="20" /><img class="logo-on-light" src="/icons/providers/dosya.png" width="20" /> | Dosya (SFTP) | Email and API key, port 2222 | [Setup guide](/providers/dosya) |

## Local Bridges

These presets connect AeroFTP to a desktop daemon running on the same machine. They are perfect for piggybacking on an existing authenticated session without re-authenticating from AeroFTP.

| | Preset | Bridge | Guide |
| --- | --- | --- | --- |
| <img src="/icons/providers/filen.png" width="20" /> | Filen Desktop (local WebDAV) | `local.webdav.filen.io:1900` | [Setup guide](/providers/filen-desktop) |
| <img src="/icons/providers/filen.png" width="20" /> | Filen Desktop (local S3) | `local.s3.filen.io:1700` | [Setup guide](/providers/filen-desktop) |
| <img src="/icons/providers/mega.png" width="20" /> | MEGAcmd (local WebDAV) | `127.0.0.1:4443` | [Setup guide](/providers/megacmd) |

## Developer Forges

| | Provider | Notes | Guide |
| --- | --- | --- | --- |
| <img src="/icons/providers/github.png" width="20" /> | GitHub | Repository file system (OAuth, PAT, App .pem) | [Setup guide](/providers/github) |
| <img src="/icons/providers/gitlab.png" width="20" /> | GitLab | Repository browser (REST API v4) | [Setup guide](/providers/gitlab) |
| <img src="/icons/providers/sourceforge.png" width="20" /> | SourceForge | Project file releases (SFTP) | [Setup guide](/providers/sourceforge) |

## Photo & Media

| | Provider | Notes | Guide |
| --- | --- | --- | --- |
| <img src="/icons/providers/immich.png" width="20" /> | Immich | Self-hosted photo management (open source) | [Setup guide](/providers/immich) |
| <img src="/icons/providers/pixelunion.png" width="20" /> | PixelUnion | EU-hosted Immich | [Setup guide](/providers/pixelunion) |
| <img src="/icons/providers/imagekit.png" width="20" /> | ImageKit | Media CDN, 3 GB DAM + 20 GB/month bandwidth free | [Setup guide](/providers/imagekit) |
| <img src="/icons/providers/uploadcare.png" width="20" /> | Uploadcare | EU media management | [Setup guide](/providers/uploadcare) |
| <img src="/icons/providers/cloudinary.png" width="20" /> | Cloudinary | Media management CDN with AI services | [Setup guide](/providers/cloudinary) |

> Google Photos: standby. Google removed the `photoslibrary.readonly` scope on 2025-03-31. Browse / download is no longer possible. Re-enable when Google ships a REST replacement or Picker API integration.

## How These Guides Work

Each guide follows the same structure:

- What AeroFTP supports for that provider
- Exact connection values (endpoint, port, path)
- Step-by-step setup walkthrough
- Recommended defaults
- Troubleshooting tips

Use a **setup guide** when connecting to a known service. Use a [technical reference](/protocols/overview) page when working with a custom or self-hosted service.

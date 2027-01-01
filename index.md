---
layout: home
hero:
  name: AeroFTP
  text: Multi-Protocol File Manager
  tagline: Connect across AeroFTP's provider set. Transfer, sync, encrypt - from one app.
  image:
    src: /logo.svg
    alt: AeroFTP
  actions:
    - theme: brand
      text: Get Started →
      link: /getting-started/installation
    - theme: alt
      text: View on GitHub
      link: https://github.com/axpdev-lab/aeroftp
    - theme: alt
      text: New in 4.3.1
      link: /releases/4.3.1
features:
  - icon:
      src: /icons/protocols.svg
      alt: Protocols
    title: Multi-Protocol
    details: Native transports and provider APIs, saved profiles, presets and explicit vendor CLI or local-gateway modes.
  - icon:
      src: /icons/agent.svg
      alt: AeroAgent
    title: AeroAgent
    details: AI-assisted file operations with provider choice, scoped tools and approval controls; GUI, CLI and MCP have separate catalogs.
  - icon:
      src: /icons/vault.svg
      alt: AeroVault
    title: AeroVault
    details: AES-256-GCM-SIV encrypted containers for sensitive files.
  - icon:
      src: /icons/sync.svg
      alt: AeroSync
    title: AeroSync
    details: Bidirectional sync with conflict resolution, scheduling & bandwidth control.
  - icon:
      src: /icons/terminal.svg
      alt: CLI
    title: CLI & Scripting
    details: Full command-line interface with batch scripting and JSON output for automation.
  - icon:
      src: /icons/globe.svg
      alt: Languages
    title: 47 Languages
    details: Complete internationalization - use AeroFTP in your own language.
---

<script setup>
import SnapTerritories from './.vitepress/theme/components/SnapTerritories.vue'
import SourceForgeReach from './.vitepress/theme/components/SourceForgeReach.vue'
</script>

<SnapTerritories />

<SourceForgeReach />

<h2 align="center">Integrations</h2>

<h3 align="center">78 storage backends, 89 connection methods</h3>

<p align="center">AeroFTP organizes integrations on three tiers.</p>

<div class="tier-cards">
<div class="tier-card"><div class="tier-num">8</div><div class="tier-title">Transport protocols</div><p>Native wire-level support, each with its own client.</p><div class="tier-chips"><span class="tier-chip">FTP</span><span class="tier-chip">FTPS</span><span class="tier-chip">SFTP</span><span class="tier-chip">SCP</span><span class="tier-chip">WebDAV</span><span class="tier-chip">S3</span><span class="tier-chip">Azure Blob</span><span class="tier-chip">OpenStack Swift</span></div></div>
<div class="tier-card"><div class="tier-num">27</div><div class="tier-title">Native integrations</div><p>A dedicated code path per company, so sharing, chunking and server-side copy stay first-class where that provider has them.</p></div>
<div class="tier-card"><div class="tier-num">65</div><div class="tier-title">Presets</div><p>The form arrives already filled in: server URL, port and base path for compatible services, on top of the transport protocols.</p></div>
</div>

<p align="center"><strong>72 providers</strong>. Add Services shows <strong>98 tiles</strong>, including the blank forms and AeroShare. A company on two protocols counts as two connection methods, which is why 72 providers reach 89.</p>

<div class="provider-grid-wrapper">
<table class="provider-grid" align="center" style="width: 100%; margin: 0 auto 1.5rem auto;">
  <tr>
    <td align="center"><a href="/providers/google-drive"><img src="/icons/providers/Google_Drive.png" width="36" alt="Google Drive" /></a><br><sub>Google Drive</sub></td>
    <td align="center"><a href="/providers/onedrive" title="Microsoft OneDrive"><img src="/icons/providers/onedrive.png" width="36" alt="OneDrive" /></a><br><sub>OneDrive</sub></td>
    <td align="center"><a href="/providers/dropbox"><img src="/icons/providers/dropbox.png" width="36" alt="Dropbox" /></a><br><sub>Dropbox</sub></td>
    <td align="center"><a href="/providers/mega"><img src="/icons/providers/mega.png" width="36" alt="MEGA" /></a><br><sub>MEGA</sub></td>
    <td align="center"><a href="/providers/box"><img class="logo-on-dark" src="/icons/providers/box.png" width="36" alt="Box" /><img class="logo-on-light" src="/icons/providers/box-light.png" width="36" alt="Box" /></a><br><sub>Box</sub></td>
    <td align="center"><a href="/providers/pcloud"><img src="/icons/providers/pcloud.png" width="36" alt="pCloud Drive" /></a><br><sub>pCloud Drive</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="/providers/filen"><img class="logo-on-dark" src="/icons/providers/filen.png" width="36" alt="Filen" /><img class="logo-on-light" src="/icons/providers/filen-light.png" width="36" alt="Filen" /></a><br><sub>Filen</sub></td>
    <td align="center"><a href="/providers/internxt"><img src="/icons/providers/internxt.png" width="36" alt="Internxt" /></a><br><sub>Internxt</sub></td>
    <td align="center"><a href="/providers/proton-drive"><img src="/icons/providers/protondrive.png" width="36" alt="Proton Drive" /></a><br><sub>Proton Drive</sub></td>
    <td align="center"><a href="/providers/zoho"><img src="/icons/providers/ZohoWorkDrive.png" width="36" alt="Zoho WorkDrive" /></a><br><sub>Zoho WorkDrive</sub></td>
    <td align="center"><a href="/providers/koofr"><img src="/icons/providers/Koofr.png" width="36" alt="Koofr" /></a><br><sub>Koofr</sub></td>
    <td align="center"><a href="/providers/twake"><img src="/icons/providers/twake.png" width="36" alt="Twake Drive" /></a><br><sub>Twake Drive</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="/providers/kdrive"><img src="/icons/providers/kdrive.png" width="36" alt="kDrive" /></a><br><sub>kDrive</sub></td>
    <td align="center"><a href="/providers/jottacloud"><img src="/icons/providers/jottacloud.png" width="36" alt="Jottacloud" /></a><br><sub>Jottacloud</sub></td>
    <td align="center"><a href="/providers/drime"><img src="/icons/providers/drime.png" width="36" alt="Drime" /></a><br><sub>Drime</sub></td>
    <td align="center"><a href="/providers/filelu"><img src="/icons/providers/filelu.png" width="36" alt="FileLu" /></a><br><sub>FileLu</sub></td>
    <td align="center"><a href="/providers/opendrive"><img src="/icons/providers/opendrive.png" width="36" alt="OpenDrive" /></a><br><sub>OpenDrive</sub></td>
    <td align="center"><a href="/providers/yandex"><img src="/icons/providers/YandexDisk.png" width="36" alt="Yandex Disk" /></a><br><sub>Yandex Disk</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="/providers/4shared"><img src="/icons/providers/4shared.png" width="36" alt="4shared" /></a><br><sub>4shared</sub></td>
    <td align="center"><a href="/providers/backblaze-b2"><img src="/icons/providers/backblaze.png" width="36" alt="Backblaze B2" /></a><br><sub>Backblaze B2</sub></td>
    <td align="center"><a href="/providers/blomp"><img src="/icons/providers/blomp.png" width="36" alt="Blomp" /></a><br><sub>Blomp · <a href="https://www.blomp.com/apps/aeroftp/" title="AeroFTP on the Blomp website" target="_blank" rel="noopener">guide</a></sub></td>
    <td align="center"><a href="/providers/aws-s3" title="Amazon Web Services (AWS)"><img class="logo-on-dark" src="/icons/providers/Amazon_Web_Services.png" width="36" alt="AWS S3" /><img class="logo-on-light" src="/icons/providers/Amazon_Web_Services-light.png" width="36" alt="AWS S3" /></a><br><sub>AWS S3</sub></td>
    <td align="center"><a href="/providers/google-cloud-storage"><img src="/icons/providers/googlecloud.png" width="36" alt="Google Cloud Storage" /></a><br><sub>Google Cloud Storage</sub></td>
    <td align="center"><a href="/protocols/azure" title="Microsoft Azure Blob"><img src="/icons/providers/azure.png" width="36" alt="Azure Blob" /></a><br><sub>Azure Blob</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="/providers/wasabi"><img src="/icons/providers/wasabi.png" width="36" alt="Wasabi" /></a><br><sub>Wasabi</sub></td>
    <td align="center"><a href="/providers/cloudflare-r2"><img src="/icons/providers/cloudfare.png" width="36" alt="Cloudflare R2" /></a><br><sub>Cloudflare R2</sub></td>
    <td align="center"><a href="/providers/digitalocean-spaces"><img src="/icons/providers/digitalocean.png" width="36" alt="DigitalOcean Spaces" /></a><br><sub>DigitalOcean Spaces</sub></td>
    <td align="center"><a href="/providers/tencent-cloud-cos"><img src="/icons/providers/tencent.png" width="36" alt="Tencent COS" /></a><br><sub>Tencent COS</sub></td>
    <td align="center"><a href="/providers/alibaba-cloud-oss"><img src="/icons/providers/alibabacloud.png" width="36" alt="Alibaba OSS" /></a><br><sub>Alibaba OSS</sub></td>
    <td align="center"><a href="/providers/oracle-cloud"><img src="/icons/providers/oracle_cloud.png" width="36" alt="Oracle Cloud" /></a><br><sub>Oracle Cloud</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="/providers/storj"><img src="/icons/providers/storj.png" width="36" alt="Storj" /></a><br><sub>Storj · <a href="https://storj.dev/dcs/third-party-tools/aeroftp" title="AeroFTP on the Storj website" target="_blank" rel="noopener">guide</a></sub></td>
    <td align="center"><a href="/providers/idrive-e2"><img src="/icons/providers/idrive_e2.png" width="36" alt="IDrive e2" /></a><br><sub>IDrive e2</sub></td>
    <td align="center"><a href="/providers/filebase"><img src="/icons/providers/filebase.png" width="36" alt="Filebase" /></a><br><sub>Filebase</sub></td>
    <td align="center"><a href="/providers/tigris"><img src="/icons/providers/tigris.png" width="36" alt="Tigris Data" /></a><br><sub>Tigris Data</sub></td>
    <td align="center"><a href="/providers/fastly-object-storage"><img src="/icons/providers/fastly.png" width="36" alt="Fastly" /></a><br><sub>Fastly</sub></td>
    <td align="center"><a href="/providers/neon"><img src="/icons/providers/neon.png" width="36" alt="Neon Object Storage" /></a><br><sub>Neon Object Storage</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="/providers/coritan"><img src="/icons/providers/coritan.png" width="36" alt="Coritan" /></a><br><sub>Coritan</sub></td>
    <td align="center"><a href="/providers/dosya"><img class="logo-on-dark" src="/icons/providers/dosya-dark.png" width="36" alt="Dosya" /><img class="logo-on-light" src="/icons/providers/dosya.png" width="36" alt="Dosya" /></a><br><sub>Dosya</sub></td>
    <td align="center"><a href="/providers/strg"><img src="/icons/providers/strg.png" width="36" alt="STRG" /></a><br><sub>STRG</sub></td>
    <td align="center"><a href="/providers/telnyx"><img class="logo-on-dark" src="/icons/providers/telnyx-dark.png" width="36" alt="Telnyx" /><img class="logo-on-light" src="/icons/providers/telnyx.png" width="36" alt="Telnyx" /></a><br><sub>Telnyx</sub></td>
    <td align="center"><a href="/providers/edge-storage"><img src="/icons/providers/edge-storage.png" width="36" alt="Edge Storage" /></a><br><sub>Edge Storage</sub></td>
    <td align="center"><a href="/providers/altare"><img src="/icons/providers/altare.png" width="36" alt="Altare U3" /></a><br><sub>Altare U3</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="/providers/scaleway"><img class="logo-on-dark" src="/icons/providers/scaleway-dark.png" width="36" alt="Scaleway" /><img class="logo-on-light" src="/icons/providers/scaleway.png" width="36" alt="Scaleway" /></a><br><sub>Scaleway</sub></td>
    <td align="center"><a href="/providers/minio"><img src="/icons/providers/minio.png" width="36" alt="MinIO" /></a><br><sub>MinIO</sub></td>
    <td align="center"><a href="/protocols/swift"><img src="/icons/providers/openstack-swift.svg" width="36" alt="OpenStack Swift" /></a><br><sub>OpenStack Swift</sub></td>
    <td align="center"><a href="/providers/yandex-object-storage"><img src="/icons/providers/yandexcloud.png" width="36" alt="Yandex Object Storage" /></a><br><sub>Yandex Object Storage</sub></td>
    <td align="center"><a href="/providers/s3drive"><img src="/icons/providers/s3drive.png" width="36" alt="S3Drive" /></a><br><sub>S3Drive</sub></td>
    <td align="center"><a href="/providers/quotaless"><img class="logo-on-dark" src="/icons/providers/quotaless.png" width="36" alt="Quotaless" /><img class="logo-on-light" src="/icons/providers/quotaless-light.png" width="36" alt="Quotaless" /></a><br><sub>Quotaless</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="/providers/ibm-cloud-object-storage" title="IBM Cloud Object Storage"><img src="/icons/providers/ibm-cloud.png" width="36" alt="IBM COS" /></a><br><sub>IBM COS</sub></td>
    <td align="center"><a href="/providers/nextcloud"><img src="/icons/providers/nextcloud.png" width="36" alt="Nextcloud" /></a><br><sub>Nextcloud</sub></td>
    <td align="center"><a href="/providers/felicloud"><img src="/icons/providers/felicloud.png" width="36" alt="Felicloud" /></a><br><sub>Felicloud</sub></td>
    <td align="center"><a href="/providers/murena"><img src="/icons/providers/murena.png" width="36" alt="Murena" /></a><br><sub>Murena</sub></td>
    <td align="center"><a href="/providers/tabdigital"><img src="/icons/providers/tabdigital.png" width="36" alt="TAB.DIGITAL" /></a><br><sub>TAB.DIGITAL</sub></td>
    <td align="center"><a href="/providers/cloudme"><img class="logo-on-dark" src="/icons/providers/cloudme.png" width="36" alt="CloudMe" /><img class="logo-on-light" src="/icons/providers/cloudme-light.png" width="36" alt="CloudMe" /></a><br><sub>CloudMe</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="/providers/puter"><img src="/icons/providers/puter.png" width="36" alt="Puter" /></a><br><sub>Puter</sub></td>
    <td align="center"><a href="/providers/infinicloud"><img src="/icons/providers/infiniCloud.png" width="36" alt="InfiniCloud" /></a><br><sub>InfiniCloud</sub></td>
    <td align="center"><a href="/providers/jianguoyun"><img src="/icons/providers/jianguoyun.png" width="36" alt="Jianguoyun" /></a><br><sub>Jianguoyun</sub></td>
    <td align="center"><a href="/providers/seafile"><img src="/icons/providers/seafile.png" width="36" alt="Seafile" /></a><br><sub>Seafile</sub></td>
    <td align="center"><a href="/providers/drivehq"><img src="/icons/providers/drivehq.png" width="36" alt="DriveHQ" /></a><br><sub>DriveHQ</sub></td>
    <td align="center"><a href="/providers/mailru-cloud"><img src="/icons/providers/mailru-cloud.png" width="36" alt="Mail.ru Cloud" /></a><br><sub>Mail.ru Cloud</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="/providers/gmx"><img src="/icons/providers/gmx.png" width="36" alt="GMX" /></a><br><sub>GMX</sub></td>
    <td align="center"><a href="/providers/mailcom"><img src="/icons/providers/mailcom.png" width="36" alt="mail.com" /></a><br><sub>mail.com</sub></td>
    <td align="center"><a href="/providers/lifetimecloud"><img src="/icons/providers/lifetimecloud.png" width="36" alt="LifetimeCloud" /></a><br><sub>LifetimeCloud</sub></td>
    <td align="center"><a href="/providers/hetzner-storage-box"><img src="/icons/providers/hetzner.png" width="36" alt="Hetzner Storage Box" /></a><br><sub>Hetzner Storage Box</sub></td>
    <td align="center"><a href="/providers/github"><img class="logo-on-dark" src="/icons/providers/github.png" width="36" alt="GitHub" /><img class="logo-on-light" src="/icons/providers/github-light.png" width="36" alt="GitHub" /></a><br><sub>GitHub</sub></td>
    <td align="center"><a href="/providers/gitlab"><img src="/icons/providers/gitlab.png" width="36" alt="GitLab" /></a><br><sub>GitLab</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="/providers/sourceforge"><img src="/icons/providers/sourceforge.png" width="36" alt="SourceForge" /></a><br><sub>SourceForge</sub></td>
    <td align="center"><a href="/providers/immich"><img src="/icons/providers/immich.png" width="36" alt="Immich" /></a><br><sub>Immich</sub></td>
    <td align="center"><a href="/providers/pixelunion"><img src="/icons/providers/pixelunion.png" width="36" alt="PixelUnion" /></a><br><sub>PixelUnion</sub></td>
    <td align="center"><a href="/providers/imagekit"><img src="/icons/providers/imagekit.png" width="36" alt="ImageKit" /></a><br><sub>ImageKit</sub></td>
    <td align="center"><a href="/providers/uploadcare"><img src="/icons/providers/uploadcare.png" width="36" alt="Uploadcare" /></a><br><sub>Uploadcare</sub></td>
    <td align="center"><a href="/providers/cloudinary"><img src="/icons/providers/cloudinary.png" width="36" alt="Cloudinary" /></a><br><sub>Cloudinary</sub></td>
  </tr>
</table>
</div>

<p align="center">
  <sub>+ FTP, FTPS, SFTP, SCP, WebDAV, Swift protocols</sub><br>
  <sub>We reached out directly to providers to ensure quality integration.</sub><br>
  <sub>Special thanks to MEGA, Koofr, FileLu, Felicloud, Storj, pCloud, IDrive, Jottacloud, InfiniCLOUD, Jianguoyun, Blomp, and SourceForge for their responsive technical support.</sub><br>
  <sub>AeroFTP is listed among the <a href="https://www.blomp.com/apps/aeroftp/">apps that work with Blomp</a> and in the <a href="https://storj.dev/dcs/third-party-tools/aeroftp">third-party tools documented by Storj</a>.</sub>
</p>

# Jianguoyun

<ProviderPlanCard id="jianguoyun" />

Jianguoyun (Nutstore) is a popular Chinese cloud storage service with WebDAV support. AeroFTP includes a built-in Jianguoyun preset with pre-configured endpoint settings. The free plan includes 3 GB of storage.

## Connection Settings

| Field | Value | Notes |
|-------|-------|-------|
| Protocol | WebDAV | Built-in preset |
| Server | `https://dav.jianguoyun.com/dav` | Auto-configured |
| Port | 443 | HTTPS |
| Username | Your Jianguoyun email | |
| Password | App-specific password | Generate from Account Settings > Security |

## How to Connect

1. Open AeroFTP.
2. Select **Jianguoyun** from the provider list.
3. Enter your email and app-specific password.
4. Connect and verify the directory listing.

## Features

- **File operations**: Upload, download, rename, move, and delete files and folders.
- **AeroSync**: Supported with size + modification time compare mode.

## Tips

- Jianguoyun requires an **app-specific password** for WebDAV access, not your regular login password. Generate one from Account Settings > Security > Third-party App Management.
- The WebDAV endpoint uses the `/dav/` base path. AeroFTP configures this automatically.

## Start Folder

A new profile opens at the root of your Jianguoyun files. Profiles saved with the preset before AeroFTP 4.2.9 stored `/dav` as their start folder, which repeated the `/dav` already in the server URL. Since 4.2.9 such a profile opens the account root as well, unless an encrypted folder is bound to it. If your account has a real top-level folder named `dav` and a profile starts there, AeroFTP asks the server once on connect whether that folder exists, and keeps the answer in the profile, so the profile opens the real folder. The question is asked again on each connect of such a profile, so a `dav` folder created after an answer was recorded is picked up at the next connect.

## Related Documentation

- [WebDAV](/protocols/webdav)

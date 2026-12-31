# macOS Installation

AeroFTP is distributed as a `.dmg` disk image for macOS 10.13 and later on Intel, and macOS 11 and later on Apple Silicon.

## Installing

1. Download the right `.dmg` for your Mac from [GitHub Releases](https://github.com/axpdev-lab/aeroftp/releases):
   - Apple Silicon (M1/M2/M3/M4): `AeroFTP_<version>_aarch64.dmg`
   - Intel: `AeroFTP_<version>_x64.dmg`
2. Open the `.dmg` file
3. Drag **AeroFTP** into your **Applications** folder
4. Eject the disk image

## Gatekeeper Warning

AeroFTP is not signed with an Apple Developer certificate, so macOS Gatekeeper blocks it on first launch. After you move AeroFTP to Applications, run this command once in Terminal, then open the app:

```bash
sudo xattr -rd com.apple.quarantine /Applications/AeroFTP.app
```

It removes the mark macOS puts on downloaded apps, for AeroFTP only.

If you prefer not to use Terminal:

1. Try to open AeroFTP once, and close the message that says it was blocked
2. On macOS 13 and later, open **System Settings > Privacy & Security** and scroll down to the Security section. On macOS 12 and earlier, open **System Preferences > Security & Privacy > General**
3. Click **Open Anyway** next to the message about AeroFTP, and confirm

::: tip
You need this again after each `.dmg` you download and install by hand.
:::

## Apple Silicon vs Intel

Every release ships two native builds. Pick the one that matches your Mac:

- **Apple Silicon (M1/M2/M3/M4):** download `AeroFTP_<version>_aarch64.dmg`. It runs natively on arm64, no Rosetta 2 required.
- **Intel:** download `AeroFTP_<version>_x64.dmg`.

If you are unsure which Mac you have, open the Apple menu > About This Mac and check the Chip / Processor line.

## Updating from 4.2.8 or 4.2.9

The updater of these two versions most likely cannot verify a new version on macOS. Download the `.dmg` from GitHub Releases and install it by hand: see [Updating from 4.2.8 or 4.2.9](/getting-started/installation#updating-from-4-2-8-or-4-2-9).

## Launch on Startup

To start AeroFTP automatically when you log in, enable **Settings > General > Launch on system startup** inside the app. This registers a macOS Launch Agent.

## Uninstalling

Drag AeroFTP from the Applications folder to the Trash. To remove its data:

```bash
rm -rf ~/Library/Application\ Support/aeroftp
rm -rf ~/Library/Application\ Support/com.aeroftp.AeroFTP ~/Library/Application\ Support/app.aeroftp.AeroFTP
rm -rf ~/Library/Caches/com.aeroftp.AeroFTP ~/Library/Caches/app.aeroftp.AeroFTP
```

The first line removes the vault, the saved servers and every database; the others remove caches and downloaded models where present. If the vault is protected by the system keyring, also delete the Keychain entry named `com.aeroftp.AeroFTP` (see [Privacy](/security/privacy)).

> **Next step:** Follow the [Quick Start](quick-start.md) guide to connect to your first server.

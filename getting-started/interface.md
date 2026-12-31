# Interface Overview

AeroFTP uses a dual-pane file manager layout with an integrated development toolkit, a VS Code-style titlebar, and extensive keyboard-driven navigation. This page provides a detailed tour of every area of the interface.

## Titlebar and Menus

The titlebar replaces the native window decoration with a custom VS Code-style design. It contains five dropdown menus that open on click and switch on hover:

![Titlebar with the File menu open showing all available options](/images/interface-titlebar-menu.png)
<!-- SCREENSHOT: The titlebar area with the File dropdown menu fully expanded. Show all menu items (New Connection, Save Connection, Import/Export, AeroVault, AeroSync, Settings, Quit) with their keyboard shortcut labels. The other menu labels (Edit, View, Help) should be visible but not expanded. Dark theme. -->

| Menu | Key Items |
| --- | --- |
| **File** | New Folder, Connect to URL (`Ctrl+L`), Settings, Export / Import, AeroMount, Dependencies, Quit AeroFTP |
| **Edit** | Cut, Copy, Paste (file clipboard operations, selection-aware), Rename, Delete, Select All |
| **View** | Refresh, Detailed Server Cards, Toggle Theme, AeroTools, Editor, Terminal, Agent, Activity Log, Debug Panel, AeroSync |
| **Connection** | SITE Command, Disconnect |
| **Help** | Keyboard Shortcuts, Website, Documentation, Check for Updates, Providers, MCP Server, Support Development, About |

**File > Connect to URL** (`Ctrl+L`) opens a server from a URL such as `sftp://user@host/path`, with scheme suggestions as you type, and can save it to My Servers. Since AeroFTP 4.2.9 the same dialog also opens from the link button in the My Servers toolbar. Links clicked in other applications can open in AeroFTP too: see [Links from your system](/cli/commands#links-from-your-system). AeroAgent cannot press `Ctrl+L`: its `gui_run` tool has no Connect to URL intent, so it connects with the `connect` intent and a saved `profile_id` instead.

To the right of the menus you will find:

- **Settings gear**: Opens the Settings dialog
- **Theme toggle**: Cycles through the application themes
- **Window controls**: Minimize, maximize, and close buttons

## Dual-Pane File Manager

The core workspace is divided into two resizable panels separated by a draggable divider.

![Full application window showing dual-pane layout with local files left and remote files right](/images/interface-dual-pane.png)
<!-- SCREENSHOT: The full AeroFTP window in connected state. Left panel showing local home directory with several files and folders. Right panel showing remote server files. The divider between panels should be visible. Show the breadcrumb path bars at the top of each panel. Column headers (Name, Size, Modified, Type, Perms) visible. Dark theme. -->

### Left Panel (Local)

Displays your local filesystem. Features include:

- **Tabbed browsing**: Up to 12 local path tabs, each pointing to a different directory. Middle-click a tab to close it; the last tab stays open.
- **Breadcrumb navigation**: Click any segment of the path to jump to that directory
- **Column sorting**: Click a column header (Name, Size, Modified, Type) to sort ascending or descending
- **Inline rename**: Press `F2` or click on an already-selected filename to rename it in place

### Right Panel (Remote)

Displays the remote server or cloud provider's filesystem. Appears after establishing a connection. Supports the same column layout, sorting, and breadcrumb navigation as the local panel.

> **AeroFile mode:** Use the AeroFile button in the status bar to hide the remote panel entirely and use AeroFTP as a standalone local file manager with all its features (tags, preview, compression, encryption).

## Session Tabs

When connected to multiple servers simultaneously, each connection appears as a **session tab** above the remote panel. The active tab is highlighted; inactive tabs show the server name and protocol icon.

![Session tabs showing multiple connections with a right-click context menu](/images/interface-session-tabs.png)
<!-- SCREENSHOT: The session tab bar at the top of the remote panel showing 3 tabs (e.g., "NAS - SFTP", "Google Drive", "AWS S3"). One tab should have a right-click context menu open showing: Close Tab, Close Other Tabs, Close All Tabs. Dark theme. -->

- **Right-click** a tab to access: Close Tab, Close Other Tabs, Close All Tabs
- **Middle-click** a tab to close it immediately
- **Drag** a tab to reorder it
- Each tab maintains its own remote path state independently

## Places Sidebar

The left sidebar provides quick navigation organized into collapsible sections:

![Places sidebar showing Bookmarks, Devices, Network, Recent, and Tags sections](/images/interface-places-sidebar.png)
<!-- SCREENSHOT: The Places sidebar fully expanded showing all sections. Bookmarks section with Home, Desktop, Documents, Downloads. A Devices section with a mounted drive. Recent Locations with 2-3 paths and X buttons on hover. Tags section showing all 7 color labels (Red, Orange, Yellow, Green, Blue, Purple, Gray) with file counts next to each. Dark theme. -->

| Section | Description |
| --- | --- |
| **User directories** | Home, Desktop, Documents, Downloads and the other user folders, plus Trash. Folders you add appear under **Custom Locations** |
| **Other Locations** | Mounted drives and unmounted partitions (auto-detected via `lsblk`). Click an unmounted partition to mount it via `udisksctl`. EFI and swap partitions are filtered out. It also lists GVFS network shares (SMB, SFTP, FTP, WebDAV, NFS, AFP) detected from `/run/user/<uid>/gvfs/`. Each share shows a Globe icon and can be ejected via the eject button. |
| **Recent** | Recently visited directories. Hover over an entry to reveal an **X** button for individual removal. A **Clear Recent** option is also available. |
| **Tags** | Seven color-coded file labels (Red, Orange, Yellow, Green, Blue, Purple, Gray). Click any tag to filter the file list to show only files with that label. File counts appear next to each tag. |

## File List and Columns

Both panels display files in a table. Name, Size and Modified are visible by default; **Manage columns** turns the others on, and columns can be reordered and resized:

| Column | Details |
| --- | --- |
| **Name** | File/folder name with type-appropriate icon. AeroVault containers show a shield icon. |
| **Size** | Human-readable file size (KB, MB, GB). Blank for directories. |
| **Modified** | Last modification date, formatted with `Intl.DateTimeFormat` for your locale |
| **Type** | File type. Hidden by default. |
| **Permissions** | Unix permission string (e.g., `rwxr-xr-x`). Remote panel only, hidden by default, not sortable. |

Click the header of a sortable column to sort by it. The current sort direction is indicated by an arrow icon.

## Context Menus

Right-click any file or folder to open a comprehensive context menu with operations relevant to the selection and current protocol:

![Context menu showing file operations, transfer, compression, encryption, tags, and AI options](/images/interface-context-menu.png)
<!-- SCREENSHOT: A right-click context menu on a file in the remote panel. Show the full menu with sections: Open, Edit in Monaco, Download, Rename (F2), Delete, a separator, Compress (ZIP/7z/TAR), Encrypt (AeroVault), a separator, Tags submenu arrow, a separator, Ask AeroAgent. Dark theme. -->

- **File operations**: Open, Rename (F2), Delete, Move, Copy, Cut/Paste
- **Transfer**: Upload or Download (depending on which panel)
- **Compression**: Create ZIP, 7z, TAR, GZ, XZ, or BZ2 archives. Password-protected ZIP and 7z supported.
- **Encryption**: Encrypt files or folders into AeroVault containers
- **Tags**: Assign color labels from a submenu of 7 preset colors, or clear all tags
- **Cloud-specific**: Star/unstar (Google Drive), Tags (Box), Trash management
- **AI**: "Ask AeroAgent" sends the selected file's context to the AI assistant for analysis

## Status Bar

The bottom bar displays real-time connection and application state:

![Status bar showing connection protocol, remote path, quota, and AI status indicator](/images/interface-status-bar.png)
<!-- SCREENSHOT: Close-up of the status bar at the bottom of the window. Show from left to right: protocol badge (e.g., "SFTP"), host info (e.g., "nas.example.com"), the current remote path, storage quota if available, and the AI status widget on the right (showing "Ready" state with a green dot). Dark theme. -->

- **Protocol badge**: Shows the active protocol (FTP, SFTP, S3, Google Drive, etc.)
- **Host information**: Server hostname and port
- **Remote path**: Current directory path on the remote server
- **Storage quota**: Used/total storage when supported by the provider (e.g., Google Drive, Dropbox). Since AeroFTP 4.3.0 an unknown limit no longer shows a full bar, and a read that fails keeps the last figure. Where the server gives no total, type one in the profile
- **Launchers**: Buttons for AeroFile, AeroCloud, AeroSync, AeroAgent and AeroTools, plus the transfer queue and the activity log

## Transfer Queue

The queue lists uploads and downloads. Since AeroFTP 4.3.0:

- The elapsed time of the running transfers is at the bottom center, as `hh:mm:ss`. It counts from the first transfer of the current group. Clearing the finished rows does not move the start.
- Each AeroFTP account has its own queue.
- A queued transfer starts only on the server and login it was queued for. **Retry** is offered only where the transfer can start again.
- After a restart, a transfer that came from a quick connection does not start by itself: connect to the same server with the same login, then resume it, or start it again from the file panels.

**Copy** and **Paste** are in the right-click menu of every remote server. When the server can copy by itself the data does not pass through this computer; otherwise AeroFTP downloads and uploads it. A copy made by the server shows its progress in the transfer card, with a **SERVER COPY** badge, and can be stopped. Paste is disabled where the server cannot take the file, for example on a read-only share.

## Start Folder

A profile can name the folder it opens. Since AeroFTP 4.3.0 a start folder that does not open stops the connection and is named, instead of opening the root. Correct the folder in the profile, or clear it to start from the root.

## Closing AeroFTP

When **Close to tray instead of quitting** is on, the window's close button hides AeroFTP and background work goes on. When it is off, the close button does what **File > Quit AeroFTP** does: since AeroFTP 4.3.0 both ask before they drop a transfer that is running or a connection form with unsaved changes. While the app is locked, quitting with an unsaved form is refused and the lock screen says why.

Closing a connection form with unsaved changes asks first too: save, discard and close, or keep editing.

## AeroTools Panel

Toggle AeroTools from the **View** menu or the status bar button. A resizable bottom workspace slides up with four panel launchers: Editor, Terminal, AeroAgent and Security Tools. Each toggles its own column.

The following screenshot predates the Security Tools launcher; the table below describes the current layout.

![Earlier AeroTools layout with the code editor, terminal and AeroAgent](/images/interface-aerotools.png)
<!-- SCREENSHOT UPDATE: Capture all four current panel launchers, including Security Tools. The existing image is labeled as an earlier layout above. -->

| Launcher | Description |
| --- | --- |
| **Editor** | Monaco-based editor with syntax highlighting for 50+ languages, Cyber theme support, and "Ask AeroAgent" integration (`Ctrl+Shift+A`) |
| **Security Tools** | Local Hash Forge, CryptoLab and Password Forge in their own column, available in every theme |
| **Terminal** | Integrated PTY terminal (xterm.js) with theme-synced colors. Supports full interactive shell sessions. |
| **AeroAgent** | AI chat assistant with backend-approved tools for file management, code analysis, shell execution, archive operations, and server management across every protocol AeroFTP supports |

### Open with the default application

The local file context menu offers **Open with default app**. Ordinary files and folders use the operating system's registered application. AeroFTP formats route to their own import or vault flow: `.aerovault`, `.aerozip`, `.aeroftp` and `.aeroftp-keystore`.

The registered `.aeroftp-script` association opens the file in AeroFile, with its containing folder and the file selected; it does not execute the batch. Run a reviewed batch explicitly with `aeroftp-cli batch path/to/script.aeroftp-script`. The context-menu action follows the OS association for this extension.

Shell and Python scripts use the integrated terminal instead of opening as text: `.ps1` runs with `pwsh -File`, `.sh` with `bash`, and `.py` with `python3`. The corresponding interpreter must be installed. Only run scripts you intend to execute.

## Command Palette

Press `Ctrl+Shift+P` to open the **Command Palette** -- a VS Code-style quick-access overlay with commands grouped by function. Type to filter, use arrow keys to navigate, and press Enter to execute.

![Command Palette open with search field and categorized command list](/images/interface-command-palette.png)
<!-- SCREENSHOT: The Command Palette overlay centered in the window. Show the search input at the top with a few characters typed (e.g., "aero"). Below, show the filtered list of matching commands with their keyboard shortcuts displayed on the right side. Dark theme. -->

## Themes

AeroFTP ships eight themes: Light, Dark, True Dark, Tokyo Night, Cyber, Green, Ice and Red Horse. By default AeroFTP follows the system light/dark preference. Cycle through them with the theme toggle button in the titlebar, or select a specific theme in **Settings > Appearance**.

![Theme examples: Light, Dark, Tokyo Night, and Cyber](/images/interface-themes.png)
<!-- SCREENSHOT: A 2x2 grid composite image showing the same AeroFTP window in all four themes. Top-left: Light (white background, blue accents). Top-right: Dark (dark gray, blue accents). Bottom-left: Tokyo Night (deep blue-purple background, purple accents). Bottom-right: Cyber (black background, neon green accents). Each quadrant should show enough of the UI to distinguish the color scheme. -->

| Theme | Description |
| --- | --- |
| **Light** | Clean white background with blue accents. Ideal for bright environments. |
| **Dark** | Dark gray background with blue accents. |
| **Tokyo Night** | Deep blue-purple palette inspired by the popular editor theme. |
| **Cyber** | Black background with neon green accents and a floating Security Tools shortcut. |
| **True Dark** | Deep black palette. |
| **Green** | Green accent palette. |
| **Ice** | Cool blue palette. |
| **Red Horse** | Red accent palette. |

## Keyboard Shortcuts Reference

| Shortcut | Action |
| --- | --- |
| `Ctrl+Shift+P` | Command Palette |
| `Ctrl+N` | New connection on the connection screen, new folder in a file panel |
| `Ctrl+1`, `Ctrl+2`, `Ctrl+3` | Toggle the editor, terminal and AeroAgent |
| `Ctrl+Shift+N`, `Ctrl+Shift+E` | New conversation and export, in the AeroAgent chat |
| `Ctrl+Shift+A` | Ask AeroAgent (from Monaco editor) |
| `Ctrl+L` | Connect to URL (in the AeroAgent chat it clears the chat instead: starts a new conversation and cancels a running stream) |
| `Ctrl+F` | Search in the local file panel, or in the AeroAgent chat |
| `Ctrl+Z`, `Ctrl+Shift+Z`, `Ctrl+Y` | Undo and redo in a text field (`Cmd+Z` and `Cmd+Shift+Z` on macOS) |
| `F2` | Rename selected file inline |
| `Ctrl+R` | Refresh file listing |
| `F5`, `F6` | Copy or move the selection to the other local panel, in the AeroFile dual-panel view |
| `V` | Cycle AeroPlayer visualizer modes (when player is active) |

> **Next step:** Learn about the [protocols](../protocols/overview.md) AeroFTP supports, or dive into features like [AeroSync](../features/aerosync.md), [AeroVault](../features/aerovault.md), and [AeroAgent](../features/aeroagent.md).

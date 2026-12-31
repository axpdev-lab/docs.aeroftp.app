---
description: "A full local file manager with tabs, a Places sidebar, three view modes, tags and Quick Look, no server needed."
---

# AeroFile

AeroFile is AeroFTP's professional local file manager. Toggle between remote server mode and local-only mode to get a full-featured file browser without needing a server connection. AeroFile includes tabbed browsing, a Places sidebar with drive detection, three view modes, rubber-band selection, file tags, Quick Look previews, an in-app image editor (AeroImage), batch rename, and comprehensive keyboard shortcuts.

## Activating AeroFile Mode

Click the **AeroFile** button in the status bar to toggle local-only mode. When active, the app shows local directories only and remote connection controls are hidden. The dual panel button in the toolbar (or `Ctrl+Shift+D`) adds a second local panel. Click **AeroFile** again to leave: with a server connected you return to the local and remote layout, otherwise to the connection screen.

## Local Path Tabs

AeroFile supports up to **12 simultaneous tabs**, each pointing to a different local directory. Tabs persist across sessions via localStorage.

### Tab Operations

| Action | How |
|--------|-----|
| Open new tab | Click **+** |
| Close tab | Click its **X**, middle-click the tab, or right-click and select **Close Tab** |
| Close other tabs | Right-click a tab → **Close Other Tabs** |
| Close all tabs | Right-click a tab → **Close All Tabs** |
| Reorder tabs | Drag a tab to a new position |
| Switch tabs | Click a tab |

Tabs display the folder name and full path on hover. The active tab is highlighted with the theme's accent color.

## Places Sidebar

The left sidebar provides quick access to common locations, drives, and network shares. Toggle the sidebar with its button in the toolbar.

### User Directories

Standard XDG directories detected automatically:

- Home, Desktop, Documents, Downloads, Music, Pictures, Videos

### Custom Locations

Pin any folder to the sidebar from the folder tree: right-click it and choose **Add to Sidebar**. Custom locations appear below the user directories and can be removed individually from their context menu.

### Recent Locations

The sidebar tracks recently visited directories. Each entry shows a hover-visible **X** button for individual removal, and a **Clear Recent** button (an X) appears at the section header.

### Mounted Drives

All mounted partitions are listed with:

- **Drive label** or device name
- **Filesystem type** (ext4, NTFS, FAT32, etc.)
- **Usage bar** showing used / total space
- **Eject button** for removable media (via `udisksctl`)

The following partitions are hidden automatically (matching Nautilus behavior):

- EFI System Partition (`/boot/efi`, `/boot`, `/efi`)
- Swap partitions
- Recovery partitions
- Microsoft Reserved (MSR)

### Unmounted Partitions

Unmounted partitions detected via `lsblk` are shown in a separate group. Click to mount via `udisksctl mount`.

### GVFS Network Shares

On Linux with GVFS, AeroFile detects network mounts under `/run/user/<uid>/gvfs/` and displays them with a globe icon. Supported protocols:

- SMB (Windows / Samba shares)
- SFTP
- FTP
- WebDAV
- NFS
- AFP

Click the eject button to unmount via `gio mount -u`.

### Folder Tree

The buttons at the top of the sidebar switch it between **Places** and **Folders**. In Folders mode, expand any directory to browse a hierarchical folder tree without changing the main panel.

## View Modes

The view button in the toolbar cycles through three view modes.

| Mode | Description |
|------|-------------|
| **List** | Detailed table with columns: Name, Size, Modified, plus optional Type, Encryption and Compression |
| **Icons** | Icon grid with thumbnail previews |
| **Large Icons** | Grid with 96px image thumbnails for visual browsing |

All view modes support:

- Column sorting (List mode: click column headers)
- Selection (click, Shift+click for range, Ctrl+click for toggle, rubber-band drag to marquee-select, click an empty area to deselect)
- Drag and drop

File tag badges appear in the List and Icons views.

## File Tags

Tag files with color-coded labels for visual organization. Tags are stored in a local SQLite database (WAL mode) and persist across sessions.

### Preset Color Labels

| Color | Label | Use Case |
|-------|-------|----------|
| Red | Red | Urgent, priority |
| Orange | Orange | In progress |
| Yellow | Yellow | Needs review |
| Green | Green | Approved, complete |
| Blue | Blue | Reference |
| Purple | Purple | Personal |
| Gray | Gray | Archive |

### Applying Tags

- **Context menu**: Right-click a file → **Tags** submenu → toggle labels on/off
- **Clear all**: Context menu → **Tags** → **Clear All Tags**
- **Batch tagging**: Select multiple files, then apply tags via context menu

### Tag Badges

In both List and Icons views, tagged files display colored dot badges next to the filename. When a file has more than 3 tags, a **+N** overflow indicator appears.

### Sidebar Filter

The Places sidebar shows a **Tags** section listing all labels with file counts. Click a label to filter the current directory to show only files with that tag.

## Quick Look

Press `Space` to preview the selected file in a modal overlay. Press `Space` again or `Escape` to close.

### Supported Formats

| Category | Formats |
|----------|---------|
| Images | PNG, JPG, GIF, SVG, WebP, BMP, ICO, TIFF |
| Video | MP4, WebM, OGG |
| Audio | MP3, WAV, FLAC, OGG, AAC |
| Code, Markdown, text | Plain text |

Images, video and audio are previewed up to 20 MB, text files up to 5 MB, and long text is cut at 50 KB. On a remote file, `Space` opens the full preview instead.

### Navigation

While Quick Look is open, use arrow keys to navigate between files. The preview updates instantly without closing the overlay.

## AeroImage (Image Editor)

When you open an image with right-click → **Preview**, AeroImage is the viewer and editor: view with pan and zoom, then use the editing tools and Save As. All editing runs locally in the Rust backend.

### Operations

| Group | Operations |
|-------|------------|
| Geometry | Crop, Resize (Lanczos3), Rotate 90 / 180 / 270, Flip horizontal / vertical |
| Adjustments | Brightness, Contrast, Hue rotate, Grayscale, Invert |
| Effects | Blur, Sharpen |

### Save As, with honest lossless / lossy labels

The **Save As** dialog lets you choose the output filename, format, and (for JPEG) quality. Every edit is marked **Lossless** or **Lossy** with an accurate per-operation and per-format mapping: JPEG and GIF re-encode lossy, while PNG, WebP, BMP and TIFF stay lossless. A per-format note in the dialog tells you what the chosen format will do before you commit, and a close guard warns before discarding unsaved edits.

## Properties Dialog

Select a file or folder and press `Alt+Enter` (or right-click → **Properties**) to open the Properties dialog.

### General Tab

- **Name**, **Path**, **Size** (formatted with appropriate unit)
- **Created** date, **Modified** date, **Accessed** date
- **Symlink target** (if the file is a symbolic link)
- **MIME type**

### Permissions Tab (Linux / macOS)

- **Permissions** as text and in **octal** (e.g., `0755`)
- **Read-only** and **Hidden** switches
- **Owner** and **Group**
- **Inode** and **hard link** count

### Checksum Tab

Compute file hashes on demand:

| Algorithm | Output |
|-----------|--------|
| MD5 | 128-bit |
| SHA-1 | 160-bit |
| SHA-256 | 256-bit |
| SHA-512 | 512-bit |
| BLAKE3 | 256-bit |

Click **Copy** next to any hash to copy it to the clipboard.

### Multi-file Properties (v3.7.1)

Selecting two or more entries and opening Properties shows a dedicated aggregate dialog instead of the per-file view. It mirrors the Windows multi-select Properties window and works on the local panel and on supported remote provider integrations.

Reported fields:

| Field | Behavior |
|-------|----------|
| **File / folder count** | Total entries split between regular files and directories |
| **Total size** | Summed bytes formatted with the appropriate unit |
| **Location** | Closest shared ancestor path |
| **Modified** | Single row when every entry shares the same mtime; otherwise an **Oldest / Newest** pair |
| **Permissions** | Octal mode when all entries agree, **Mixed** otherwise |
| **Read-only** / **Hidden** | Tri-state checkboxes lazily resolved from `get_file_properties` (checked / unchecked / dash for "varies") |
| **Selected entries list** | Scrollable list at the bottom with per-item kind icon, name, and size |

The dialog opens in parallel with the lazy `get_file_properties` resolver so the per-entry read-only / hidden columns populate without blocking the rest of the dialog.

## Recursive Flatten Search (v3.7.1)

Typing `*` or `**` in the local search box switches the panel into **flatten mode**: every descendant of the current directory is listed, paired with its relative path so you can see how deep each match sits.

Limits:

- **Depth cap**: 32 levels.
- **Entry cap**: 5,000 results.
- **Hidden entries** are not listed.
- **Symbolic links** are skipped: neither the link nor the content of a linked folder is listed.
- A residual filter after the marker (`* foo` or `** report`) narrows the result list by substring match against the relative path.

Visual feedback: the search bar flips to a purple accent while flatten mode is active, and a banner appears when the entry cap is reached so you know the result is partial.

This is the local equivalent of the AeroAgent `local_tree` tool but exposed inline in the file panel; pair it with [file tags](/features/file-tags) to recursively filter a project by colour label.

## Batch Rename

Select multiple files and right-click → **Batch Rename** to open the Batch Rename dialog. Four renaming modes are available, each with a live preview showing before/after filenames.

### Modes

| Mode | Description | Example |
|------|-------------|---------|
| **Find / Replace** | Search and replace text in filenames | `photo` → `vacation` |
| **Prefix** | Add text before each filename | `2024_` + `report.pdf` → `2024_report.pdf` |
| **Suffix** | Add text before the extension | `report` + `_final` → `report_final.pdf` |
| **Sequential** | Number files sequentially | `photo_001.jpg`, `photo_002.jpg`, ... |

### Options

- **Case sensitive** toggle (Find / Replace mode)
- **Base name** and **Start at** number (Sequential mode)
- **Padding** width (Sequential mode)

## Inline Rename

Press `F2` or click on an already-selected filename to enter inline rename mode. The filename text becomes editable in place. Press `Enter` to confirm or `Escape` to cancel. Inline rename works in both local and remote panels.

## Drag and Drop

AeroFile supports drag and drop for file operations:

| Action | Behavior |
|--------|----------|
| Drag within same panel | Move files to the target folder |
| Drag between local panels | Move files to the other panel |
| Drag from local to remote panel | Upload files to the remote server |
| Drag from remote to local panel | Download files to the local directory |
| Drag a local file to AeroAgent chat | Put its path in the message for analysis (Linux and macOS) |

Hold `Ctrl` while dragging between the two local panels to copy instead of move.

## Keyboard Shortcuts

### Navigation

| Shortcut | Action |
|----------|--------|
| `Enter` | Open selected file / enter directory |
| `Backspace` | Go to parent directory |
| `Ctrl+Shift+D` | Toggle the second local panel |

### Selection

| Shortcut | Action |
|----------|--------|
| `Ctrl+A` | Select all files |
| `Ctrl+Click` | Toggle individual selection |
| `Shift+Click` | Range selection |
| Drag on empty space | Rubber-band (marquee) selection in all three views, with edge auto-scroll |
| `Ctrl` / `Shift` + drag | Extend the marquee selection instead of replacing it |
| Click empty space | Clear the selection |
| `Escape` | Clear selection |

### File Operations

| Shortcut | Action |
|----------|--------|
| `Space` | Quick Look preview |
| `F2` | Inline rename |
| `Delete` | Move to trash |
| `Ctrl+C` | Copy selected files |
| `Ctrl+X` | Cut selected files |
| `Ctrl+V` | Paste files |
| `Alt+Enter` | Properties dialog (or Multi-file Properties on a multi-selection) |
| `*` / `**` (in search) | Recursive flatten of the current directory |
| **Mouse X1** | Same as `Escape`: closes the open dialog |

### PathBar Shortcuts

The PathBar accepts a few non-obvious moves:

- Click in the empty area to the right of the last segment to drop straight into edit mode (Enter commits, Escape / blur cancels).
- Click the trailing `>` chevron after the current segment to open a dropdown of first-generation subdirectories.
- Use the configurable provider icon size in **Settings > Appearance > Interface** (range 18-32 px) to adjust both `ServerCard` and `DiscoverPanel` density.

### Open with Default App

The right-click **Open** entry routes intelligently:

| Extension | Opens in |
|-----------|----------|
| `.aerovault`, `.aerozip`, `.aeroftp`, `.aeroftp-keystore` | Inside AeroFTP (vault unlock, archive, profile import or keystore import) |
| `.ps1`, `.sh`, `.py` | AeroTools Terminal with the right shell prefix and POSIX-quoted path |
| Anything else | OS default via `tauri-plugin-opener` |

### View

| Shortcut | Action |
|----------|--------|
| `Ctrl+R` | Refresh directory listing |

Hidden files are shown or hidden with **Show Hidden Files** in Settings.

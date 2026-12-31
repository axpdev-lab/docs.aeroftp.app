---
description: "Monaco, the editor behind VS Code, built in: syntax highlighting, themes and AeroAgent integration."
---

# Code Editor

AeroFTP includes an integrated code editor powered by Monaco Editor (the same engine behind VS Code). It supports syntax highlighting for all major languages, multiple themes, and direct integration with AeroAgent.

## Opening Files

Right-click a text file in the local or remote file panel and choose **View Source** to open it in the editor. AeroFTP goes by the file name: the item is disabled for an extension it does not know, such as `notes.dat`, even if the content is text. On save, a remote file is uploaded back to the server.

## Features

- **Syntax highlighting** - auto-detected by file extension, covering 50+ languages
- **Multiple themes** - editor theme syncs with the application theme:

| App Theme | Editor Theme |
|-----------|-------------|
| Light | Default Light |
| Dark | Monaco Dark |
| Tokyo Night | Tokyo Night |
| Cyber | Cyber (neon green on dark) |
| True Dark | True Dark |
| Green | Green |
| Ice | Ice |
| Red Horse | Red Horse |

- **Find and replace** - standard Ctrl+F / Ctrl+H with regex support
- **Minimap** - code overview on the right side of the editor
- **Word wrap** - always on
- **Line numbers** and **bracket matching**

## AeroAgent Integration

The code editor connects to AeroAgent in two ways:

### Ask AeroAgent (Ctrl+Shift+A)
Select code in the editor, then press **Ctrl+Shift+A** (or right-click > Ask AeroAgent) to send the selection to the AI chat with context. AeroAgent can explain, refactor, or debug the selected code.

### Live Sync
When AeroAgent modifies a file using the `local_edit` or `local_write` tools, the editor reloads automatically via a `file-changed` / `editor-reload` event bridge. This keeps the editor in sync during AI-driven editing sessions.

## Technical Notes

Monaco Editor is loaded via AMD modules (not ESM) for compatibility with WebKitGTK on Linux. A Vite plugin copies the required Monaco assets from `node_modules/monaco-editor/min/vs/` to the build output during development and production builds.

> **Tip:** The editor is part of the AeroTools panel (alongside the Terminal and AeroAgent chat). Resize panels by dragging the dividers between them.

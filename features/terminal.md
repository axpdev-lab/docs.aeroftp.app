---
description: "A full terminal with a real PTY inside the app, powered by xterm.js."
---

# Terminal

AeroFTP includes an integrated terminal emulator powered by xterm.js, providing a full PTY (pseudo-terminal) directly within the application.

## Features

- **Full PTY support** - run any shell command, interactive programs, and TUI applications
- **SSH sessions** - connect to remote servers via SSH directly in the terminal tab
- **Copy/paste** - standard terminal clipboard operations
- **Scrollback buffer** - scroll through command history
- **Resizable** - drag the panel divider to adjust terminal height

## Open the SSH Shell of a Server

On a connected SFTP or SCP server, the **SSH** button next to the transfer mode opens the shell of that server in the terminal. The same command is in the command palette (`Ctrl+Shift+P`). If the shell is already open, the button takes you back to it.

The shell signs in with the login of the connection: the password, or the private key with its passphrase. Since AeroFTP 4.3.0 RSA keys work here too, and so does a key path that starts with `~`. The server's host key is checked like the one of the file connection.

A server that offers file transfer only, without a shell, refuses the session. Dosya over SFTP is one of these.

## Commands Sent to the Terminal

**Run in Terminal** on a code block, and opening a local script from the file panel, send one command to the terminal. If you have already typed something on the line, nothing is sent and a message says so: at the prompt, press `Ctrl+C` to clear the line and try again. If a program is running, wait for it to end first.

## Theme Auto-Sync

The terminal theme automatically matches the active application theme:

| App Theme | Terminal Theme |
|-----------|---------------|
| Light | Solarized Light |
| Dark | GitHub Dark |
| Tokyo Night | Tokyo Night |
| Cyber | Cyber (neon green on deep black) |
| True Dark | True Dark |
| Green | Green |
| Ice | Ice |
| Red Horse | Red Horse |

If you manually set a terminal theme, AeroFTP stops auto-syncing until the terminal is loaded again.

## AeroAgent Integration

AeroAgent can execute shell commands via the `shell_execute` backend tool. Commands run in a Rust `Command` process (not the frontend terminal) with:

- **30-second timeout** by default, up to 120 seconds when the call asks for it
- **512 KB output limit** each for stdout and stderr, to prevent memory issues
- **Simple commands only** - shell meta-characters such as pipes, redirections and `$` are rejected
- **Backend denylist** - dangerous commands (e.g., `rm -rf /`, `mkfs`, `dd`) are rejected at the Rust level before execution
- **stdout/stderr/exit_code** captured and returned to the AI

> **Note:** On Linux (WebKitGTK), the terminal requires `allowTransparency: false` for correct rendering. This is set automatically.

## Keyboard Shortcuts

Standard terminal shortcuts apply within the terminal panel. **Ctrl+-** and **Ctrl+=** change the font size.

---
description: "Four independent launchers for Security Tools, the code editor, terminal and AI assistant in AeroFTP."
---

# AeroTools

AeroTools provides four independent launchers for Security Tools, the code editor, terminal and AI assistant. Each opens or closes its own panel or column in the application window.

## Panel Layout

The AeroTools panel has four launchers. Each toggles its own panel or column:

| Launcher | Component | Description |
|-----|-----------|-------------|
| **Security Tools** | Security Toolkit | Hashing, encryption, and password generation in every theme |
| **Editor** | Monaco Editor | VS Code engine with syntax highlighting for 50+ languages |
| **Terminal** | SSH Terminal | Local PTY and SSH sessions with multiple themes and tabs |
| **AI Agent** | AeroAgent | AI assistant with built-in tools across local files, the 8 transport protocols (including SCP) and the 27 native integrations |

The panel is resizable by dragging the separator between the file browser and the tools area. Each panel maintains its own state independently.

## Code Editor

The code editor is powered by **Monaco** (the same engine used by VS Code), providing a professional editing experience for remote files.

- **Syntax highlighting** for 50+ languages (JavaScript, TypeScript, Python, Rust, Go, HTML, CSS, JSON, YAML, etc.)
- **Editor themes** matching Light, Dark, True Dark, Tokyo Night, Cyber, Green, Ice and Red Horse
- **Remote file editing**: right-click a file and choose **View Source** to open it in the editor (disabled for file extensions AeroFTP does not know). Saving writes the changes back to the remote server.
- **Bidirectional sync** with AeroAgent: edits made by the AI agent are reflected in the editor in real time, and vice versa.

For full details, see the [Code Editor documentation](code-editor.md).

## Terminal

The integrated SSH terminal provides a remote shell directly within AeroFTP.

- **13 terminal themes**, with automatic mappings from all eight app themes
- **Multiple tabs** for concurrent sessions
- **xterm.js** based rendering
- **Full terminal emulation** including colors, cursor positioning, and scrollback

For full details, see the [Terminal documentation](terminal.md).

## AeroAgent

The assistant's tools work across local files and the AeroFTP provider backends (8 transports, including SCP, and 27 native integrations). It supports **26 AI provider types** including OpenAI, Anthropic, Google Gemini, NVIDIA NIM, Z.AI (GLM), Neon AI Gateway, Hyperbolic, Novita, Cohere, Cerebras, SambaNova, Fireworks, and local models via Ollama.

For full details, see the [AeroAgent documentation](aeroagent.md) and [AeroAgent Test Results](aeroagent-tests.md).

## Security Tools

The **Security Tools** launcher sits beside Editor, Terminal and AeroAgent in every theme. It opens a column with Hash Forge, CryptoLab and Password Forge. Cyber also has a floating-window shortcut. The cryptographic operations run locally in Rust.

> Switch themes with the titlebar or Appearance settings. Security Tools remains available when the theme changes.

### Hash Forge

Compute and compare cryptographic hashes for files and text.

| Algorithm | Output Size | Speed | Use Case |
| --------- | ----------- | ----- | -------- |
| MD5 | 128-bit (32 hex) | Very fast | Legacy checksums, non-security verification |
| SHA-1 | 160-bit (40 hex) | Fast | Legacy checksums, Git object IDs |
| SHA-256 | 256-bit (64 hex) | Moderate | File integrity, digital signatures |
| SHA-512 | 512-bit (128 hex) | Moderate | High-security integrity |
| BLAKE3 | 256-bit (64 hex) | Very fast | Modern hashing, faster than SHA-256 |

Operations: hash text, hash file (streaming for large files), compare hashes (constant-time comparison).

### CryptoLab

Encrypt and decrypt text using authenticated encryption:

| Algorithm | Key | Nonce | Auth Tag | Notes |
| --------- | --- | ----- | -------- | ----- |
| AES-256-GCM | 256-bit | 96-bit | 128-bit | Hardware-accelerated (AES-NI) |
| ChaCha20-Poly1305 | 256-bit | 96-bit | 128-bit | Constant-time, no hardware dependency |

Enter a password, type plaintext, and click Encrypt. The ciphertext is Base64-encoded with an authentication tag that detects tampering.

> For file encryption, use [AeroVault](aerovault.md) which provides full encrypted containers with key wrapping and cascade encryption.

### Password Forge

Generate cryptographically secure passwords and passphrases using the OS CSPRNG (`OsRng` in Rust):

- **Random passwords**: 8-128 characters, configurable character sets, entropy display in bits
- **Passphrases**: 3-24 words from an EFF-derived short word list (1133 words, ~10 bits per word). They are not BIP-39 mnemonics: do not use them as a wallet seed
- **Entropy**: shown in bits for the current settings

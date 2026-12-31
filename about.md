---
title: About AeroFTP
description: AeroFTP 4.3.1, the Axpdev Lab team, its architecture, distribution channels and documentation sources.
---

# About & Credits

## AeroFTP 4.3.1

AeroFTP is a free, open-source desktop file manager built with Rust, Tauri 2, React and TypeScript. This documentation targets **v4.3.1** and is published with that release. Its publication date is recorded on [GitHub Releases](https://github.com/axpdev-lab/aeroftp/releases).

The desktop app, `aeroftp-cli` and the bundled MCP server share backend components. Available operations still depend on the provider, connection mode and command path: a shared backend does not make every operation or concurrency setting available on every surface.

See [what changed in 4.3.1](/releases/4.3.1) and [in 4.3.0](/releases/4.3.0), the [protocol overview](/protocols/overview), [provider setup guides](/providers/), [CLI reference](/cli/commands) and [MCP catalog](/mcp/overview).

## Links

| Resource | Link |
| --- | --- |
| Website | [aeroftp.app](https://aeroftp.app) |
| Application source | [axpdev-lab/aeroftp](https://github.com/axpdev-lab/aeroftp) |
| Releases and assets | [GitHub Releases](https://github.com/axpdev-lab/aeroftp/releases) |
| Release history | [CHANGELOG.md](https://github.com/axpdev-lab/aeroftp/blob/main/CHANGELOG.md) |
| Snap Store | [aeroftp](https://snapcraft.io/aeroftp) |
| AUR | [aeroftp-bin](https://aur.archlinux.org/packages/aeroftp-bin) |
| SourceForge mirror | [AeroFTP files](https://sourceforge.net/projects/aeroftp/files/) |
| AeroVault Rust crate | [aerovault](https://crates.io/crates/aerovault) |
| Documentation source | [axpdev-lab/docs.aeroftp.app](https://github.com/axpdev-lab/docs.aeroftp.app) |

## Axpdev Lab Team

The people behind AeroFTP and their roles, as listed in the application's [TEAM.md](https://github.com/axpdev-lab/aeroftp/blob/main/TEAM.md):

| Team member | Role |
| --- | --- |
| **A.P.** ([@axpnet](https://github.com/axpnet)) | Founder, developer, maintainer, co-designer |
| **E.K., PhD** ([@EhudKirsh](https://github.com/EhudKirsh)) | Researcher, quality assurance engineer, co-designer |

A.P. looks after the architecture, Rust backend, React frontend, CLI, TUI and releases. AeroFTP began as a personal tool in 2024 and is built and maintained by one person, with AI assistance documented openly in the [AI Transparency Statement](https://github.com/axpdev-lab/aeroftp/blob/main/AI-TRANSPARENCY.md).

E.K. contributes research, quality assurance and design across the interface and command line, including Wrappers/Overlays, the `aero` command alias, the Add Service table view, the TUI, user guides and Quick Connect. He has contributed since April 2026, including dozens of bug reports. See [TEAM.md](https://github.com/axpdev-lab/aeroftp/blob/main/TEAM.md) for contribution links and contact guidance.

## Sponsors

AeroFTP is sponsored by [Neon](https://neon.com) through the Neon Open Source Program. Sponsors have no say in the project's direction, as stated in its [governance document](https://github.com/axpdev-lab/aeroftp/blob/main/GOVERNANCE.md).

<div class="sponsor-logo">
  <span>Sponsored by</span>
  <a href="https://neon.com" target="_blank" rel="noopener"><img class="logo-on-light" src="/icons/sponsors/neon-logo-light-color.svg" width="157" height="45" alt="Sponsored by Neon" /><img class="logo-on-dark" src="/icons/sponsors/neon-logo-dark-color.svg" width="157" height="45" alt="Sponsored by Neon" /></a>
</div>

## License

AeroFTP is released under the **GNU General Public License v3.0**.

The desktop application is free and open source, with no paid tier, license gating or telemetry. The mobile application is in development and has not been released; its distribution and pricing have not been announced.

## Technology Stack

| Layer | Technology |
| --- | --- |
| Backend | Rust and Tauri 2 |
| Frontend | React 18, TypeScript and Tailwind CSS 3 |
| Editor and terminal | Monaco Editor and xterm.js with PTY support |
| Frontend build | Vite 8 |
| CI and distribution | GitHub Actions, GitHub Releases and the Snap Store |
| Desktop packages | Debian, RPM, AppImage, Snap, Windows installers and portable ZIP, macOS DMG |

The source manifests are the dependency reference: [`src-tauri/Cargo.toml`](https://github.com/axpdev-lab/aeroftp/blob/main/src-tauri/Cargo.toml), [`src-tauri/Cargo.lock`](https://github.com/axpdev-lab/aeroftp/blob/main/src-tauri/Cargo.lock), [`package.json`](https://github.com/axpdev-lab/aeroftp/blob/main/package.json) and [`package-lock.json`](https://github.com/axpdev-lab/aeroftp/blob/main/package-lock.json). SSH/SFTP uses russh and russh-sftp, FTP/FTPS uses suppaftp, HTTP APIs use reqwest, and credentials use the encrypted vault and platform keyring integration.

## Features and Boundaries

- **Connections:** native transports and provider APIs coexist with presets and explicit vendor CLI or local-gateway modes. See the [integration matrix](/protocols/overview).
- **AI assistance:** the GUI's AeroAgent, CLI agent and MCP server have separate catalogs and approval behavior. See [AeroAgent](/features/aeroagent), [orchestration](/features/agent-orchestration) and [MCP](/mcp/overview).
- **Encryption:** AeroVault containers, AeroCrypt and rclone crypt overlays serve different purposes. See the [encryption guide](/security/encryption).
- **Languages:** the interface has 47 locales, with English as the reference. This does not imply that every provider's raw error text is translated.

## Security and Evidence

Security claims, accepted limits and dated verification results are recorded in the [security overview](/security/overview), [audit archive](/security/audits) and [test reports](/test-reports/). A report applies to the versions and scenarios it names; a historical result is not a fresh test of 4.3.1.

Report vulnerabilities through the [private disclosure channels](/security/reporting).

## This Documentation

The site uses VitePress and is deployed to GitHub Pages by the [documentation workflow](https://github.com/axpdev-lab/docs.aeroftp.app/blob/main/.github/workflows/deploy.yml). A push to its `main` branch triggers build and deployment. The repository [README](https://github.com/axpdev-lab/docs.aeroftp.app#readme) explains local development and contribution.

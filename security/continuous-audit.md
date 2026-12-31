# Self-Hosted Continuous Audit

AeroFTP runs its own vulnerability audit pipeline that does not depend on any vendor SaaS. The pipeline aggregates three independent advisory databases and cross-references findings against a documented suppression list with written rationales for every accepted advisory.

The script and the suppression list are part of the repository, run identically on any developer machine and in CI, and produce a self-contained HTML report that any reviewer can verify by re-running the same command.

## Run It Yourself

```bash
git clone https://github.com/axpdev-lab/aeroftp.git
cd aeroftp
npm install
npm run security:report          # generates docs/security/security-report-latest.html
npm run security:report -- --json    # adds machine-readable JSON
npm run security:report -- --open    # opens the report in the default browser
```

Each report committed to `main` as `docs/security/security-report-latest.html` is a candidate for a dated page under [Published reports](#published-reports). The newest page there is the 4.2.9 report of 17 December 2026; the newer 4.3.0 report of 28 December 2026 (0 open, 39 suppressed) is [in the repository](https://github.com/axpdev-lab/aeroftp/blob/v4.3.1/docs/security/security-report-latest.md). A report is the state of its commit, not of the `main` you read today.

## Sources

| Source | Database | Coverage |
| ------ | -------- | -------- |
| `cargo audit` | [RustSec advisory DB](https://rustsec.org/) | Rust crates in `src-tauri/Cargo.lock` |
| `npm audit` | npm registry | Production Node dependencies (`package-lock.json` `--omit=dev`) |
| `osv-scanner` | [Google OSV](https://osv.dev/) | Cross-ecosystem GHSA / CVE / RUSTSEC; catches GHSA-only advisories that do not yet land in RustSec |

The three sources do not fully overlap. `osv-scanner` is the broadest because it cross-references multiple advisory databases, but it does not respect Rust-specific suppression configuration. The script handles that by parsing `src-tauri/.cargo/audit.toml` directly and splitting `osv-scanner` findings into two buckets: **open** (require action) and **suppressed** (require written rationale already present in `audit.toml`).

## Suppression List

Every accepted advisory lives in [`src-tauri/.cargo/audit.toml`](https://github.com/axpdev-lab/aeroftp/blob/main/src-tauri/.cargo/audit.toml) with an inline rationale. That file on `main` is the list to read. A reviewer can accept an entry or object to that entry. An advisory is not ignored without a written justification in the file.

In v4.3.1 the ignore list has 31 IDs. The newest review note inside the file is 27 December 2026. This page does not copy those rationales. Groups the file still documents include the Marvin RSA advisory (RUSTSEC-2023-0071), the `unic` set and glib, the Tauri origin-confusion advisory (GHSA-7gmj-67g7-phm9), `instant`, lru 0.7.8, the two remaining iroh unmaintained crates, the unmaintained zbus 5 and zbus 4 lines, chrono, the nine heapless unsound IDs, the curve25519-dalek backend note, the libsqlite3-sys CVE, the unpatched `crypto-bigint` 0.5.5 copy, the tao X11 null dereference (RUSTSEC-2026-0717) and the zbus denial of service (RUSTSEC-2026-0724).

Two statements from the May 2026 copy of this page are not true of that file:

- The `tough` 0.21 advisories were removed on 26 June 2026, when `sigstore` moved to 0.14 and pulled `tough` 0.22. A failed update signature is not ignored. See [Supply chain](./supply-chain).
- **GHSA-7gmj-67g7-phm9 / CVE-2026-42184** is still ignored. `main` pins `tauri` 2.11.0. The file scopes that advisory to Windows and Android and records why 2.11.1 was not taken. The May note that the advisory was closed by moving to 2.11.1 describes a tree this repository is not on.

## What CI runs

`npm run security:report` is not a GitHub Actions step. The committed HTML file is not regenerated on every push.

[`.github/workflows/checks.yml`](https://github.com/axpdev-lab/aeroftp/blob/aa0e4774541c8eeafe14b33b0c92427d7621e7d8/.github/workflows/checks.yml) runs `cargo audit --deny warnings` from `src-tauri` on every pull request, every push to `main`, and every Monday at 06:00 UTC. On a pull request the step is non-blocking. On `main` and on the weekly run it fails the job. That command reads `audit.toml`. It does not publish a new HTML report.

## Published reports

The hosted reports, newest first. Each page is the HTML file the script wrote, unchanged; the commit is the one that generated it.

In a report, "No vulnerabilities found" on the `cargo audit` line means no open finding: `cargo audit` reads `src-tauri/.cargo/audit.toml` and does not count the advisories ignored there. Those suppressed findings, such as the Marvin RSA advisory (RUSTSEC-2023-0071), are listed in the same report, and their rationale is in `audit.toml`. The link inside each archived report is relative to the app repository and does not resolve on this site, so use the Exceptions column of the table below.

| Generated | Version | Open | Suppressed | Report | Exceptions | Commit |
| --------- | ------- | ---- | ---------- | ------ | ---------- | ------ |
| 17 December 2026 | 4.2.9 | 0 | 38 | <a href="/security/reports/2026-12-17-v4.2.9.html" target="_blank" rel="noopener">Report</a> | [audit.toml](https://github.com/axpdev-lab/aeroftp/blob/0b16b19b2/src-tauri/.cargo/audit.toml) | [`0b16b19b2`](https://github.com/axpdev-lab/aeroftp/commit/0b16b19b2) |
| 26 November 2026 | 4.2.8 | 0 | 35 | <a href="/security/reports/2026-11-26-v4.2.8.html" target="_blank" rel="noopener">Report</a> | [audit.toml](https://github.com/axpdev-lab/aeroftp/blob/18410a7bc/src-tauri/.cargo/audit.toml) | [`18410a7bc`](https://github.com/axpdev-lab/aeroftp/commit/18410a7bc) |
| 6 November 2026 | 4.2.6 | 0 | 25 | <a href="/security/reports/2026-11-06-v4.2.6.html" target="_blank" rel="noopener">Report</a> | [audit.toml](https://github.com/axpdev-lab/aeroftp/blob/79ebb33b5/src-tauri/.cargo/audit.toml) | [`79ebb33b5`](https://github.com/axpdev-lab/aeroftp/commit/79ebb33b5) |
| 21 June 2026 | 4.0.7 | 0 | 28 | <a href="/security/reports/2026-06-21-v4.0.7.html" target="_blank" rel="noopener">Report</a> | [audit.toml](https://github.com/axpdev-lab/aeroftp/blob/0f49da3a8/src-tauri/.cargo/audit.toml) | [`0f49da3a8`](https://github.com/axpdev-lab/aeroftp/commit/0f49da3a8) |
| 15 May 2026 | 3.8.0 | 0 | 26 | <a href="/security/reports/2026-05-15-v3.8.0.html" target="_blank" rel="noopener">Report</a> | [audit.toml](https://github.com/axpdev-lab/aeroftp/blob/e54e86064/src-tauri/.cargo/audit.toml) | [`e54e86064`](https://github.com/axpdev-lab/aeroftp/commit/e54e86064) |
| 8 May 2026 | 3.7.4 | 0 | 25 | <a href="/security/reports/2026-05-08-v3.7.4.html" target="_blank" rel="noopener">Report</a> | [audit.toml](https://github.com/axpdev-lab/aeroftp/blob/5577f443f/src-tauri/.cargo/audit.toml) | [`5577f443f`](https://github.com/axpdev-lab/aeroftp/commit/5577f443f) |

Suppressed counts findings, one per package version and advisory, not IDs in the ignore list, so the two numbers differ. A report on its way to `main` with an open finding is fixed before it is listed: the 4.2.9 report was generated at the commit that bumped `semver` past GHSA-rfgr-cjwv-66j6, so that advisory appears in it neither as open nor as suppressed.

## Archive

Past Aikido Security audit PDFs are kept in the repository for archival comparison:

- [March 2026 - Aikido Security](https://github.com/axpdev-lab/aeroftp/blob/main/docs/Security%20Audit%20Report%20axpdev-lab%20-%20March%202026.pdf) - Top 5% benchmark, 0 open issues, OWASP / ISO 27001 / CIS / NIS2 / GDPR
- [February 2026 - Aikido Security](https://github.com/axpdev-lab/aeroftp/blob/main/docs/Security%20Audit%20Report%20axpnet%20-%20February%202026.pdf) - Top 5% benchmark, 0 open issues

These reports remain useful as historical evidence. They are not produced on a recurring cadence. The self-hosted commands above are how someone reproduces a scan from the repository. `cargo-audit` and `osv-scanner` must already be installed. The script does not install them. If either is missing, that scan is marked skipped and the summary can still say "No open vulnerabilities". Read the skipped badges before treating the report as a complete scan. CI does not write a new HTML report: each one in the table above was generated and committed by hand.

## Why Self-Hosted

The repository keeps the Aikido Security PDFs. See the [audit archive](./audits.md). Those results do not establish a current subscription. [CodeRabbit](https://coderabbit.ai), [Greptile](https://www.greptile.com), Snyk, and Socket post a status on each pull request. That status is described on the [supply chain page](./supply-chain). It is not a dated audit report, and a green review is not a substitute for `cargo audit`.

The self-hosted pipeline exists alongside them because:

- **No vendor lock-in.** The pipeline is GPL-3.0 like the rest of AeroFTP and runs against open advisory databases. If any vendor ends a free tier, gates a feature behind paid plans, or rate-limits API access, the audit results stay reproducible from the repository alone.
- **Reviewers can verify, not just trust.** Anyone can clone the repository, run `npm run security:report`, and produce the same numbers. There is no "trust me, the dashboard says zero" step.
- **Suppression rationale is auditable.** `audit.toml` is in the repository under version control; every accepted risk has a written justification reviewers can read inline. SaaS dashboards typically hide the threat-model context behind UI configuration.

## Tooling

- [`cargo audit`](https://github.com/rustsec/rustsec/tree/main/cargo-audit) by RustSec
- [`npm audit`](https://docs.npmjs.com/cli/v10/commands/npm-audit) by npm
- [`osv-scanner`](https://google.github.io/osv-scanner/) by Google
- [`scripts/security-report.cjs`](https://github.com/axpdev-lab/aeroftp/blob/main/scripts/security-report.cjs) - the aggregator script
- [`src-tauri/.cargo/audit.toml`](https://github.com/axpdev-lab/aeroftp/blob/main/src-tauri/.cargo/audit.toml) - the suppression list with written rationales

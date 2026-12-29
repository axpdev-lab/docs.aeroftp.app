# MCP Server

AeroFTP 4.3.1 provides a native Model Context Protocol server over stdio. It uses the Rust backend directly, with saved profiles, connection pooling, per-profile serialization, cancellation, schema validation, rate limits and audit events. It does not invoke an AI model itself.

The checked catalog contains **78 wire tool names**: 39 `aeroftp_*`, 36 `remote_*`, two `server_*` and `agent_connect`. The command inventory labels these 40 primary and 38 alias names using a namespace heuristic; this is not a count of independent capabilities. Use `tools/list` for the live schemas and [COMMAND-INVENTORY.json](https://github.com/axpdev-lab/aeroftp/blob/v4.3.0/docs/COMMAND-INVENTORY.json) for the snapshot committed at tag v4.3.0. CLI agent tools and GUI AeroAgent tools are different catalogs. 78 here is the MCP wire catalog, not the 78 storage backends or the 98 Add Services tiles.

## Setup

Install the [CLI](/cli/installation), then configure an MCP client:

```json
{
  "mcpServers": {
    "aeroftp": {
      "command": "aeroftp-cli",
      "args": ["mcp"]
    }
  }
}
```

`aeroftp-cli agent --mcp` starts the same server. The official [VS Code extension](https://marketplace.visualstudio.com/items?itemName=axpdev-lab.aeroftp-mcp) can configure supported clients. If the CLI is not on the client's `PATH`, use its absolute executable path.

Start with `aeroftp_list_servers`, then call a file tool with the exact saved profile name or ID in `server`. `aeroftp_agent_connect` combines connection, capability, quota and path results; inspect each block rather than assuming a successful overall envelope means every feature is supported.

Create profiles in the GUI or with `profile-add`. `connect --save` is not supported. Browser-authorized profiles can use supported [headless authorization](/cli/commands#profile-add-and-headless-authorization); native Proton has its separate sign-in flow. The MCP `aeroftp_profile_auth` tool operates on an already saved profile with a nested `request` whose action is `configure`, `begin`, `finish`, `status` or `cancel`.

The MCP wire tools below and the similarly named CLI commands have distinct implementations and output schemas. Do not transfer the CLI comparison contract to MCP. With checksum comparison enabled, `aeroftp_reconcile` reads eligible equal-size remote files through a capped download and compares BLAKE3; oversized pairs retain a flagged size verdict and failed checksums are unverified/partial. `aeroftp_check_tree` instead uses comparable SHA-256 when available and falls back to size. These tools can therefore differ on equal-size content changes; their checksum behavior is not interchangeable.

| Surface and operation | Comparison | Per-entry output metadata |
| --- | --- | --- |
| MCP `aeroftp_reconcile` | BLAKE3 over capped downloads for eligible equal-size pairs; flagged size fallback for oversized pairs | `compare_method`: `blake3` or `size`; failed hashes are unverified |
| MCP `aeroftp_check_tree` | Comparable SHA-256 when available, otherwise size | Entry arrays include `compare_method` (nullable for entries without a comparison) |
| CLI `reconcile --checksum` | Comparable SHA-256 on eligible paths, otherwise size | `compare_method`: `checksum` or `size` |
| CLI `check --checksum` | Comparable SHA-256 when available, otherwise size | No per-entry `compare_method` field |

MCP `summary_only` suppresses entry arrays. The output `compare_method` described here is not an input parameter. Source references: [MCP check-tree serialization](https://github.com/axpdev-lab/aeroftp/blob/58020c71c3843ccb705c80f8c7b7b33494b04139/src-tauri/src/mcp/tools.rs) and [shared agent/MCP reconcile implementation](https://github.com/axpdev-lab/aeroftp/blob/58020c71c3843ccb705c80f8c7b7b33494b04139/src-tauri/src/ai_core/remote_tools.rs).

## Tool Catalog

Names below are exact wire names. Many also have compatibility aliases; retrieve `tools/list` instead of guessing an alias or adding an `aeroftp_` prefix to every tool.

| Area | Tools |
| --- | --- |
| Discovery and lifecycle | `aeroftp_mcp_info`, `aeroftp_list_servers`, `aeroftp_agent_connect`, `aeroftp_profile_auth`, `aeroftp_close_connection` |
| Remote listing and inspection | `aeroftp_list_files`, `aeroftp_read_file`, `aeroftp_file_info`, `aeroftp_search_files`, `aeroftp_storage_quota`, `aeroftp_hashsum`, `aeroftp_head`, `aeroftp_tail`, `aeroftp_tree` |
| File writes | `aeroftp_download_file`, `aeroftp_upload_file`, `aeroftp_upload_many`, `aeroftp_create_directory`, `aeroftp_rename`, `aeroftp_edit`, `aeroftp_touch` |
| Delete and maintenance | `aeroftp_delete`, `aeroftp_delete_many`, `aeroftp_cleanup`, `aeroftp_dedupe` |
| Sync and comparison | `aeroftp_check_tree`, `aeroftp_sync_tree`, `aeroftp_sync_doctor`, `aeroftp_reconcile` |
| Cross-profile copy | `aeroftp_transfer`, `aeroftp_transfer_tree` |
| Versions and trash | `remote_versions`, `remote_trash` |
| Read-only server wrapper | `server_exec` |
| Diagnostics and measurements | `aeroftp_debug_snapshot`, `aeroftp_debug_run_test`, `aeroftp_speed`, `aeroftp_benchmark`, `aeroftp_transfer_stats` |
| Error-correction sidecars | `aeroftp_correct_gen`, `aeroftp_correct_verify`, `aeroftp_correct_repair` |

`server_exec` accepts only `ls`, `cat`, `stat`, `find` and `df`. It explicitly refuses `get`, `put`, `mkdir`, `rm` and `mv`; use the dedicated tools. Its high registry classification reflects credential-backed remote access and possible content disclosure, not support for destructive commands.

Provider support remains operation-specific. A profile exposes its `protocol`, `cryptOverlay` and `protocolClass`, and discovery reports capability information. A bound overlay encrypts uploaded names and content transparently; it is not equivalent to a plain remote. Authorize profiles first and inspect authentication state before transferring.

## Schemas and Bounded Results

- `aeroftp_check_tree` accepts `checksum`, `one_way`, `files`, `exclude`, `max_depth`, per-group caps and `omit_match`. It does not accept `compare_method` as input; its per-entry output does contain that field. Checksum mode requests a server-side digest and can fall back to size comparison when unavailable. Since AeroFTP 4.3.0 the answer then carries `checksum_unverifiable`, the number of files of the same size that no checksum could confirm.
- Tree comparisons report `local_scan_incomplete` and `remote_scan_incomplete`, plus errors, truncation counters and bounded skipped/unseen-path lists. Missing on an incompletely scanned side does not prove a file was deleted. `summary_only` suppresses entry arrays.
- `aeroftp_sync_tree` takes `local_dir`, `remote_dir`, `direction` (`upload`, `download`, `both`), `dry_run`, `delete_orphans`, conflict and delta policies. `delete_orphans` is one-way only. Its policy choices are not identical to all CLI sync flags.
- A sync dry run returns `plan`, `plan_by_op`, totals, scan statistics and errors. An apply returns `summary` and errors. These are different result shapes. Delta details appear only when files actually used delta transfer.
- Since AeroFTP 4.2.9, an `aeroftp_sync_tree` apply is bound to where the last completed dry run of the same sync (server, local folder, remote folder) ran. The dry run reports `preview_applicable`: `true` when it recorded such a preview, `false` otherwise. `preview_notice` explains a `false` only when the local folder moved during the scan; a scan with errors or unseen paths also returns `false`, without a notice, so check `scan_stats.errors`, `errors` and `unseen_paths_total` as well. Do not apply while `preview_applicable` is `false`: run the dry run again once the scan is clean. When a preview is on record, an apply is refused if the server's opening folder, endpoint, login, destination or encrypted-folder binding changed since (the check compares where the server opens, while `remote_dir` only selects which preview record applies), or if the last preview ran while the local folder moved. The record holds where the preview ran, not its plan or its options: the apply scans again and runs with its own options, so its operations can differ from the preview (for example, `delete_orphans` set only on the apply deletes files the preview never listed). Use the same options for the dry run and the apply. A dry run whose scan failed leaves the previous record untouched, so the apply stays bound to the last completed preview. A sync with no preview on record is applied as before: the server does not require a dry run. The preview record lives in the MCP server's memory and does not survive a restart: after a restart an apply finds no record and runs as a sync with no preview on record, so run a new dry run before relying on preview binding. The preview is keyed on the remote folder too, so a dry run for one remote folder never binds an apply to another: an apply to a folder with no preview of its own is just a sync with no preview on record.
- `aeroftp_cleanup` lists `.aerotmp` files by name, without checking them against the transfers in flight in the calling process, so run it when no transfer is active; with `dry_run: false` it deletes them. On Backblaze B2 it also lists unfinished large-file uploads and, with `dry_run: false`, cancels those at least `min_age_hours` old (default 24). An upload with no known start time is reported but never cancelled. The B2 list is server-side, so cleanup cannot tell an abandoned upload from one still active in another AeroFTP process: with `dry_run: false` it cancels any unfinished upload older than `min_age_hours`, including an active one, so set `min_age_hours` above your longest upload. Always review the dry-run listing before running with `dry_run: false`.
- The `aeroftp://connections` resource lists the pooled connections with their state and a `crypt_notice` field, which reports entries of a bound encrypted folder that could not be decrypted when the connection unlocked the overlay, so it is an observation from unlock time, not a live count (null otherwise).
- `aeroftp_storage_quota` answers `null` in `total_bytes`, and in `free_bytes` (or `used_percent` with `scan: true`), when the limit is not known. Before AeroFTP 4.3.0 it answered `0`, which a script could read as a full account.
- `aeroftp_dedupe` counts in `skipped` the files it left out because of their size, apart from `hash_errors`.
- `aeroftp_upload_many` returns individual results and summary totals. It normally processes a pooled session serially. Proton Drive in CLI mode can group local files sharing a destination folder into one native bulk call; native Proton API mode does not use that optimization.
- `aeroftp_transfer_stats` reports the last DAG job seen by the current process, or `available: false`. The direct cross-profile tools do not run the DAG engine, so they do not populate those statistics.

Use a dry run to review a sync plan before applying it. Do not treat capped lists or a transport cancellation as a complete result.

## Rate Limits and Authorization

The MCP server uses token buckets shared by category, replenished continuously:

| Category | Capacity / refill rate |
| --- | --- |
| Read-only | 1200 requests per minute |
| Mutative | 400 requests per minute |
| Destructive | 100 requests per minute |

Aliases inherit the registry classification. Some diagnostic tools run probes that write temporary data even when their rate category is read-only; `aeroftp_benchmark` and `aeroftp_speed` exercise real uploads/downloads and cleanup. A rate category is not a human permission grant. Configure the MCP client's tool approval policy for the operations you intend to allow. The CLI agent's `--auto-approve` levels describe the AI-agent loop, not an MCP approval dialog.

The human-readable rate-limit error message includes the retry interval in seconds (`Rate limit exceeded. Retry after ... seconds.`); there is no structured `retry_after` field. Wait for that interval rather than retrying in a tight loop.

## Security and Audit Events

Saved-profile authentication resolves secrets inside Rust and does not return passwords or tokens in tool results. The universal vault uses encrypted storage, with OS-keyring or master-password unlock depending on configuration. Secret values explicitly supplied in `aeroftp_profile_auth` requests are still visible to the client that supplies them; the vault does not erase that client's copy.

Remote paths allow absolute paths but reject traversal components, null bytes, control characters, leading `-` and oversized values. Local transfer paths also receive sensitive-path and symlink checks. These restrictions are not a filesystem sandbox for the whole client process.

Audit events are written as JSON to stderr with timestamp, tool, server, path, status and duration. They omit file content and credentials. Paths and server identifiers are still operational metadata; the MCP client controls whether stderr is retained.

## Troubleshooting

```bash
aeroftp-cli --version
aeroftp-cli profiles --json
aeroftp-cli agent-info --json
aeroftp-cli inventory --json
```

If the process will not start, check the executable path and its platform dependencies. If the vault is locked, unlock it through the configured flow; an unattended process must have a supported unlock method. If a tool reports authentication failure, authorize that profile again rather than repeatedly reconnecting. Restart an existing MCP process after replacing its executable so it uses the new release.

## Further Reading

- [CLI Commands](/cli/commands)
- [CLI Examples](/cli/examples)
- [Agent Orchestration](/features/agent-orchestration)
- [Credential Isolation](/credential-isolation)
- [LLM Integration Guide](https://github.com/axpdev-lab/aeroftp/blob/main/docs/LLM-INTEGRATION-GUIDE.md)

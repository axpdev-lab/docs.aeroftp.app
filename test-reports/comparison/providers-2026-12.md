---
layout: page
sidebar: false
aside: false
outline: deep
title: Provider battery, December 2026
description: "AeroFTP 4.3.1 and rclone 1.76.1 on ten storage providers, five or six measured rounds per cell with SHA-256 on every download"
---

<div class="test-reports">

<ul class="breadcrumb">
  <li class="breadcrumb-item"><a href="/test-reports/">Test Reports</a></li>
  <li class="breadcrumb-sep">›</li>
  <li class="breadcrumb-item"><span class="current">Provider battery, December 2026</span></li>
</ul>

# Provider battery, December 2026

<div class="bench-meta">
  <span><strong>Date:</strong> 2026-12-29 and 2026-12-30</span>
  <span><strong>AeroFTP:</strong> 4.3.1, installed release</span>
  <span><strong>rclone:</strong> v1.76.1</span>
  <span><strong>Rounds:</strong> five measured per cell (six on Storj), after a discarded warm-up</span>
  <span><strong>Raw data:</strong> <a href="/benchmarks/2026-12-30-providers.json">every counted run, JSON</a></span>
</div>

Ten real provider accounts, the same files, two command-line clients, back to back. rclone is the reference client here: the purpose is to see where AeroFTP is level, ahead or behind on services people use, not to rank the services.

## How to read these numbers

- **Ratios** are rclone's median seconds over AeroFTP's median seconds. Above 1.00, AeroFTP was faster; below 1.00, slower.
- **Cells show the median, then the fastest and slowest run.** Where the two ranges overlap, read the difference as a tendency, not a result.
- **Every timed download was checked.** Each file was compared with its source by SHA-256. All counted downloads were identical.
- **Do not compare providers with each other.** They were measured at different times, and distance and account type differ.

## Ratios at a glance

| Provider | 100 small, up | 100 small, down | 6 medium, up | 6 medium, down | 64 MiB, up | 64 MiB, down | List | Unchanged sync |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Coritan | 0.92 | 0.65 | 0.98 | 0.94 | 1.04 | 0.89 | 0.77 | 2.63 |
| Koofr | 1.37 | 0.53 | 1.61 | 0.71 | 0.80 | 0.58 | 0.81 | 0.78 |
| pCloud | 1.36 | 1.05 | 1.21 | 0.94 | 1.66 | 0.82 | 1.00 | 0.99 |
| Blomp | 0.86 | 0.88 | 1.21 | 0.86 | 0.99 | 0.57 | 0.83 | 1.82 |
| IDrive e2 | n/a | 0.67 | n/a | 0.98 | n/a | 1.02 | 0.84 | 2.59 |
| Tigris | n/a | 0.92 | n/a | 1.49 | n/a | 1.13 | 1.57 | 3.61 |
| Edge Storage | n/a | 1.12 | n/a | 1.20 | n/a | 0.87 | 0.82 | 2.47 |
| Fastly Object Storage | n/a | 0.97 | n/a | 1.06 | n/a | 1.08 | 0.83 | 3.72 |
| Filebase | n/a | 0.70 | n/a | 0.91 | n/a | 1.00 | 0.87 | 4.35 |
| Storj | n/a | 0.57 | n/a | 0.91 | n/a | 0.80 | n/a | 1.88 |

"n/a" marks a cell that is not published: see [Left out, and why](#left-out-and-why).

What the table shows:

- **Unchanged sync**: AeroFTP was faster on every S3 provider (1.88 to 4.35) and on Blomp (1.82), level on pCloud (0.99) and slower on Koofr (0.78).
- **Many small downloads**: rclone was faster on most providers, clearly on Koofr, Storj, Coritan and IDrive e2 (0.53 to 0.67). AeroFTP was level or slightly ahead on pCloud and Edge Storage.
- **Uploads**, on the four providers where both clients can be compared: AeroFTP was faster on pCloud in all three sizes, and for small and medium files on Koofr. Coritan was about level. On Blomp, small files were slower and medium files faster.
- **One 64 MiB download**: mostly close, with rclone clearly faster on Blomp (0.57). The Koofr runs of this size vary too much to conclude anything (5.78 to 34.58 seconds for AeroFTP).
- **Listing 100 files**: rclone was a little faster on most providers. Both take well under a second except on Blomp.

## Setup

- **Station**: one Linux desktop on one internet connection. Every measured round started with a load average below 2.
- **Payloads**: 100 files of 100 KiB, 6 files of 5 MiB, one file of 64 MiB, all random bytes.
- **Concurrency requested from both clients**: 16 for the small files, 4 for the others. AeroFTP runs at most 8 file transfers at once on S3 and on pCloud, so on those services it used 8 where rclone used 16.
- **Order**: the client that goes first alternates at every round.
- **Time**: from process start to exit. For AeroFTP that includes unlocking its encrypted profile vault on every command, a cost rclone does not pay with a plain configuration file.
- **Configuration**: the rclone remotes were exported from the same AeroFTP profiles with `aeroftp-cli export rclone`. For Coritan three settings were then corrected by hand: the port was added, the bucket check was turned off and `directory_markers` was removed.
- **Koofr** blocks the download of files named `.bin`, so its payload used the `.dat` extension.

| Operation | AeroFTP | rclone |
|---|---|---|
| Upload | `put -r --parallel N` | `copy --transfers N` |
| Download | `get -r --parallel N` | `copy --transfers N` |
| List | `ls --json` | `lsf --files-only` |
| Unchanged sync | `sync --direction upload --parallel 16` | `sync --transfers 16` |

## Results

Seconds, lower is better.

### Coritan (S3)

| Operation | AeroFTP | rclone | rclone / AeroFTP |
|---|---|---|---:|
| 100 files of 100 KiB, upload | 1.22 (1.17-1.58) | 1.12 (1.10-1.41) | 0.92 |
| 100 files of 100 KiB, download | 1.35 (1.28-1.41) | 0.87 (0.85-1.27) | 0.65 |
| 6 files of 5 MiB, upload | 1.50 (1.15-4.14) | 1.46 (1.30-1.61) | 0.98 |
| 6 files of 5 MiB, download | 1.22 (1.18-1.24) | 1.15 (1.09-1.28) | 0.94 |
| One 64 MiB file, upload | 1.92 (1.86-2.01) | 1.99 (1.91-2.10) | 1.04 |
| One 64 MiB file, download | 1.95 (1.84-2.34) | 1.73 (1.61-1.96) | 0.89 |
| List 100 files | 0.36 (0.34-0.38) | 0.28 (0.26-0.28) | 0.77 |
| Sync of 100 unchanged files | 0.35 (0.34-0.36) | 0.92 (0.90-0.97) | 2.63 |

### Koofr (native API)

| Operation | AeroFTP | rclone | rclone / AeroFTP |
|---|---|---|---:|
| 100 files of 100 KiB, upload | 4.83 (4.54-11.04) | 6.61 (4.87-8.96) | 1.37 |
| 100 files of 100 KiB, download | 6.50 (5.28-7.08) | 3.45 (2.62-4.05) | 0.53 |
| 6 files of 5 MiB, upload | 4.69 (4.42-5.96) | 7.55 (4.83-17.50) | 1.61 |
| 6 files of 5 MiB, download | 4.49 (3.54-5.24) | 3.21 (2.67-4.48) | 0.71 |
| One 64 MiB file, upload | 15.31 (10.42-48.68) | 12.24 (7.56-36.00) | 0.80 |
| One 64 MiB file, download | 14.59 (5.78-34.58) | 8.51 (3.93-12.56) | 0.58 |
| List 100 files | 0.58 (0.51-0.78) | 0.47 (0.38-0.71) | 0.81 |
| Sync of 100 unchanged files | 0.52 (0.50-0.62) | 0.40 (0.36-0.46) | 0.78 |

### pCloud (native API)

| Operation | AeroFTP | rclone | rclone / AeroFTP |
|---|---|---|---:|
| 100 files of 100 KiB, upload | 3.31 (3.22-3.98) | 4.49 (4.46-4.56) | 1.36 |
| 100 files of 100 KiB, download | 3.67 (3.61-4.86) | 3.85 (3.81-4.89) | 1.05 |
| 6 files of 5 MiB, upload | 2.34 (2.13-5.02) | 2.83 (2.77-5.85) | 1.21 |
| 6 files of 5 MiB, download | 1.97 (1.87-2.10) | 1.86 (1.81-2.10) | 0.94 |
| One 64 MiB file, upload | 2.31 (2.25-17.26) | 3.82 (3.22-38.46) | 1.66 |
| One 64 MiB file, download | 3.04 (2.59-3.90) | 2.48 (2.30-2.96) | 0.82 |
| List 100 files | 0.51 (0.43-0.53) | 0.50 (0.49-0.52) | 1.00 |
| Sync of 100 unchanged files | 0.52 (0.45-0.53) | 0.51 (0.50-0.72) | 0.99 |

### Blomp (OpenStack Swift)

| Operation | AeroFTP | rclone | rclone / AeroFTP |
|---|---|---|---:|
| 100 files of 100 KiB, upload | 5.38 (5.36-5.58) | 4.62 (4.51-5.18) | 0.86 |
| 100 files of 100 KiB, download | 5.12 (4.96-5.30) | 4.50 (4.36-4.61) | 0.88 |
| 6 files of 5 MiB, upload | 4.91 (4.36-6.11) | 5.92 (5.48-11.92) | 1.21 |
| 6 files of 5 MiB, download | 5.03 (4.55-5.11) | 4.31 (4.06-4.39) | 0.86 |
| One 64 MiB file, upload | 9.12 (8.49-9.30) | 9.01 (8.65-20.74) | 0.99 |
| One 64 MiB file, download | 9.22 (8.68-9.98) | 5.30 (5.08-6.84) | 0.57 |
| List 100 files | 1.75 (1.71-1.88) | 1.44 (1.41-1.56) | 0.83 |
| Sync of 100 unchanged files | 1.81 (1.72-3.76) | 3.29 (3.21-3.41) | 1.82 |

### IDrive e2 (S3)

| Operation | AeroFTP | rclone | rclone / AeroFTP |
|---|---|---|---:|
| 100 files of 100 KiB, upload | 1.52 (1.38-1.82) | not published | n/a |
| 100 files of 100 KiB, download | 1.20 (1.17-1.42) | 0.80 (0.77-1.33) | 0.67 |
| 6 files of 5 MiB, upload | 1.41 (1.33-2.83) | not published | n/a |
| 6 files of 5 MiB, download | 1.38 (1.28-1.57) | 1.35 (1.26-1.73) | 0.98 |
| One 64 MiB file, upload | 1.99 (1.93-2.90) | not published | n/a |
| One 64 MiB file, download | 2.13 (2.10-2.23) | 2.18 (1.90-2.88) | 1.02 |
| List 100 files | 0.34 (0.30-0.45) | 0.29 (0.26-0.36) | 0.84 |
| Sync of 100 unchanged files | 0.35 (0.33-0.51) | 0.90 (0.88-1.55) | 2.59 |

### Tigris (S3)

| Operation | AeroFTP | rclone | rclone / AeroFTP |
|---|---|---|---:|
| 100 files of 100 KiB, upload | 1.88 (1.73-2.74) | not published | n/a |
| 100 files of 100 KiB, download | 1.62 (1.55-1.75) | 1.49 (1.30-1.97) | 0.92 |
| 6 files of 5 MiB, upload | 1.47 (1.32-1.76) | not published | n/a |
| 6 files of 5 MiB, download | 1.52 (1.34-1.76) | 2.26 (1.44-2.30) | 1.49 |
| One 64 MiB file, upload | 2.20 (2.04-2.66) | not published | n/a |
| One 64 MiB file, download | 1.98 (1.78-6.87) | 2.22 (1.92-2.70) | 1.13 |
| List 100 files | 0.35 (0.34-0.36) | 0.54 (0.53-0.55) | 1.57 |
| Sync of 100 unchanged files | 0.36 (0.35-0.61) | 1.31 (1.15-1.66) | 3.61 |

### Edge Storage (S3)

| Operation | AeroFTP | rclone | rclone / AeroFTP |
|---|---|---|---:|
| 100 files of 100 KiB, upload | 1.39 (1.36-1.96) | not published | n/a |
| 100 files of 100 KiB, download | 1.50 (1.44-1.86) | 1.68 (1.26-1.82) | 1.12 |
| 6 files of 5 MiB, upload | 1.47 (1.33-1.68) | not published | n/a |
| 6 files of 5 MiB, download | 1.74 (1.59-1.86) | 2.09 (2.00-5.15) | 1.20 |
| One 64 MiB file, upload | 2.50 (2.37-8.02) | not published | n/a |
| One 64 MiB file, download | 3.08 (2.96-5.26) | 2.68 (2.36-3.54) | 0.87 |
| List 100 files | 0.40 (0.40-0.42) | 0.33 (0.32-0.35) | 0.82 |
| Sync of 100 unchanged files | 0.41 (0.40-0.43) | 1.01 (1.00-1.10) | 2.47 |

### Fastly Object Storage (S3)

| Operation | AeroFTP | rclone | rclone / AeroFTP |
|---|---|---|---:|
| 100 files of 100 KiB, upload | 1.64 (1.62-1.87) | not published | n/a |
| 100 files of 100 KiB, download | 1.65 (1.60-1.76) | 1.60 (1.54-2.50) | 0.97 |
| 6 files of 5 MiB, upload | 1.58 (1.30-1.94) | not published | n/a |
| 6 files of 5 MiB, download | 1.34 (1.20-2.29) | 1.42 (1.32-1.66) | 1.06 |
| One 64 MiB file, upload | 2.76 (2.64-3.12) | not published | n/a |
| One 64 MiB file, download | 1.82 (1.78-2.13) | 1.97 (1.86-2.03) | 1.08 |
| List 100 files | 0.37 (0.34-0.38) | 0.31 (0.27-0.65) | 0.83 |
| Sync of 100 unchanged files | 0.35 (0.34-0.36) | 1.29 (1.26-1.38) | 3.72 |

### Filebase (S3)

| Operation | AeroFTP | rclone | rclone / AeroFTP |
|---|---|---|---:|
| 100 files of 100 KiB, upload | 3.43 (3.10-3.97) | not published | n/a |
| 100 files of 100 KiB, download | 3.17 (2.91-3.48) | 2.20 (1.85-2.34) | 0.70 |
| 6 files of 5 MiB, upload | 2.11 (1.85-2.30) | not published | n/a |
| 6 files of 5 MiB, download | 1.73 (1.70-1.81) | 1.57 (1.48-2.01) | 0.91 |
| One 64 MiB file, upload | 2.48 (2.19-3.51) | not published | n/a |
| One 64 MiB file, download | 2.33 (2.29-2.35) | 2.32 (2.18-3.25) | 1.00 |
| List 100 files | 0.52 (0.50-0.64) | 0.45 (0.43-0.53) | 0.87 |
| Sync of 100 unchanged files | 0.51 (0.51-0.53) | 2.23 (2.20-2.83) | 4.35 |

### Storj (S3)

| Operation | AeroFTP | rclone | rclone / AeroFTP |
|---|---|---|---:|
| 100 files of 100 KiB, upload | 2.90 (2.88-3.00) | not published | n/a |
| 100 files of 100 KiB, download | 2.46 (2.34-3.19) | 1.40 (1.28-1.65) | 0.57 |
| 6 files of 5 MiB, upload | 1.83 (1.71-2.04) | not published | n/a |
| 6 files of 5 MiB, download | 1.60 (1.49-2.45) | 1.45 (1.32-2.27) | 0.91 |
| One 64 MiB file, upload | 2.24 (2.07-4.41) | not published | n/a |
| One 64 MiB file, download | 2.46 (2.29-2.78) | 1.98 (1.87-2.17) | 0.80 |
| Sync of 100 unchanged files | 0.63 (0.58-0.83) | 1.19 (1.11-1.64) | 1.88 |

## Requests for an unchanged sync

On IDrive e2, Edge Storage, Fastly Object Storage and Filebase the HTTP requests were also counted, over three rounds. To find that 100 files had not changed, AeroFTP sent 2 requests and rclone 102 (103 in one round). rclone reads the modification time of each object with a separate `HEAD`. AeroFTP decides from the listing: an object is current when the size matches and it is not older than the source. The two checks are not identical, and that is where most of the time difference comes from.

## Peak memory

On the nine providers other than Storj, the process tree was sampled four times a second. AeroFTP peaked between 93 and 109 MiB, with two exceptions: 130 MiB on Fastly Object Storage and 206 MiB on Blomp. rclone peaked between 79 and 83 MiB on the four providers where all its runs count.

## Left out, and why

- **rclone uploads on IDrive e2, Tigris, Edge Storage, Fastly Object Storage and Filebase.** The configuration AeroFTP exported set `directory_markers = true`, an option rclone keeps off by default. It adds requests to every upload and slows rclone down. Coritan was measured again without it, and only that second series is published here. For Storj the option was not recorded and the request count of the uploads shows the same pattern, so those uploads are left out too.
- **Listing on Storj.** It was measured on a different number of files.
- **Felicloud, Zoho WorkDrive and FileLu.** Felicloud was timed with a timer too coarse for these durations. Zoho WorkDrive stopped the run with rate limits. On FileLu the run was affected by a listing defect in AeroFTP 4.3.1.

## Declared limits

- One station, one connection, two evenings. Storj ran over Wi-Fi.
- Five or six rounds show the spread of that window. They are not enough for a confidence interval.
- AeroFTP's maintainer ran these tests. The [raw runs](/benchmarks/2026-12-30-providers.json) are published so the medians can be recomputed.

</div>

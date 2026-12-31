# Log Detective — Multi-Log Correlation Analyzer

Merge logs from multiple systems onto a single timeline and trace the incident.
Browser-only, no sign-up, free. Your data never leaves your device.

**Clock-skew correction is the headline feature.** If the DB clock is 45 seconds off, a merged timeline makes an innocent system look like it failed first. Align each source's timezone and second/millisecond offset, then read one timeline.

**▶ Try it: https://kurimob-cmd.github.io/LogDetective/**

[日本語README](README.md)

![Log Detective unified timeline (real screenshot)](announce.gif)

## Features

- **Load many logs at once** — drag & drop `.log` / `.txt` / `.json` / `.jsonl` / `.ndjson` / `.csv`. Each file becomes a color-coded log source (rename, recolor, show/hide, remove)
- **Auto-parsing** — timestamps (ISO 8601, `YYYY/MM/DD HH:mm:ss.SSS`, epoch sec/ms, Apache format, …), levels (FATAL–TRACE), and IDs (Request ID / Trace ID / Session ID / IP / UUID) are extracted automatically. Stack-trace continuation lines attach to the previous record
- **Manual mapping** — for custom formats, specify regexes for timestamp / level / ID / message and re-parse. Rules can be saved and reused
- **Unified timeline** — all sources merged in time order. Stacked source colors show volume, red dots mark ERRORs. Drag to select a time range. Virtual scrolling keeps huge logs fast
- **Time correction** — per-source timezone plus second/millisecond offset, for clock skew between servers
- **Cross-source search** — keyword (AND / OR / NOT), regex, level, time range, and ID filters
- **Correlation** — click a log for ID chips, "±30 seconds / ±5 minutes" context, and "same-ID logs only"
- **Anomaly detection** — rule-based ERROR spikes (per minute) and repeated identical errors, clickable to jump to the range
- **Export** — download the filtered result as CSV / JSON / TXT
- **Built-in sample** — one-click Web / App / DB incident scenario (DB connection-pool exhaustion), including a DB clock skewed by −45 seconds

## How to use

1. Drop your log files (or start with the sample)
2. Align each source's timezone and time correction
3. Follow the red ERROR dots; click a log and use ±30s context or ID filtering to trace it

## Specs

- Single `index.html`, runs entirely in the browser. No server, no sign-up
- Japanese / English UI (preference saved in localStorage)
- Works on PC and phones
- Log data never leaves the browser; secrets never go into the URL

## Limitations

- Lines without a parseable timestamp are shown at the end as "no timestamp"
- Time-only lines are treated as today's date
- Designed for logs up to tens of MB; hundreds of MB depend on browser memory
- When a new version is available, an update notice appears at the bottom of the page. Tap "Update" to switch to the latest version.

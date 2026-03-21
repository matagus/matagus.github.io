---
title: "quickup v0.3.0"
date: 2026-03-21T02:24:20Z
project: "quickup"
version: "v0.3.0"
release_url: "https://github.com/matagus/quickup/releases/tag/v0.3.0"
tags: ["python", "cli", "clickup", "open-source"]
draft: true
---

[quickup](https://github.com/matagus/quickup) 0.3.0 is the rename
release: the project formerly known as `keyup` is now `quickup`, ready
for PyPI publication, and the `KEYUP_WARMUP` env var became
`QUICKUP_WARMUP`.

The caching layer was rebuilt on the standard library's `sqlite3` in
place of diskcache, with TTL-based coverage extended to every API
hierarchy lookup and individual tasks. A new warm-up step refreshes
stale entries — tasks plus teams/spaces/lists — before each command
runs; set `QUICKUP_WARMUP=false` to skip it. Task displays now include
the task ID for quick copying, and hidden (folderless) ClickUp folders
are handled transparently.

[Full changelog](https://github.com/matagus/quickup/compare/v0.2.0...v0.3.0).
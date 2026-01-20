---
title: "shelve"
description: "A Rust CLI that pretty-prints CSV files grouped by any column, with strict validation and byte-exact golden tests."
date: 2026-01-20T15:13:39Z
year: 2024
status: Maintained
role: "Author and maintainer"
stack: [Rust, clap, csv]
tags: [rust, cli, csv, developer-tools, ai-agents, testing, homebrew]
featured: false
links:
  - label: GitHub
    url: https://github.com/matagus/shelve
  - label: crates.io
    url: https://crates.io/crates/shelve
  - label: docs.rs
    url: https://docs.rs/shelve
draft: false
---

`shelve -c 3 tasks.csv` turns a flat CSV into readable groups — by status,
assignee, priority, any column. It reads files or stdin, handles TSV and
custom delimiters, headerless files, and rejects malformed rows loudly.
Install with `brew install matagus/tap/shelve` or `cargo install shelve`.

![shelve demo: grouping a tasks CSV by different columns](demo.gif)

## What I learned

- **Testing rigor**: 48 tests including byte-exact golden files (CRLF, BOM,
  unicode, ragged rows), a CI check that README help matches the binary,
  and a demo GIF recorded with [VHS](https://github.com/charmbracelet/vhs).
- **Scripts as ground truth**: after measuring that only 3–6% of agent run
  time was actual command execution, I moved the mechanical phases into
  four POSIX-sh scripts emitting machine-readable `KEY=value` verdicts, so
  the model stops re-deriving and second-guessing what already ran.
- **Agent-driven maintenance**: the repo ships a
  [Pi](https://pi.dev) prompt (`/fix-gh-issue`) that fixes an issue
  end-to-end — preflight, reproduce, smallest diff, CI-parity gate, PR —
  with a human approval gate and a hard tool-call budget.
- Auto-bumping my [Homebrew tap](https://github.com/matagus/homebrew-tap)
  on every release.

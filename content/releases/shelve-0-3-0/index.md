---
title: "shelve v0.3.0"
date: 2026-09-19T16:14:45Z
project: "shelve"
version: "v0.3.0"
release_url: "https://github.com/matagus/shelve/releases/tag/v0.3.0"
tags: ["rust", "cli", "csv", "open-source"]
draft: true
---

[shelve](https://github.com/matagus/shelve) 0.3.0 makes row printing
allocation-free ([#60](https://github.com/matagus/shelve/pull/60)) — an
invariant later releases keep — and stores each row's `StringRecord`
instead of copying every field
([#59](https://github.com/matagus/shelve/pull/59)). The grouping column
is now a `ColumnNumber` type where zero is unrepresentable
([#58](https://github.com/matagus/shelve/pull/58)).

Robustness got a round too: non-UTF-8 filenames are accepted via
`PathBuf` ([#63](https://github.com/matagus/shelve/pull/63)), a closed
stdout pipe exits cleanly, missing grouping columns warn, and unopenable
files are named in the error
([#44](https://github.com/matagus/shelve/pull/44)). Errors report as an
anyhow chain with proper exit codes, and CI is gated on rustfmt and
clippy ([#45](https://github.com/matagus/shelve/pull/45)).

[Full changelog](https://github.com/matagus/shelve/compare/v0.2.2...v0.3.0).
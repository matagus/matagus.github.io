---
title: "shelve v0.4.0"
date: 2026-09-20T22:37:01Z
project: "shelve"
version: "v0.4.0"
release_url: "https://github.com/matagus/shelve/releases/tag/v0.4.0"
tags: ["rust", "cli", "csv", "open-source"]
draft: true
---

[shelve](https://github.com/matagus/shelve) 0.4.0 grows two CLI flags:
`--no-headers` for files without a header row
([#69](https://github.com/matagus/shelve/pull/69)) and `-d/--delimiter`
for custom field delimiters
([#72](https://github.com/matagus/shelve/pull/72)):

```sh
shelve -c 2 -d ';' --no-headers data.tsv
```

It's also a library now: a lib target with crate metadata and a
`missing_docs` lint ([#73](https://github.com/matagus/shelve/pull/73)),
with output formatting moved into `GroupedData::write_to`
([#70](https://github.com/matagus/shelve/pull/70)). The test suite was
hardened against output-shape regressions
([#68](https://github.com/matagus/shelve/pull/68)) and the crate upgraded
to Rust edition 2024 ([#75](https://github.com/matagus/shelve/pull/75)).

[Full changelog](https://github.com/matagus/shelve/compare/v0.3.1...v0.4.0).
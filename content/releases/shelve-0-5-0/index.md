---
title: "shelve v0.5.0"
date: 2026-09-27T22:25:41Z
project: "shelve"
version: "v0.5.0"
release_url: "https://github.com/matagus/shelve/releases/tag/v0.5.0"
tags: ["rust", "cli", "csv", "open-source"]
draft: true
---

[shelve](https://github.com/matagus/shelve) 0.5.0 cuts peak memory on the
in-memory grouping path
([#106](https://github.com/matagus/shelve/pull/106)): rows live as byte
ranges in a single arena instead of one `StringRecord` allocation each,
group keys are interned so each distinct key is stored once, and group
vectors shrink to fit before output. Allocation counts drop ~30%, output
stays byte-identical across the 130 golden cases, and the zero-allocation
printing invariant holds. CI also gained a cargo-audit advisory check
([#103](https://github.com/matagus/shelve/pull/103)).

[Full changelog](https://github.com/matagus/shelve/compare/v0.4.2...v0.5.0).
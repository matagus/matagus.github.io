---
title: "shelve v0.4.1"
date: 2026-09-26T22:11:26Z
project: "shelve"
version: "v0.4.1"
release_url: "https://github.com/matagus/shelve/releases/tag/v0.4.1"
tags: ["rust", "cli", "csv", "open-source"]
draft: true
---

[shelve](https://github.com/matagus/shelve) 0.4.1 fixes group-header
corruption from quoted CSV fields with embedded newlines: they're now
escaped as `\n` in headers, keeping the structural delimiter intact
([#90](https://github.com/matagus/shelve/pull/90)). Row output is
untouched, so the zero-allocation print path holds. A Homebrew formula
for macOS landed ([#79](https://github.com/matagus/shelve/pull/79)), the
README got a demo GIF ([#77](https://github.com/matagus/shelve/pull/77))
and a sync with the shipped CLI flags
([#88](https://github.com/matagus/shelve/pull/88)).

Under the hood: shared integration test helpers
([#91](https://github.com/matagus/shelve/pull/91)), doc-comment cleanup
([#89](https://github.com/matagus/shelve/pull/89)), a sturdier
allocation-budget CI step
([#87](https://github.com/matagus/shelve/pull/87)), and all six notes
from the project review addressed
([#92](https://github.com/matagus/shelve/pull/92)).

[Full changelog](https://github.com/matagus/shelve/compare/v0.4.0...v0.4.1).
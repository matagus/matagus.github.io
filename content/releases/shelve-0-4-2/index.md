---
title: "shelve v0.4.2"
date: 2026-09-26T23:01:26Z
project: "shelve"
version: "v0.4.2"
release_url: "https://github.com/matagus/shelve/releases/tag/v0.4.2"
tags: ["rust", "cli", "csv", "homebrew", "open-source"]
draft: true
---

[shelve](https://github.com/matagus/shelve) 0.4.2 makes Homebrew
installation actually work
([#100](https://github.com/matagus/shelve/pull/100)): the
`matagus/homebrew-tap` repo now exists with a working formula — the
in-repo one had a placeholder checksum and pinned a stale version — and
each release auto-bumps the tap via a repository dispatch. `brew install
matagus/tap/shelve` works as documented.

The rest is test hygiene: a shared `build_reader` helper
([#94](https://github.com/matagus/shelve/pull/94)), an allocation-budget
test made immune to runtime noise
([#98](https://github.com/matagus/shelve/pull/98)), and dev-dependency
bumps ([#99](https://github.com/matagus/shelve/pull/99)).

[Full changelog](https://github.com/matagus/shelve/compare/v0.4.1...v0.4.2).
---
title: "quickup v0.4.0"
date: 2026-03-26T02:01:16Z
project: "quickup"
version: "v0.4.0"
release_url: "https://github.com/matagus/quickup/releases/tag/v0.4.0"
tags: ["python", "cli", "clickup", "oauth", "open-source"]
draft: true
---

[quickup](https://github.com/matagus/quickup) 0.4.0 adds OAuth2 login:
`quickup login` opens your browser and catches the callback on a local
server, so there's no API token to paste
([#6](https://github.com/matagus/quickup/pull/6)). Comments come to the
CLI too — a new `comment` command posts them (stdin works), and
`task --comments` lists them. There's also a fresh demo GIF recorded
with [vhs](https://github.com/charmbracelet/vhs) and a stricter ruff
config.

[Full changelog](https://github.com/matagus/quickup/compare/v0.3.0...v0.4.0).
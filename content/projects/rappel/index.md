---
title: "Rappel"
description: "A native desktop app for browsing and searching the session transcripts your AI coding agents leave on disk."
date: 2026-12-21T12:00:00Z
year: 2026
status: Maintained
role: "Author and maintainer"
stack: [Rust, GTK4, libadwaita]
tags: [rust, gtk, desktop-app, ai, coding-agents, llm, claude-code, codex, pi, developer-tools]
featured: true
links:
  - label: GitHub
    url: https://github.com/matagus/rappel
  - label: Website
    url: https://matagus.github.io/rappel/
  - label: Releases
    url: https://github.com/matagus/rappel/releases
draft: true
---

Coding agents like [Pi](https://pi.dev), [Claude Code](https://claude.com/claude-code)
and [Codex CLI](https://github.com/openai/codex) leave raw JSONL transcripts
scattered on disk. Rappel turns that trail into a searchable history of what
you asked, what the agent did, and what it cost.

![Rappel session view: transcript with prompts, replies, thinking folds, tool runs and syntax-highlighted code](session-view.png)

## Features

- **Full-text search** across every session, with per-project match counts.
- **Readable transcripts**: prompts, replies, thinking folds and tool runs,
  filterable by role or tool; line-level diffs for edits, syntax-highlighted
  code and inline images.
- **Cost awareness**: model, duration, message counts and token totals per session.
- **Native feel**: [GTK4](https://gtk.org) + [libadwaita](https://gnome.pages.gitlab.gnome.org/libadwaita/),
  system light/dark, keyboard shortcuts, accessibility-aware.

Install on macOS with `brew install matagus/tap/rappel` — a prebuilt bottle,
no Rust toolchain needed.

## What I learned

- Parsing three different agent transcript formats into one shared model.
- Bridging Rust and Objective-C so the app respects macOS Reduce Motion /
  Increase Contrast settings and shows a proper Dock icon.
- GUI testing discipline: 240+ widget tests running headless in CI, plus a
  CRAP-score gate and security audits.
- Recording the demo GIF with an OCR-guided UI driver built on Apple Vision,
  running against fake session stores so real chats are never exposed.
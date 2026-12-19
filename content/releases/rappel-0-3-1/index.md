---
title: "rappel v0.3.1"
date: 2026-12-19T23:56:42Z
project: "rappel"
version: "v0.3.1"
release_url: "https://github.com/matagus/rappel/releases/tag/v0.3.1"
tags: ["rust", "gtk", "desktop", "ai", "open-source"]
draft: true
---

[Rappel](https://github.com/matagus/rappel) 0.3.1 fixes the macOS Dock
icon ([#106](https://github.com/matagus/rappel/pull/106)): GTK's quartz
backend never sets `NSApplication.applicationIconImage`, so the Dock
showed a generic terminal tile even when launching the bundled app. A
small Objective-C bridge now loads `Rappel.icns` before GTK's run loop
starts, covering both the `.app` layout and Homebrew's Cellar layout.
Updated bottles and tarballs are on the release page.

[Full changelog](https://github.com/matagus/rappel/compare/v0.3.0...v0.3.1).
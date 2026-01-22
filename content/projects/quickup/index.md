---
title: "QuickUp!"
description: "A console client for ClickUp: view, filter and update tasks from your terminal, with OAuth login and sprint auto-detection."
date: 2026-01-22T00:23:09Z
year: 2024
status: Maintained
role: "Author and maintainer"
stack: [Python, cyclopts, SQLite]
tags: [python, cli, clickup, api, oauth, developer-tools, productivity]
featured: false
links:
  - label: GitHub
    url: https://github.com/matagus/quickup
  - label: PyPI
    url: https://pypi.org/project/quickup
  - label: Docs
    url: https://quickup.readthedocs.io/
draft: true
---

[ClickUp](https://clickup.com/) without leaving the terminal. `quickup`
lists tasks grouped by status, assignee or priority with color-coded
headers; filters by assignee, priority or due date; shows task details and
comments; updates statuses; and posts comments (even piped from stdin).
`quickup sprint` auto-detects your current sprint list. Install with
`pip install quickup`.

![QuickUp! demo: listing and filtering ClickUp tasks in the terminal](demo.gif)

## Features

- **OAuth login**: `quickup login` opens your browser and catches the
  callback on a local server; tokens stored with `0600` permissions.
  API tokens via env/`.env` also work for CI.
- **Interactive mode** (`-i`): walk Team → Space → Project → List with prompts.
- **SQLite disk cache** with per-resource TTLs (24h teams/lists, 5min tasks).
- Script-friendly: documented exit codes and a "run again" hint after each query.

## What I learned

- Implementing an OAuth flow in a CLI: local callback server, safe token
  storage, and shipping without bundled credentials.
- Designing for scripts as well as humans: stable exit codes, stdin input,
  cache bypass flags.
- Building on my own API wrapper,
  [pyclickup](https://github.com/matagus/pyclickup), with
  [cyclopts](https://github.com/BrianPugh/cyclopts) for the CLI — 235 tests
  across Python 3.11–3.14 via [Hatch](https://hatch.pypa.io/).
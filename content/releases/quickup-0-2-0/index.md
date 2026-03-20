---
title: "quickup v0.2.0"
date: 2026-03-20T01:01:53Z
project: "quickup"
version: "v0.2.0"
release_url: "https://github.com/matagus/quickup/releases/tag/v0.2.0"
tags: ["python", "cli", "clickup", "open-source"]
draft: true
---

[quickup](https://github.com/matagus/quickup) 0.2.0 is the first release
of the rewritten CLI: the monolithic `keyup.py` became a modular package
built on [cyclopts](https://github.com/BrianPugh/cyclopts), with a proper
exception hierarchy and exit codes, a diskcache-backed caching layer,
and 99% test coverage across Python 3.10–3.14.

The feature set grew into a real ClickUp client:

- Filter by assignee, priority or due date; group by status, assignee or priority.
- `quickup sprint` auto-detects your current sprint list.
- Task detail view, status updates, and an interactive Team → Space → Project → List mode.
- A "run again" hint after each query, with all replayable parameters included.

[Full changelog](https://github.com/matagus/quickup/commits/v0.2.0).
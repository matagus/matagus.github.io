---
title: "ai2kindle"
description: "Describe what you want to read tonight in a GitHub issue; an AI agent researches and writes it, and the ebook lands on your Kindle."
date: 2026-10-01T12:00:00Z
year: 2026
status: In use
role: "Author"
stack: [Pi, Qwen, gh-aw, GitHub Actions, pandoc]
tags: [ai, llm, agents, pi, qwen, github-actions, kindle, epub, automation]
featured: true
related:
  - projects/links2kindle
  - projects/nomansland
links:
  - label: GitHub
    url: https://github.com/matagus/ai2kindle
draft: true
---

The companion to [links2kindle](https://github.com/matagus/links2kindle):
instead of converting existing articles, this one *writes* them. Open an
issue like "Explain how CodeMode feature work in PI Coding Agent — ~3000 words", and a
[GitHub Agentic Workflow](https://github.com/github/gh-aw) runs the
[Pi coding agent](https://pi.dev) with Qwen models to research the topic and
write a full-length book as HTML. Deterministic post-steps convert it to
EPUB with [pandoc](https://pandoc.org/) and email it to my Kindle via
[Mailgun](https://www.mailgun.com/). Minutes later, tonight's reading arrives.

## How the agent is wired

- **Research before writing**: Pi gets `web_search`/`fetch_content` tools
  ([pi-web-access](https://github.com/nicobailon/pi-web-access), Exa +
  DuckDuckGo) so facts come from sources, not memory — behind a network
  allowlist.
- **Agent writes, pipeline delivers**: the LLM only produces semantic HTML;
  conversion, delivery and issue-closing are deterministic steps outside
  the sandbox, with least-privilege tokens per job.
- Books match the issue's language: `<html lang>` sets EPUB metadata for
  Kindle hyphenation and dictionaries.

## What I learned

- Designing agentic CI: what to trust the model with vs. keep deterministic,
  and how to fail safely (issue stays open, artifact kept).
- Running Pi on custom Qwen endpoints inside gh-aw, including its
  strict-mode and routing limitations.
- Prompting for e-ink: semantics over CSS, real depth over outlines.

---
title: "pi-config"
description: "My live ~/.pi directory, versioned: prompt templates, 13 subagent roles, an orchestration playbook and custom extensions for the Pi coding agent."
date: 2026-09-26T12:00:00Z
year: 2026
status: In use
role: "Author"
stack: [Pi, TypeScript, LiteLLM, Langfuse]
tags: [ai, agents, llm, pi, developer-tools, dotfiles, orchestration, litellm, langfuse, qwen]
featured: true
related:
  - projects/nomansland
links:
  - label: GitHub
    url: https://github.com/matagus/pi-config
draft: true
---

How I work with [Pi](https://pi.dev), the AI coding agent — my actual
`~/.pi`, synced across machines. Not a starter kit: it runs against my
private [LiteLLM](https://github.com/BerriAI/litellm) gateway and
self-hosted [Langfuse](https://langfuse.com/) tracing. Ideas free to steal.

## What's inside

- **Daily slash commands**: `/review-pr` reviews a PR the way I would —
  it asks how *I'd* solve the problem before showing the diff; nothing
  posts until I approve. Plus git plumbing and HTML diff explainers.
- **13 subagent roles** (reviewer, implementer, debugger…), each pinned
  to a model and thinking budget — the orchestrator picks a role, not a
  model. An ORCHESTRATOR skill routes work to parallel agents in worktrees.
- **Custom extension**: `answer-length.ts` injects a sticky word cap per run.
- **Allowlist .gitignore**: credentials, sessions and memory can never leak
  into the public mirror.

## What I learned

- Treating agent config as infrastructure: versioned, audited, restorable.
- Multi-model routing by role: reasoning models for planning, fast ones
  for implementation.
- Keeping the human in the loop: reviews carry my name, so they must read
  like me — approval before posting.
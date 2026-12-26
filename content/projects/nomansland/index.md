---
title: "nomansland"
description: "A minimal Rust CLI used as a playground for fully agentic GitHub workflows: issue → triage → implementation PR → CI → AI review → merge."
date: 2026-09-30T12:00:00Z
year: 2026
status: Experimental
role: "Author"
stack: [Rust, clap, Pi, gh-aw, GitHub Actions]
tags: [rust, ai, agents, llm, pi, github-actions, automation, ci, experimentation, orchestration, agentic-workflows, skills, gh-aw]
featured: true
related:
  - projects/ai2kindle
links:
  - label: GitHub
    url: https://github.com/matagus/nomansland
  - label: Agentic workflows docs
    url: https://github.com/matagus/nomansland/blob/main/docs/agentic-workflows.md
draft: true
---

The app itself is trivial — `nomansland --name ada --count 3` prints
greetings. The point is everything around it: a playground where issues are
triaged, implemented, reviewed and merged by AI agents, with no human in
the loop. Three [GitHub Agentic Workflows](https://github.com/github/gh-aw)
run the [Pi coding agent](https://pi.dev):

- **Triage** on issue-opened: checks duplicates/scope/clarity, labels
  `ai-ready` or asks clarifying questions.
- **Implement** on `ai-ready`: smallest fix, verified with `cargo build`,
  opens a bot PR.
- **Review** on PR-opened: builds and exercises the binary, then approves
  and squash-merges — or requests changes. Plain CI (fmt, clippy, tests)
  gates the bots independently.

## What I learned

- **Model routing per role**: cheap Qwen flash for triage, Qwen max for
  implementation, DeepSeek for review — switchable via repo variables.
- **GitHub event plumbing**: `GITHUB_TOKEN` events don't trigger workflows,
  so a bot PAT carries labels/PRs between stages; draft-PR defaults and
  read-only agent jobs need explicit workarounds.
- **Honest security trade-offs**: running Pi against a custom gateway means
  strict mode off — documented why that's acceptable only in a private,
  self-authored repo, and what to change before copying the pattern.
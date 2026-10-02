---
title: "links2kindle"
description: "Open a GitHub issue with a list of links; get an ebook emailed to your Kindle. No AI involved."
date: 2026-10-02T12:00:00Z
year: 2026
status: In use
role: "Author"
stack: [Python, GitHub Actions, pandoc]
tags: [python, github-actions, automation, kindle, epub, reading, serverless]
featured: false
related:
  - projects/ai2kindle
links:
  - label: GitHub
    url: https://github.com/matagus/links2kindle
draft: true
---

I read every night before bed on my Kindle: no notifications, no tabs —
just text, which helps me disconnect and wind down. I also need to keep up
with tech, and articles pile up in tabs I never revisit. This bridges the
two: saved links arrive where I actually read.

Issue in, ebook out — no AI involved. A
[GitHub Actions](https://docs.github.com/en/actions) workflow turns an
issue full of links into an EPUB: fetch each page, extract the article
with [trafilatura](https://trafilatura.readthedocs.io/), one chapter per
link, convert with [pandoc](https://pandoc.org/), email it to your Kindle
via [Mailgun](https://www.mailgun.com/), close the issue.

## Features

- Table of Contents; failed links become stub chapters, not errors.
- Opt out with `[skip]` in the title or a `no-kindle` label.
- Re-run via `workflow_dispatch`; EPUB kept as an artifact.

## Missing Features

- **Images in the EPUB**
- **Low-friction capture**

## What I learned

- Content extraction beats conversion: trafilatura strips nav, ads and
  comments so the EPUB reads like a book.
- GitHub issues as a job queue: a free automation backend.
- Send-to-Kindle plumbing: Mailgun sender approval, e-ink CSS.

---
title: "Why nextest is process-per-test"
date: 2026-10-12T09:12:00-03:00
link_url: "https://sunshowers.io/posts/nextest-process-per-test/"
tags: [rust, testing, cargo-nextest, isolation]
draft: true
---

The canonical explanation of nextest's core design decision, written by its maintainer. It is less about raw speed than about coordination: processes are natural fault boundaries, so test authors and libraries don't have to agree on global state rules. If you have ever wondered why nextest will not simply switch to in-process threading, this is the post.

---
title: "Finding redundant Rust tests with per-test coverage"
date: 2026-11-06T09:32:00-03:00
link_url: "https://pumpurlabs.com/posts/016-dead-weight-tests/"
tags: [rust, testing, coverage]
draft: true
---

An honest tool write-up: `dead-weight-tests` uses per-test LLVM coverage to find pairs of tests that execute overlapping code, then reviews whether their assertions differ. The best part is the skepticism. Coverage tells you code ran; it does not tell you a test would notice the wrong result, and identical coverage does not mean two tests protect the same behavior. A good companion to any coverage-gating discussion.

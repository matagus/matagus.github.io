---
title: "26 December 2026"
date: 2026-12-08T09:45:00-03:00
tags: [rust, testing, cli, assert-cmd]
draft: true
---

CLI tests are the cheapest place to practice real process boundaries. [Alex Chan's assert_cmd post](https://alexwlchan.net/2025/testing-rust-cli-apps-with-assert-cmd/) is a good refactor story: her mistake was trying to write Rust like Python with wrapper functions and hand-rolled assertions. The crate's own assertion API is better, with `success()`, `failure()`, exit codes, and `predicates` for regex stdout/stderr. [samuelplumppu](https://samuelplumppu.se/blog/testing-rust-cli-apps) adds `assert_fs::TempDir` for tests that build nested directories and files, which is exactly what project-scaffolding and Git-like tools need.

More on the same thread: [hackingwithrust's end-to-end CLI guide](https://hackingwithrust.com/cli/how-to-test-a-cli-end-to-end/), [testing a CLI without network](https://hackingwithrust.com/projects/cli-tool/testing-a-cli-without-network/), and [rusthacks' assert_cmd entry](https://rusthacks.dev/library/rust-test-cli-assert-cmd). When the thing under test is a server rather than a binary, [hackingwithrust's mini-redis network server tests](https://hackingwithrust.com/projects/mini-redis/testing-a-network-server/) apply the same idea at the socket boundary.

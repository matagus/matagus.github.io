---
title: "Writing Rust Like Python"
date: 2026-10-22T09:50:00-03:00
author: "Alex Chan"
source_url: "https://alexwlchan.net/2025/testing-rust-cli-apps-with-assert-cmd/"
source_title: "How I test Rust command-line apps with assert_cmd"
tags: [rust, testing, cli, assert-cmd]
draft: true
---

My big mistake was trying to write Rust like Python. I’d written wrapper functions that would call assert_cmd and return values, then I wrote my own assertions a bit like I’d write a Python test. I missed out on the nice assertion helpers in the crate.

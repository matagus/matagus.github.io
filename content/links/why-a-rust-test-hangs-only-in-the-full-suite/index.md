---
title: "Why a Rust test hangs only in the full test suite"
date: 2026-10-05T09:42:00-03:00
link_url: "https://www.mehdi.cz/rust/failures/test-hangs-only-in-full-suite"
tags: [rust, testing, flaky-tests, concurrency]
draft: true
---

A focused debugging guide for the classic "passes alone, hangs in the suite" failure. It treats serial execution as a diagnostic rather than a fix, shows how to bisect companion tests down to the smallest interfering set, and argues that the scope of the control should match the scope of the shared resource. Practical commands and a clear explanation of why the default parallel harness changes the test's environment.

---
title: "26 December 2026"
date: 2026-10-21T09:05:00-03:00
tags: [rust, testing, flaky-tests]
draft: true
---

A test that passes alone but hangs in the full suite is data, not noise. [mehdi.cz's debugging write-up](https://www.mehdi.cz/rust/failures/test-hangs-only-in-full-suite) treats "passes alone" as a controlled difference: shared process state or a limited external resource changes the test's environment.

The useful loop: run the single test, run the full suite, then run `cargo test -- --test-threads=1`. If both pass serially, parallel interference is likely, but serialising is a diagnostic, not automatically the repair. Bisect the companion tests to find the smallest interfering set, then remove the shared state. If a test really must touch a process-global contract, scope the lock to the resource rather than serialising the whole suite.

Related: [Why nextest is process-per-test](https://sunshowers.io/posts/nextest-process-per-test/) for the isolation-first argument, and [Mergify's flaky Rust patterns](https://mergify.com/learn/flaky-tests/rust) for the usual suspects (parallel threads, initialization order, Tokio runtime races, wall-clock assertions, filesystem collisions).

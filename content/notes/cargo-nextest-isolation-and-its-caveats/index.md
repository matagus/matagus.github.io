---
title: "26 December 2026"
date: 2026-10-26T09:15:00-03:00
tags: [rust, testing, cargo-nextest, ci]
draft: true
---

`cargo-nextest` is easiest to understand as an isolation contract, not just a faster runner. [aitamer.news walks through it](https://aitamer.news/posts/cargo-nextest-per-test-process/): a list phase builds test binaries and asks each one which tests it contains, then a run phase executes each test in its own process, in parallel. [sunshowers' rationale](https://sunshowers.io/posts/nextest-process-per-test/) is that processes are natural fault boundaries and a Schelling point the whole ecosystem can rely on.

Keep two caveats nearby. [Reasoncore's measured review](https://reasoncore.dev/post/cargo-nextest-benchmarks-measured-speedups-isolation-tradeoffs-and-ci-features) finds speedups in the published benchmarks ranging from about 1.37x to 3.38x, and those numbers exclude build time, so "up to 3x" is not a promise. [Pi Stack's comparison](https://www.pistack.xyz/posts/2026-08-25-rust-testing-cargo-test-nextest-rstest-comparison/) recommends keeping `cargo test` for local checks and doctests (nextest doesn't run doctests) and moving larger suites to nextest in CI. Also worth reading if your CI is slow as a system: [how Waleson took a Rust pipeline from about 20 minutes to under 5](https://blog.waleson.com/2026/08/how-we-brought-our-rust-ci-from-20/).

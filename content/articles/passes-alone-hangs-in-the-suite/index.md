---
title: "Passes Alone, Hangs in the Suite: Isolation as a Testing Decision"
description: "Rust's test harness is cheap because it shares a process. When that assumption leaks, tests hang, flake, or quietly stop proving anything."
date: 2026-12-05T10:00:00-03:00
tags: [rust, testing, cargo-nextest, isolation, flaky-tests]
series: ["Testing Rust"]
series_order: 1
draft: true
---

Rust's built-in test harness is wonderfully low-ceremony. Tests are plain functions, `cargo test` finds them, and the default runner executes them in parallel threads inside one process per test binary. Most of the time that is a feature: no coordination, no ceremony, fast feedback.

The trouble starts when the process is the wrong boundary. A test passes by itself and hangs in the full suite. A suite is green locally and flaky in CI. A test sets an environment variable, another test changes the working directory, a static is initialized once, a port is still in use. Nothing in the test body is wrong; the environment the test inherited is.

This is a post about choosing an isolation boundary, not about declaring one test runner good and another bad.

## Passes alone is data, not proof

A test that passes alone but fails in the full suite is telling you something specific. [mehdi.cz's write-up on suite-only hangs](https://www.mehdi.cz/rust/failures/test-hangs-only-in-full-suite) puts it well: the test body is not the complete system. Another test, shared process state, or a limited external resource changes its environment.

The debugging loop is straightforward:

1. Run the single test, then the full suite.
2. Run `cargo test -- --test-threads=1`. If both pass when serialized, parallel interference is likely. That makes serial execution a diagnostic, not automatically the repair.
3. Find the smallest interfering set by bisecting the companion tests while keeping the hanging test selected.
4. Fix the shared resource, or scope a lock to the resource. Serializing the entire suite because two tests use the same filename is too broad; the scope of the control should match the scope of the resource.

[Mergify's survey of flaky Rust suites](https://mergify.com/learn/flaky-tests/rust) lists the same suspects: parallel threads racing on shared state, initialization order in `OnceLock`/`lazy_static` values, per-test Tokio runtime races, wall-clock assertions without a synthetic clock, and filesystem collisions. They are finite patterns, which is good news: each one has a boundary you can move.

## Process-per-test as a contract

[Why nextest is process-per-test](https://sunshowers.io/posts/nextest-process-per-test/) is the canonical argument for the other extreme. nextest's maintainer frames process-per-test as a Schelling point: processes are natural fault boundaries, so test authors and libraries don't need to coordinate global state usage, a segfault in one test doesn't take down a batch, and memory corruption stays contained.

[The nextest walkthrough on aitamer.news](https://aitamer.news/posts/cargo-nextest-per-test-process/) explains the mechanics: a list phase builds test binaries and asks each binary which tests it contains, then a run phase executes each test in its own process, in parallel. The per-test process is not a benchmarking trick; it is the isolation model.

It is also an interesting engineering trade-off in itself. [Sunshowers' follow-up on nextest and Tokio](https://sunshowers.io/posts/nextest-and-tokio/) points out that nextest uses Tokio not because it is a network app, but because it juggles many tests that are starting, printing, failing, timing out, or being killed at once. "Your computer is a distributed system," the post notes, and orchestrating test processes is a small distributed-systems problem.

## Process isolation has a price

The benchmarks are real, but so is the variance. [Reasoncore's measured review](https://reasoncore.dev/post/cargo-nextest-benchmarks-measured-speedups-isolation-tradeoffs-and-ci-features) reports speedups from roughly 1.37x to 3.38x across nextest's published benchmark projects, and notes that those benchmarks measure run time only, excluding builds. "Up to 3x" is a ceiling, not a universal constant.

[Pi Stack's cargo test vs nextest vs rstest comparison](https://www.pistack.xyz/posts/2026-08-25-rust-testing-cargo-test-nextest-rstest-comparison/) is a useful counterweight: keep `cargo test` for local development and quick checks, adopt nextest for CI and larger suites, and remember that nextest does not run doctests. Process-per-test also means per-test setup, which can dominate when each test starts a server or compiles a fixture.

Retries are a related temptation. `cargo nextest run --retries 2` is a fine way to collect evidence about a flaky test; it is not a repair. Quarantine and investigate rather than letting a retry loop quietly turn a race into a pass. [How Waleson brought a Rust CI from about 20 minutes to under 5](https://blog.waleson.com/2026/08/how-we-brought-our-rust-ci-from-20/) is a good reminder that pipeline time is a system property: runners, caching, and test sharding mattered more than any single flag.

## CLI tests already sit at a process boundary

If your project ships a binary, you already have a cheap place to practice real process isolation. [Alex Chan's assert_cmd write-up](https://alexwlchan.net/2025/testing-rust-cli-apps-with-assert-cmd/) shows the idiom: run the binary with `assert_cmd::Command`, then assert on success or failure, exit code, stdout, and stderr, using `predicates` for pattern matching. Her main lesson is to use the crate's assertion API instead of trying to write Rust like Python: no hand-rolled wrapper functions returning values, just compose the builders and assertions.

[samuelplumppu's post on testing Rust CLI apps](https://samuelplumppu.se/blog/testing-rust-cli-apps) adds `assert_fs::TempDir` for tests that scaffold projects or simulate a Git repository with nested directories and files. [hackingwithrust's end-to-end CLI guide](https://hackingwithrust.com/cli/how-to-test-a-cli-end-to-end/) and [rusthacks' assert_cmd entry](https://rusthacks.dev/library/rust-test-cli-assert-cmd) cover the rest of the loop, including testing without the network. Exit codes, files on disk, and output streams are observable outcomes; that is exactly what a good test should assert.

## A short checklist

- Start from the failure: single test versus full suite.
- Ask whether the shared thing is in-process (static, environment, working directory, thread) or external (port, file, clock, service).
- Prefer isolating to serializing. If serialization is genuinely required, document the resource and keep the lock narrow.
- Use temporary directories and unique names; avoid mutating global environment state in parallel tests.
- Try nextest when you want process isolation by default; keep `cargo test` when its doctest support and zero configuration are what you need.
- Treat nextest retries as telemetry, not a cure.
- After the repair, re-run the smallest interfering set and the full suite with normal parallelism.

The title of this post is a failure report, but it is also a design prompt. The suite is a system of tests; the interesting question is where the boundaries between them should be.

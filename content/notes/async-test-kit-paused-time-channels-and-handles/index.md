---
title: "26 December 2026"
date: 2026-12-14T09:35:00-03:00
tags: [rust, testing, async, tokio]
draft: true
---

Async tests break on real time and real scheduling, not usually on logic. Three controls cover most of it:

- **Time.** Use `#[tokio::test(start_paused = true)]` or `tokio::time::pause`/`advance`. [codeloopback's lesson](https://codeloopback.dev/articles/tokio-testing) notes that the default current-thread runtime is more repeatable for tests, and that `start_paused` jumps the clock when every task is waiting on a timer. Keep `test-util` in dev-dependencies only; [rusthacks' retry/timeout recipe](https://rusthacks.dev/library/rust-test-retries-timeouts) explains why.
- **Coordination.** Bounded channels give backpressure a seam, and actors are testable through their handles: [Alice Ryhl's actors with Tokio](https://ryhl.io/blog/actors-with-tokio/) splits each actor into a task and a handle, with oneshot replies. [helpmetest's patterns](https://helpmetest.com/blog/rust-tokio-async-testing-patterns/) cover producer/consumer order and `tokio_test::io::Builder`.
- **Timeouts in context.** [Ditto's mocking-time post](https://www.ditto.com/blog/mocking-time-in-async-rust) shows why advancing the clock is not enough: the timer expiry has to be scheduled and finished before the assertion. Wait for the observable effect.

Related: [tokio backpressure with bounded channels](https://rusthacks.dev/library/tokio-backpressure-bounded-channels), [nextest and Tokio](https://sunshowers.io/posts/nextest-and-tokio/) for the runner's own concurrency model.

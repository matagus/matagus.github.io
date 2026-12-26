---
title: "Testing Async Rust Without Waiting: Clocks, Channels, and Mocks"
description: "Most async test failures are not logic failures. They are failures of time, scheduling, and boundaries."
date: 2026-12-15T10:00:00-03:00
tags: [rust, testing, async, tokio, mocking]
series: ["Testing Rust"]
series_order: 2
draft: true
---

A timeout test that sleeps for eleven seconds is easy to write and hard to trust. [Ditto's post on mocking time in async Rust](https://www.ditto.com/blog/mocking-time-in-async-rust) starts with exactly that example: a connection should close after ten seconds of inactivity, so the test sleeps eleven seconds and checks that the channel is closed. It is slow, and it is only barely checking the right thing.

The harder case is proving that a timeout does *not* happen. The test sleeps five seconds and asserts the channel is still open, but under CI contention the timer expiry, the worker thread wake-up, and the channel close all have to be scheduled. A test that passes on a fast machine can fail on a loaded server. As Ditto puts it, these tests are non-deterministic and will produce flaky CI, where you are never sure whether you can trust the results.

The fix is not a longer sleep. It is to put time, scheduling, and I/O behind boundaries the test can control.

## Make time a dependency

Tokio's `test-util` feature gives you a paused clock. [codeloopback's Tokio testing lesson](https://codeloopback.dev/articles/tokio-testing) shows the basic move: `#[tokio::test(start_paused = true)]` freezes the runtime clock, and when every task is waiting on a timer the runtime jumps to the earliest one.

```rust
#[tokio::test(start_paused = true)]
async fn ten_seconds_pass_instantly() {
    let start = tokio::time::Instant::now();
    tokio::time::sleep(std::time::Duration::from_secs(10)).await;
    assert!(start.elapsed() >= std::time::Duration::from_secs(10));
    assert!(start.elapsed() < std::time::Duration::from_secs(11));
}
```

A few practical details from the same lesson:

- `#[tokio::test]` defaults to a current-thread runtime. That makes task interleaving more repeatable than a multi-thread runtime, which you only need when exercising real parallelism or `block_in_place`.
- The runtime can be built with `start_paused = true`, or time can be controlled with `tokio::time::pause` and `advance` as in [helpmetest's async testing patterns](https://helpmetest.com/blog/rust-tokio-async-testing-patterns/).
- Async tests can return `Result<(), E>`, which lets you use `?` instead of `unwrap`.

Keep `test-util` in dev-dependencies only. [rusthacks' retries and timeouts recipe](https://rusthacks.dev/library/rust-test-retries-timeouts) makes the reason explicit: Cargo does not enable features from dev-dependencies when building the crate for real, so the clock only becomes controllable in tests.

Ditto goes one step further with an internal `ditto_time` crate. Advancing the clock is not enough on its own; the test also has to know that the task woken by the timer has finished its follow-up work. Their future type resolves only once the associated work is done, which is what makes the timeout test both fast and reliable. The general lesson applies without their library: assert after the effect has been observed, not merely after the clock has moved.

## Channels, cancellation, and actors

Async tests are often testing coordination more than computation. Channels make that coordination visible.

- A bounded channel is a natural place to test backpressure: fill the channel, make the next send await, then drain it. [rusthacks' bounded-channel guide](https://rusthacks.dev/library/tokio-backpressure-bounded-channels) covers the mechanics.
- [helpmetest's patterns](https://helpmetest.com/blog/rust-tokio-async-testing-patterns/) include producer/consumer order, state machines, and mocking I/O with `tokio_test::io::Builder`.
- Cancellation and shutdown deserve their own tests. [codeloopback](https://codeloopback.dev/articles/tokio-testing) covers timeouts, servers, and shutdown with `CancellationToken`.

Actors look opaque until you notice they are just tasks with a handle. [Alice Ryhl's "Actors with Tokio"](https://ryhl.io/blog/actors-with-tokio/) splits an actor into the spawned task and the handle that talks to it through channels; replies come back over oneshot channels. That means a test can exercise the actor through its handle and assert on the reply, without reaching into the task's internals. It also means errors when sending messages are part of the contract: a send fails if the receiver has been dropped.

If you are choosing an actor framework rather than writing the pattern directly, [tqwewe's comparison](https://tqwewe.com/blog/comparing-rust-actor-libraries/) and [Pi Stack's ractor vs Kameo vs Actix comparison](https://www.pistack.xyz/posts/2026-11-14-rust-actor-frameworks-ractor-kameo-actix/) are good starting points. Ask how each one lets you observe and drive a handle in a test. [amarjanica's post on mocking an Actix actor](https://www.amarjanica.com/mocking-actix-actor-without-getting-a-gray-hair/) is a useful reality check that actor testing has its own friction.

## Mocks are a vocabulary, not one thing

"They aren't all mocks" sounds like pedantry until you have to debug a test double that records calls when you needed a canned answer. [Speedscale's taxonomy post](https://speedscale.com/blog/they-arent-all-mocks/) sorts dummies, stubs, spies, fakes, and mocks by what each one does; the names predict how a test will behave. The series also argues for testing behavior rather than choreography, which is good advice for async code where the exact interleaving is rarely the behavior you care about.

For Rust specifically, [LogRocket's survey of mocking approaches](https://blog.logrocket.com/mocking-rust-mockall-alternatives/) and [the faux vs mockall comparison on faun.dev](https://faun.dev/toolbox/faux-vs-mockall/) are worth reading before picking a crate. The decision is less about which library is "best" and more about where the seam is. Traits that own external dependencies are easy to substitute; a concrete third-party client threaded through every function is not. [Berek Tassuly's architecture-as-Lego post](https://berektassuly.com/architecture-as-lego-rust-testing) makes the same point from a production example: decouple business logic behind traits so tests can run without the real dependency.

For I/O, prefer a fake at the edge of your system. `tokio_test::io::Builder` can script reads and writes without a socket. When the protocol itself is the thing under test, run a local server or an in-memory implementation instead of mocking the client: [hackingwithrust's mini-redis server testing](https://hackingwithrust.com/projects/mini-redis/testing-a-network-server/) and [helpmetest's ZeroMQ testing guide](https://helpmetest.com/blog/zeromq-testing-guide/) show that approach.

## Retries, timeouts, and a little chaos

Retries and backoff are especially easy to test badly. A retry loop has more branches than it looks: success on the first try, success after failures, a permanent error that must not be retried, exhaustion, and a timeout in the middle. [rusthacks' recipe](https://rusthacks.dev/library/rust-test-retries-timeouts) scripts the sequence of results and drives it with virtual time. [nexusbro's backoff guide](https://nexusbro.com/learn/retry-with-backoff-rust) adds the async footgun: `std::thread::sleep` inside an async function blocks the runtime worker, turning a local slowdown into a service-wide one; use `tokio::time::sleep` and `tokio::time::timeout` instead.

At the runner level, nextest's retry support is useful for detecting flaky tests, but the fix is still to remove the race. [Mergify's flaky Rust patterns](https://mergify.com/learn/flaky-tests/rust) and [You-Source's overview of flaky-test causes](https://www.you-source.com/blogs/flaky-tests-what-causes-them) are good catalogs to check against your suite.

Chaos testing takes the same idea into integration environments: inject failures, latency, and resource exhaustion and verify that the system degrades as designed. [assertqa's chaos engineering for QA](https://assertqa.com/blog/chaos-engineering-for-qa) and [testomat.io's chaos testing techniques](https://testomat.io/blog/discover-the-power-of-chaos-testing-techniques/) cover the practice. In Rust tests, the controls are the same three from this post: make time controllable, make coordination explicit through channels, and put dependencies behind a seam you can replace.

## A short checklist

- Use `#[tokio::test(start_paused = true)]` or an injected clock for anything that waits on a timer.
- Keep `test-util` in `[dev-dependencies]` only.
- Prefer the current-thread runtime unless a test genuinely needs multi-threaded scheduling.
- Test timeout and retry branches with scripted outcomes, not real sleeps.
- Exercise actors through their handles; assert on replies and on closed-channel errors.
- Classify your test doubles and prefer fakes at the protocol edge.
- When a test is flaky, fix the boundary and the race. Retries are for finding flakes, not for hiding them.

---
title: "Mocking time in async Rust"
date: 2026-10-14T09:52:00-03:00
link_url: "https://www.ditto.com/blog/mocking-time-in-async-rust"
tags: [rust, testing, async, time]
draft: true
---

Ditto explains why sleeping through a timeout test is a bad deal: the test is slow, and the harder case (proving something does not happen) can still race under CI load. Their internal `ditto_time` library abstracts over `std::time` and Tokio's timers, and the post gets into the part most fake-clock tutorials skip: advancing time is not enough, because the task woken by the timer still has to run. A useful deep dive on making async time tests deterministic.

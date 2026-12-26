---
title: "26 December 2026"
date: 2026-11-05T09:25:00-03:00
tags: [rust, testing, coverage, fuzzing]
draft: true
---

Coverage tells you which code ran, not whether any test would notice a wrong result. [pumpurlabs' per-test coverage tool](https://pumpurlabs.com/posts/016-dead-weight-tests/) measures overlapping execution across tests, then compares what those tests actually assert. Its own framing is the right one: two tests with identical coverage can protect different behavior, so matching coverage alone cannot justify deleting a test.

[prod.codes' coverage post](https://prod.codes/blog/a-killed-process-writes-no-profile/) is a great cautionary tale: coverage went from 53% to 87%, but three surprises cost a day each, including a daemon whose coverage vanished because SIGKILL runs no exit handler and therefore writes no profile, and a test that passed by skipping its real work. [SRLabs' coverage analysis guide](https://srlabs.de/blog/coverage-analysis) shows the fuzzing version of the same idea: use coverage to find unreached regions, then steer the campaign.

Practical takeaway: report coverage per file or per test, verify regression tests by breaking the code on purpose, and gate on observable outcomes rather than the percentage alone.

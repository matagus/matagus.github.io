---
title: "A killed process writes no profile"
date: 2026-10-28T09:22:00-03:00
link_url: "https://prod.codes/blog/a-killed-process-writes-no-profile/"
tags: [rust, testing, coverage, profiling]
draft: true
---

A coverage post that is really about how tests can lie. Getting a real daemon's coverage from 53% to 87% uncovered a SIGKILL that discarded the profile, a test that passed by skipping, and a deadline read that was never checked. The lessons are concrete: a process killed by SIGKILL runs no exit handler, coverage percentages without per-file detail hide holes, and a regression test must be verified by breaking the code on purpose.

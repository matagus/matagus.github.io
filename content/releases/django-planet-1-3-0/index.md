---
title: "django-planet v1.3.0"
date: 2026-11-29T01:39:17Z
project: "django-planet"
version: "v1.3.0"
release_url: "https://github.com/matagus/django-planet/releases/tag/v1.3.0"
tags: ["django", "python", "open-source"]
draft: true
---

[django-planet](https://github.com/matagus/django-planet) 1.3.0 closes a
stored XSS in post titles: titles were rendered with `|safe`, so a
crafted feed title could break out of an HTML attribute and run JS on
the public post list. Every `post.title` sink is now escaped
([#171](https://github.com/matagus/django-planet/pull/171)) — bodies keep
`|safe` since readability scrubs them at ingest. The same PR makes
`planet_add_feed` raise a proper `CommandError` for unreachable URLs and
non-feed HTML instead of crashing or storing junk.

Also in this release: Python 3.15 and Django 6.1 support
([#159](https://github.com/matagus/django-planet/pull/159)), a complete
Spanish catalogue with a CI completeness check
([#173](https://github.com/matagus/django-planet/pull/173)), and a
simplified feed update flow
([#170](https://github.com/matagus/django-planet/pull/170)).

[Full changelog](https://github.com/matagus/django-planet/compare/v1.2.0...v1.3.0).
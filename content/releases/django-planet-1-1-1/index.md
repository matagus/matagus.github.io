---
title: "django-planet v1.1.1"
date: 2026-05-13T00:08:47Z
project: "django-planet"
version: "v1.1.1"
release_url: "https://github.com/matagus/django-planet/releases/tag/v1.1.1"
tags: ["django", "python", "open-source"]
draft: true
---

[django-planet](https://github.com/matagus/django-planet) 1.1.1 moves
readability's HTML cleanup from request-time to fetch-time
([#144](https://github.com/matagus/django-planet/pull/144)): post content
is scrubbed once when feeds are fetched instead of on every post detail
render, eliminating wasted CPU on cached page hits. The now-unused
`clean_html` template filter was removed along the way. The README
showcase demo was also simplified and linked from PyPI
([#145](https://github.com/matagus/django-planet/pull/145)).

[Full changelog](https://github.com/matagus/django-planet/compare/v1.1.0...v1.1.1).
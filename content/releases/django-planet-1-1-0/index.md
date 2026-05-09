---
title: "django-planet v1.1.0"
date: 2026-05-09T19:20:03Z
project: "django-planet"
version: "v1.1.0"
release_url: "https://github.com/matagus/django-planet/releases/tag/v1.1.0"
tags: ["django", "python", "open-source"]
draft: true
---

[django-planet](https://github.com/matagus/django-planet) 1.1.0 is a
bugfix round ([#143](https://github.com/matagus/django-planet/pull/143)):
the navbar search form keeps your query and dropdown selection after
searching, the Blog admin changelist no longer crashes on the
language/is_active filters, and `planet_add_feed` survives duplicate
post URLs and re-added feeds instead of crashing or raising
`IntegrityError`. Admin filtering options improved and post pages now
show the published date
([#139](https://github.com/matagus/django-planet/pull/139)); the example
project bumps Django to 6.0.5.

[Full changelog](https://github.com/matagus/django-planet/compare/v1.0.0...v1.1.0).
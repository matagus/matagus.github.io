---
title: "django-planet v1.4.0"
date: 2026-12-01T02:52:53Z
project: "django-planet"
version: "v1.4.0"
release_url: "https://github.com/matagus/django-planet/releases/tag/v1.4.0"
tags: ["django", "python", "open-source"]
draft: true
---

The one user-facing change in [django-planet](https://github.com/matagus/django-planet)
1.4.0 is a `--no-backfill` flag for `planet_update_all_feeds`
([#196](https://github.com/matagus/django-planet/pull/196)):

```sh
python manage.py planet_update_all_feeds --no-backfill
```

With `FETCH_ORIGINAL_CONTENT` enabled, the command used to retry fetching
content for every post missing it on each run — an unintended backfill on
large sites. The flag limits fetching to posts created in the current run.
Default behavior is unchanged, and `planet_fetch_post_content` is still there
for deliberate backfills.

Everything else is quality work: [100% test
coverage](https://github.com/matagus/django-planet/pull/179), a CI coverage
gate plus test runs against PostgreSQL and MySQL on the newest Python and
Django ([#181](https://github.com/matagus/django-planet/pull/181),
[#195](https://github.com/matagus/django-planet/pull/195)), and the example
project updated to Django 6.1
([#189](https://github.com/matagus/django-planet/pull/189)).

[Full changelog](https://github.com/matagus/django-planet/compare/v1.3.0...v1.4.0).
---
title: "django-generic-links v0.14.0"
date: 2026-09-16T23:40:09Z
project: "django-generic-links"
version: "v0.14.0"
release_url: "https://github.com/matagus/django-generic-links/releases/tag/v0.14.0"
tags: ["django", "python", "open-source"]
draft: true
---

The user-facing fixes in [django-generic-links](https://github.com/matagus/django-generic-links)
0.14.0 are in `AddLinkForm`
([#66](https://github.com/matagus/django-generic-links/pull/66)):
`save()` no longer drops the link's `description` — it now follows the
standard ModelForm pattern, honoring `commit=False` and writing to the DB
once — and the `is_external` checkbox defaults to checked, matching the
model default.

Everything else is quality work: test coverage expanded to 100%, dead
code removed ([#65](https://github.com/matagus/django-generic-links/pull/65)),
CI hardened with token-only PyPI publishing and a lint job
([#67](https://github.com/matagus/django-generic-links/pull/67)), and
docs and packaging hygiene
([#68](https://github.com/matagus/django-generic-links/pull/68)).

[Full changelog](https://github.com/matagus/django-generic-links/compare/v0.13.0...v0.14.0).
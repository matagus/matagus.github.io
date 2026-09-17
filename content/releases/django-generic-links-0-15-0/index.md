---
title: "django-generic-links v0.15.0"
date: 2026-09-17T00:41:42Z
project: "django-generic-links"
version: "v0.15.0"
release_url: "https://github.com/matagus/django-generic-links/releases/tag/v0.15.0"
tags: ["django", "python", "open-source"]
draft: true
---

[django-generic-links](https://github.com/matagus/django-generic-links)
0.15.0 declares Django 6.1 support and fixes the packaging metadata:
`requires-python = ">=3.12"` produces a proper `py3-none-any` wheel, so
pip now refuses to install on older Pythons instead of failing at import
time ([#71](https://github.com/matagus/django-generic-links/pull/71)).

The example project is now genuinely runnable — artist and album pages
plus a `create_demo_data` command — and the public API (`get_links_for`,
the queryset helpers, `AddLinkForm`) is fully type-annotated, with a
stricter typecheck gate in CI. Everything else is follow-up hygiene from
the 0.14.0 release validation.

[Full changelog](https://github.com/matagus/django-generic-links/compare/v0.14.0...v0.15.0).
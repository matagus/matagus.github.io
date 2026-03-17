---
title: "django-planet v1.0.0"
date: 2026-03-17T00:38:20Z
project: "django-planet"
version: "v1.0.0"
release_url: "https://github.com/matagus/django-planet/releases/tag/v1.0.0"
tags: ["django", "python", "open-source"]
draft: true
---

[django-planet](https://github.com/matagus/django-planet) 1.0.0 is the
first stable release: the API is settled, the docs were rebuilt with
MkDocs Material, and Python 3.14 and Django 6.0 are supported
([#134](https://github.com/matagus/django-planet/pull/134),
[#135](https://github.com/matagus/django-planet/pull/135)).

The final stretch added full i18n across admin, models, forms and
management commands, an optional original-content archiving feature, an
"Add Feed by URL" flow in the admin, and dynamic SEO/Open Graph meta tags
([#138](https://github.com/matagus/django-planet/pull/138)), plus an
author-deduplication fix and sturdier feedparser fallbacks.

[Full changelog](https://github.com/matagus/django-planet/compare/v1.0.0-alpha.2...v1.0.0).
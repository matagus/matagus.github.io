---
title: "django-planet v1.2.0"
date: 2026-11-26T21:59:18Z
project: "django-planet"
version: "v1.2.0"
release_url: "https://github.com/matagus/django-planet/releases/tag/v1.2.0"
tags: ["django", "python", "open-source"]
draft: true
---

[django-planet](https://github.com/matagus/django-planet) 1.2.0 trims the
support matrix: Python 3.9/3.10 and Django 4.0/4.1 are dropped
([#154](https://github.com/matagus/django-planet/pull/154),
[#156](https://github.com/matagus/django-planet/pull/156)), leaving
Python 3.11+ and Django 4.2+. Internally, manager methods moved onto
QuerySets via `as_manager()`
([#153](https://github.com/matagus/django-planet/pull/153)) so custom
lookups chain properly, and the labels sync workflow was rebuilt on a
maintained CLI ([#155](https://github.com/matagus/django-planet/pull/155)).

[Full changelog](https://github.com/matagus/django-planet/compare/v1.1.1...v1.2.0).
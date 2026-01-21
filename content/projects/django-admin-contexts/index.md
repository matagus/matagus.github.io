---
title: "django-admin-contexts"
description: "Show only the apps and models you care about on the Django Admin homepage, by switching between saved contexts."
date: 2026-01-21T14:51:43Z
year: 2024
status: Maintained
role: "Author and maintainer"
stack: [Python, Django, Hatch]
tags: [django, python, open-source, admin, developer-tools, productivity]
featured: false
links:
  - label: GitHub
    url: https://github.com/matagus/django-admin-contexts
  - label: PyPI
    url: https://pypi.org/project/django-admin-contexts/
draft: true
---

Big Django projects have big admins: dozens of apps, hundreds of models,
and you usually work on just a few. django-admin-contexts lets you define
**contexts** — named sets of models — in the admin itself, then pick one
from a dropdown on the homepage to see only those apps and models.
Supports Django 4.2–6.0 and Python 3.10–3.14;
`pip install django-admin-contexts`.

![Demo: selecting a context to display only a subset of models](demo.gif)

## What I learned

- **Extending the admin without forking it**: overriding `admin/app_list.html`
  plus template tags that filter the app list keeps the change surgical —
  installed before `django.contrib.admin`, everything else stays stock.
- Contexts are plain models with a many-to-many to content types, so they
  are editable through the admin they customize — no config files.
- Bootstrapped from my own
  [django-app-starter](https://github.com/matagus/django-app-starter)
  template via [Copier](https://copier.readthedocs.io/): CI matrix, docs and
  release automation were ready on day one.
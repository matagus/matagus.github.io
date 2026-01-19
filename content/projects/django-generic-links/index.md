---
title: "django-generic-links"
description: "A reusable Django app to attach links to any model, with reverse generic relations, admin inlines and template tags."
date: 2026-01-19T22:25:22Z
year: 2012
status: Maintained
role: "Author and maintainer"
stack: [Python, Django, Hatch]
tags: [django, python, open-source, contenttypes, ai-agents, testing]
featured: false
links:
  - label: GitHub
    url: https://github.com/matagus/django-generic-links
  - label: PyPI
    url: https://pypi.org/project/django-generic-links
  - label: Docs
    url: https://matagus.github.io/django-generic-links/
draft: false
---

Attach links (Wikipedia pages, docs, references…) to any Django model.
Add a `GenericRelation` to your model and you get `obj.generic_links.all()`,
a stacked admin inline to edit links in place, and a `{% get_links_for %}`
template tag. Ships with a runnable example project. Supports Django 4.2–6.1
and Python 3.12–3.14; `pip install django-generic-links`.

## What I learned

- **Django's contenttypes framework** in depth: generic foreign keys,
  reverse generic relations and generic admin inlines.
- **Matrix testing with [Hatch](https://hatch.pypa.io/)**: one command runs
  the suite across every supported Python × Django combination, plus strict
  [mypy](https://mypy-lang.org/) type checking.
- **AI-assisted compatibility maintenance**: a weekly CI job runs my
  [django-compat-bot](https://github.com/matagus/django-compat-bot), which
  detects new Django/Python releases, updates config and docs, runs the
  test gate, and lets a [Pi](https://pi.dev) agent attempt minimal repairs
  only when tests go red — then opens a PR for human review, never
  auto-merging.
- Publishing docs with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/)
  and automating PyPI releases from GitHub Actions.
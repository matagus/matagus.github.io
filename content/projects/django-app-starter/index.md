---
title: "django-app-starter"
description: "A Copier template that generates a complete reusable Django app: Hatch packaging, full test matrix, CI, docs and PyPI publishing on day one."
date: 2026-01-20T19:13:29Z
year: 2024
status: Maintained
role: "Author and maintainer"
stack: [Python, Django, Copier, Hatch]
tags: [django, python, open-source, copier, template, scaffolding, ci, developer-tools]
featured: false
related:
  - projects/django-admin-contexts
links:
  - label: GitHub
    url: https://github.com/matagus/django-app-starter
  - label: Docs
    url: https://matagus.github.io/django-app-starter/
draft: false
---

`copier copy https://github.com/matagus/django-app-starter my-app` and you
have a reusable Django app with everything wired: [Hatch](https://hatch.pypa.io/)
packaging with dynamic versioning, tests across every Python 3.10–3.14 ×
Django 5–6 combination, coverage to Codecov, pre-commit (Ruff, black,
codespell), MkDocs Material docs published to GitHub Pages, PyPI publishing
on tag, draft releases, Dependabot, issue templates and a runnable example
project. Also usable as a plain GitHub template repository.

![Demo: generating a new Django app from the template](demo.gif)

## What I learned

- **Templates are software too**: this one has its own test suite — it
  generates an app in CI and asserts the file tree, valid TOML and correct
  Jinja substitution, across five Python versions.
- **[Copier](https://copier.readthedocs.io/) over Cookiecutter**: generated
  projects can pull template updates later (`copier update`), so improvements
  reach existing apps instead of dying at generation time.
- Dogfooding pays: django-admin-contexts and my other recent packages were
  born from this template, and their needs feed back into it.
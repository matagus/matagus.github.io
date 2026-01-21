---
title: "django-pagination-py3"
description: "Template-level pagination for Django: {% autopaginate %} any queryset without touching your views. A Python 3 port of the classic django-pagination."
date: 2026-01-21T12:35:56Z
year: 2014
status: Maintained
role: "Maintainer (Python 3 port)"
stack: [Python, Django, Hatch]
tags: [django, python, open-source, pagination, templates, legacy-modernization]
featured: false
related:
  - projects/django-planet
links:
  - label: GitHub
    url: https://github.com/matagus/django-pagination-py3
  - label: PyPI
    url: https://pypi.org/project/django-pagination-py3/
draft: true
---

A port of the classic [ericflo/django-pagination](https://github.com/ericflo/django-pagination)
to Python 3, kept current for Django 4.2–6.0 and Python 3.10–3.14. Paginate
entirely in templates: `{% autopaginate object_list 10 %}` then `{% paginate %}`
— no view changes needed. It preserves every querystring parameter across
pages, ships translations (fr, de, es, pt, pl, pt_BR) and a runnable example
project. `pip install django-pagination-py3`.

## What I learned

- **Reviving legacy code**: porting a Python 2-era package means more than
  syntax — middleware APIs, template tag internals and packaging all moved.
  Keeping the original UX intact is what makes a port worth using.
- **InfinitePaginator**: a count-free paginator for querysets where totals
  are expensive or unknown — a neat trick inherited from the original.
- Modernizing the maintenance loop around old code:
  [Hatch](https://hatch.pypa.io/) test matrix across every Python × Django
  combination, [Ruff](https://docs.astral.sh/ruff/), pre-commit, automated
  PyPI releases.
- This app powers pagination in my own
  [django-planet](https://github.com/matagus/django-planet) — maintaining a
  dependency you rely on keeps it honest.
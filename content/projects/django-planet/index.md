---
title: "django-planet"
description: "A reusable Django app for building planet-style RSS/Atom feed aggregators, with models, views, search and admin included."
date: 2026-01-22T03:10:59Z
year: 2009
status: Maintained
role: "Author and maintainer"
stack: [Python, Django, feedparser]
tags: [django, python, rss, atom, feed-aggregator]
featured: true
coverAlt: "Screenshot of the django-planet demo site showing the aggregated post list"
links:
  - label: GitHub
    url: https://github.com/matagus/django-planet
  - label: PyPI
    url: https://pypi.org/project/django-planet/
  - label: Docs
    url: https://django-planet.readthedocs.io/
  - label: Demo
    url: https://django-planet.matagus.dev/
related:
  - releases/django-planet-1-4-0
draft: true
---

django-planet is a reusable Django app for building "planet" sites: feed
aggregators that collect posts from many blogs and websites into a single
river of news. It ships with a complete data model, ready-to-use views and
templates, search and admin integration — or you can ignore the built-in
front-end and build your own on top of the models.

The [live demo](https://django-planet.matagus.dev/) runs a planet for
Django-related feeds.

## Features

- **RSS and Atom parsing** via [feedparser](https://feedparser.readthedocs.io/).
- **Blog, Feed, Post and Author models** with custom managers and QuerySet
  methods for filtering by blog, feed or author.
- **Management commands** to add feeds and update them all on a schedule.
- **Built-in views, templates and template tags**, with pagination and
  SEO-friendly slugified URLs with automatic redirects.
- **Search** across posts, blogs, feeds and authors, plus full Django admin
  integration.
- **Post filtering** with configurable backends to accept only relevant posts.
- **Content archiving**: optionally fetch and store the full original content
  of each post.

## Quick start

```sh
pip install django-planet
```

Add `planet` and `pagination` to `INSTALLED_APPS`, run `python manage.py
migrate`, and include `planet.urls` in your URLconf. The
[installation guide](https://django-planet.readthedocs.io/installation/) walks
through the full setup and settings reference.

## Compatibility

Python 3.11–3.15 and Django 4.2–6.1, released under the BSD 3-Clause license.
The test suite runs at 100% coverage, including runs against PostgreSQL and
MySQL on the newest Python and Django.

## Background

The project started in 2009, inspired by
[Feedjack](http://www.feedjack.org/) and Mark Pilgrim's feedparser. It is
production/stable and actively maintained.
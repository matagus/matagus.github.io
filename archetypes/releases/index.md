---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date }}
project: ""        # project name; links to its Project entry when one exists
version: ""
release_url: ""    # e.g. https://github.com/you/repo/releases/tag/v1.0.0
tags: []
draft: true
---
<!-- Keep it brief, like https://simonwillison.net/elsewhere/ : one or two
sentences for a small release; a short paragraph plus a few bullets or a
one-line code example for a bigger one. Scale the body with the number of
changes, highlight what matters to users, link PRs/docs inline, no headings. -->
What changed in this release.
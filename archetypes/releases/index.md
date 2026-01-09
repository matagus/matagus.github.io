---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date }}
project: ""        # project name; links to its Project entry when one exists
version: ""
release_url: ""    # e.g. https://github.com/you/repo/releases/tag/v1.0.0
tags: []
draft: true
---
What changed in this release.
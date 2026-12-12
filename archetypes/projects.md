---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date }}
description: "One sentence: what you did and with what data."
projectType: "EDA"            # shown above the title on cards, e.g. "NLP · Deployment"
tags: []
tools: []           # e.g. ["Python", "SQL", "Tableau"]; shown as badges on the homepage card
featured: false        # true = the big card on the homepage (only one at a time)
showTableOfContents: false
draft: true
---

{{< facts role="" tools="" data="" date="" >}}

## Problem

What question were you answering, and for whom?

## Data

Source, size and anything you had to clean.

## Approach

1. ...
2. ...

## Findings

{{< takeaway >}}Your single most important result.{{< /takeaway >}}

## Links

- **Code:** 
- **Notebook / demo:** 

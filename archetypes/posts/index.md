---
title: "{{ replace .Name "-" " " | title }}"
date: {{ .Date }}
draft: true
tags: []
categories: []
description: "Desc Text."
#canonicalURL: "https://canonical.url/to/page"

showtoc: false       # correct placement (page-level override)

cover:
  image: ""          # optional
  alt: ""
  caption: ""
  relative: false    # true if using page bundle images
  hidden: true       # hide cover on single page
---
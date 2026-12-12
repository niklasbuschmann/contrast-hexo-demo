---
title: Writing in Markdown
description: Headings, excerpts, quotations and links.
date: 2026-02-01
tags: [Markdown]
---
A post is a plain text file with a title and a date. Put it in `source/_posts/` and Hexo will give it a page, add it to the archive and include it in both feeds.

<!--more-->

## A first post

Save the following as `source/_posts/first-snow.md`.

```markdown
---
title: First snow
date: 2026-01-02
---

The first snow fell during the night.

<!--more-->

By morning every roof on the street was white.
```

The excerpt ends at the comment. Without it, Contrast uses the first rendered element.

## Quotations

Begin a line with `>` to set it apart from the surrounding text.

> The first snow fell during the night. By morning every roof on the street was white.

## A link and a list

1. Give the file a short name. It becomes part of the address.
2. Use **bold** or *italics* for emphasis.
3. Link to [another post](/blog/random-walk/) using its path.

The [Markdown guide](https://www.markdownguide.org/basic-syntax/) covers more examples.

---
title: Welcome to Contrast
description: A minimal blog theme for Hexo.
date: 2026-04-01
hero: /assets/typewriter.svg
---
[Contrast](https://github.com/niklasbuschmann/contrast-hexo) pairs Markdown with syntax highlighting and typeset mathematics. See both in [A random walk](/blog/random-walk/), or browse the [archive](/blog/).

<!--more-->

## Start a blog

Use Node.js 24 and run the following commands.

```sh
git clone https://github.com/niklasbuschmann/contrast-hexo-demo.git
cd contrast-hexo-demo
npm ci
npm run dev
```

Open the address printed by Hexo. Edit the title, author and URL in `_config.yml`, then replace the posts in `source/_posts/` with your own.

## Choose a style

Change `style` in `_config.contrast.yml` to `index`, `frame` or `minimal` and restart the server. The same file holds the navigation links and icons.

## Publish

Run `npm run build` to generate the site in `public/`. Readers can subscribe to the full posts via [RSS](/rss.xml) or [Atom](/feed.xml).

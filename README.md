# Contrast for Hexo

[Demo](https://niklasbuschmann.github.io/contrast-hexo-demo/) · [Theme](https://github.com/niklasbuschmann/contrast-hexo) · [npm](https://www.npmjs.com/package/contrast-hexo)

A small Hexo 8 blog with three posts, an archive, local search, KaTeX, full-text RSS and Atom feeds, and a sitemap.

## Run locally

Use Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Open [the local demo](http://localhost:4000/contrast-hexo-demo/). Run `npm run build` to generate the site in `public/`.

## Customize

- Set the title, author and full site URL in `_config.yml`. Hexo derives the base path from the URL.
- Edit the menus and choose `index`, `frame` or `minimal` in `_config.contrast.yml`.
- Write in `source/_posts/`, edit `source/about/index.md` and keep images in `source/assets/`.

The npm alias `hexo-theme-contrast` lets Hexo discover `contrast-hexo` with `theme: contrast`. To update within version 2, run `npm update hexo-theme-contrast`, rebuild and commit the updated lockfile.

## GitHub Pages

Use a repository named `contrast-hexo-demo` under `niklasbuschmann`, or change `url` in `_config.yml` to match your deployment.

Under **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**. The included workflow builds and deploys each push to `main`. If you enabled Pages after pushing, use **Actions → Deploy Hexo → Run workflow** on `main`.

## License

[Unlicense](UNLICENSE.txt). The typewriter illustration comes from the [Contrast example](https://github.com/niklasbuschmann/contrast-hexo/tree/main/example).

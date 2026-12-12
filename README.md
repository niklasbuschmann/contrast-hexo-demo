# Contrast for Hexo

This starter builds the [live demo](https://niklasbuschmann.github.io/contrast-hexo-demo/). It installs [Contrast](https://github.com/niklasbuschmann/contrast-hexo) from [npm](https://www.npmjs.com/package/contrast-hexo) under the name `hexo-theme-contrast`.

## Run locally

Use Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Open [the local demo](http://localhost:4000/contrast-hexo-demo/) and edit [the welcome post](source/_posts/welcome.md).

## Customize

- Set the title, author and full site URL in [\_config.yml](_config.yml). Hexo derives the base path from the URL.
- Edit the menus and choose `index`, `frame` or `minimal` in [\_config.contrast.yml](_config.contrast.yml).
- Replace the [posts](source/_posts/) and [About page](source/about/index.md). Keep images in [source/assets/](source/assets/).

Run `npm update hexo-theme-contrast` to update the theme and commit the updated lockfile.

## Deploy

For GitHub Pages, set `url` to your Pages URL, including any repository path. In your repository, select **Settings → Pages → GitHub Actions**. Run [Deploy Hexo](.github/workflows/pages.yml) from the **Actions** tab or push to `main`.

For other static hosts, run `npm run build` and publish `public/`.

[Unlicense](UNLICENSE.txt). The [typewriter illustration](source/assets/typewriter.svg) comes from [Contrast 2.2.0](https://github.com/niklasbuschmann/contrast-hexo/blob/v2.2.0/example/source/assets/about.svg).

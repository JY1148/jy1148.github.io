# jy1148.github.io

Personal site of Jinzhou Yan, in English and Chinese. Plain HTML, CSS and JavaScript with no build step.

## Edit

Everything lives in `site/`:

- `site/index.html`: the page. English text is in the markup; the Chinese version sits beside it in `data-z`. Jobs, projects and gallery cards are arrays of `[English, 中文]` pairs in the script at the bottom.
- `site/img/`: drawings, covers and videos.

Preview it locally:

```bash
npm install
npm start
```

## Deploy

```bash
npm run deploy
```

This pushes `site/` to the `gh-pages` branch, which GitHub Pages serves at https://jy1148.github.io. Do not edit `gh-pages` by hand.

The previous React version is in this repo's history, before the redesign.
